# About

PORS allows to deploy and manage your splunk/cribl/... instances.
This way you can use the full potential of PORS:

1. deploy a new VM
1. configure VM hardware
1. install splunk/cribl/.. on that new VM
1. configure splunk/cribl (e.g. make this splunk install a masternode, lm, ..)

# Installation

For the latest guide checkout: [Management of Qemu(KVM) Virtual Machines in Proxmox VE cluster](https://docs.ansible.com/ansible/latest/collections/community/general/proxmox_kvm_module.html#ansible-collections-community-general-proxmox-kvm-module)

The module proxmoxer has been tested with python v3 only. Ensure you have that available on your PORS server.

Basically it should be just (as your user "pors"):

~~~
pip3 install --user requests
pip3 install --user virtualenv
pip3 install --user proxmoxer
ansible-galaxy collection install community.general
~~~

# Configuration

## Proxmox VE

### dynamic inventory

If you want to make use of the ansible dynamic inventory feature you cannot use token based authentication (afaik).
I recommend to use 2 different users: 1 for the inventory 2 for operation tasks.

Create a regular user on each PVE node with the following permissions:


### token based auth

Create a token API user on each PVE node with the following permissions:


## PORS

### activate the dynamic inventory

~~~
mv /opt/pors_data/inventories/production/hosts_dynamic.proxmox.yml.example /opt/pors_data/inventories/production/hosts_dynamic.proxmox.yml
edit --> /opt/pors_data/inventories/production/hosts_dynamic.proxmox.yml
~~~
adjust `target_env` (if needed)

### configure `proxmox` in the variable section

`/opt/pors_data/inventories/production/group_vars/all/vm_deploy.yml`

### add the credentials to your `vault`

`ansible-vault edit /opt/pors_data/inventories/production/group_vars/all/vault.yml --ask-vault-pass`

### init the default `vm_recipes`

see [VM recipes](vm_recipes) to initialize the default and your custom hardware configuration settings.