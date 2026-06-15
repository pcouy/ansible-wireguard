# Notes

## Variable precedence

```
wg_defaults role default <  host wg_* vars < network < host network
```

Or should we invert `network and host default` ?

Wireguard Role
=========

This ansible role will install and configure wireguard on hosts and optionally generate ready-to-deploy configurations for hosts that are not managed by ansible.

Keypairs will be generated on the fly, or re-used when found on the managed hosts.


Role Variables
--------------

This role mostly makes use of hostvars. The recommended way to use it is to define your inventory in the following way :

```yml
myhosts:
  hosts:
    exit_node:
      ansible_host: 192.0.2.100
      ansible_user: admin
      ansible_ssh_private_key_file: /home/user/.ssh/id_ec25519

wireguard:
  vars:
    wg_networks:
      wg42:
        netpart: "42.42"
        port: "42555"
        ipv6_netpart: "4242:4242"
  hosts:
    exit_node:
      wg_autostart: true
      wg_enabled: true
      my_wg_networks:
        wg42:
          hostpart: "1"
          ipv6_hostpart: "1"
          nat: true
          exit: true
          generate_client_configs: true
          client_config_dir: "./wireguard-clients"
          peers:
            test_host:
              hostpart: "100"
              ipv6_hostpart: "100"
          forwards:
            - port: 1337
              peer_hostpart: "100"
              proto: both
```

Used with the playbook below, this inventory will configure `exit_node` to act as a NAT-ing exit node for a `wg42` wireguard network. The IPv4 addresses of this wireguard network will be in the `10.42.42.0/24` range. `exit_node` will have `10.42.42.1`. The server will aditionally forward port 1337 (both TCP and UDP) to the client with the `10.42.42.100` IPv4.

A ready-to-deploy `./wireguard-clients/test_host.conf` file will be generated for a client with internal IP `10.42.42.100`. Since `exit_node` has `exit: true`, `test_host.conf` will use `AllowedIPs = 0.0.0.0/0` for the corresponding peer.


Example Playbook
----------------

```yml
- name: Install and configure wireguard
  hosts: wireguard
  tags: install
  roles:
    - wireguard
```

You can then run `ansible-playbook --ask-become-pass -i inventory.yml playbook.yml`. You need sudo permissions on the managed hosts, and `--ask-become-pass` will ask you for the sudo password on each host.

Quick start if you never used ansible before
--------------------------------------------

First, install Ansible using `pipx install ansible` (other methods are detailed [in Ansible's documentation](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html#installing-and-upgrading-ansible)). Create a directory (e.g. `ansible-managed`), `cd` into it and clone this repo in a `wireguard` sub-directory. Copy the test playbook in the `ansible-managed` directory, then create and edit the inventory, before running `ansible-playbook` :

```bash
pipx install ansible
mkdir ~/ansible-managed
cd ~/ansible-managed
git clone https://github.com/pcouy/ansible-wireguard.git wireguard # Or replace with git URL
cp wireguard/tests/test.yml ./playbook.yml
$EDITOR inventory.yml        # Add your hosts and wg network definitions, then save and close
echo 'Carefully review your inventory then run `ansible-playbook -playbook --ask-become-pass -i inventory.yml playbook.yml` to apply'
```

License
-------

AGPL-3.0

Author Information
------------------

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
