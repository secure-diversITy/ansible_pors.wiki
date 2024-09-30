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
ansible-galaxy collection install -f community.general
~~~

# Configuration

## Proxmox VE

### User / Token concept

You always need a regular user account first and then create a token bound to that user. **BUT:** The user always needs **at least the same permissions** then the token - so the user never can have **less** permissions then the api token.

In other words: you cannot set minimal permissions for the user account and some wider permissions for the api token. ONLY the other way around so you **can** limit the api token **more then the user** account (when you select _**privilege separation**_ within the api token).

If you want to make use of the ansible dynamic inventory feature you cannot use token based authentication (afaik).
I recommend to use 2 different users when you make use of this feature: one for the inventory and the other for the operation tasks by PORS.

Due to the restriction explained above this results in THREE accounts:

1. user A for PORS - when using the dynamic inventory
1. user B for PORS - used as permission base for the api token
1. api token for PORS - the actual connection between PORS and PVE

### Setup Users, Token, Permissions

The following covers all cases above:

1. Create the permission role(s) on the PVE `datacenter(s) -> Permissions -> Roles`:
   1. if you want to use the dynamic inventory feature:
      - Role name: `PORS_inventory` (free to choose)
      - Privileges ([details](#further-readings)): `VM.audit`
   2. regular PORS operations:
      - Role name: `PORS`  (free to choose)
      - Privileges ([details](#further-readings)): `Datastore.AllocateSpace` `SDN.Use` `VM.Allocate` `VM.Audit` `VM.Clone` `VM.Config.CDROM` `VM.Config.CPU` `VM.Config.Cloudinit` `VM.Config.Disk` `VM.Config.HWType` `VM.Config.Memory` `VM.Config.Network` `VM.Config.Options` `VM.PowerMgmt` `VM.Snapshot` `VM.Snapshot.Rollback`
1. Create user account(s) on the PVE `datacenter(s) -> Permissions -> Users`:
   - username A: `pors-inventory` (free to choose)
   - username B: `ansible-pors` (free to choose)
1. Create an API token for that user on the PVE `datacenter(s) -> Permissions -> API tokens`:
   - select the username B (`ansible-pors`) from the previous step
   - id: `PORS` (free to choose)
   - privilege separation: `enabled`
   - expire: `never`
1. Finally set the actual permissions on the PVE `datacenter(s) -> Permissions`:
   1. regular operations:
      - click `Add -> API token permission`
      - Path: `/` (usually but depends on your installation)
      - select the API token created in the previous step
      - Role: `PORS`
      - Propagate: `enabled`
   1. if you want to use the dynamic inventory feature:
      - click` Add -> User permission`
      - Path: `/` (usually but depends on your installation)
      - select the username A (`pors-inventory`) created in the previous step
      - Role: `PORS_inventory`
      - Propagate: `enabled`

### Prepare the clone template(s)

PORS expects a VM / template as a base to clone from. Any operating system which supports [cloud-init](https://cloudinit.readthedocs.io/) can be used for that. The recommended approach is preparing your own VM as this is the only way you can be safe it works as it should and it contains what you want.

For a quick setup you might want to use a ready-to-use cloud image instead, e.g. Ubuntu provides them [here](https://cloud-images.ubuntu.com/). The Guide by Proxmox itself can be found [here](https://pve.proxmox.com/wiki/Cloud-Init_Support).

There is no further configuration needed inside(!) - usually. PORS makes use of the mentioned cloud-init standard which adds the initial user account, network settings, any packages needed .. and more.

Besides cloud-init support there is one requirement for the VM template itself: you have to add the cloudinit image manually unfortunately as the developer which provides the KVM module disabled re-configuring several settings (like ide,scsi, etc) for an already created VM.

So the one-time (for any Operating System you want to support) process is:

1. Find a cloud-init supported image of the Operation System of your choice
1. Create a VM based on that but do NOT boot it (as then cloud-init will initialize already)
1. Add the CloudInit Drive to the VM (`VM -> Hardware -> Add -> CloudInit Drive`)
1. Do NOT set any configuration in that CloudInit Drive
1. Attach a serial (port 0) device to the VM (`VM -> Hardware -> Add -> Serial Port -> 0`)
   - many cloud images expecting this as set and especially all cloud-init messages will be shown there **only**
1. Attach the amount of disks you wanna have (as mentioned above we cannot use the API to add more hard disks etc atm)
1. Optional / Recommended: Convert the VM to a template (`Rightclick the VM -> Convert to template`)
   - after this step the VM can be used for cloning ONLY - which avoids unwanted use of the VM etc but also means you cannot change it without creating a new clone of it ("outside" changes are still possible though - just nothing within the booted system)
1. Specify the name of that VM/template in the [group_vars](#configure-proxmox-in-the-variable-section)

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

# Further readings

- API browser: [click](https://pve.proxmox.com/pve-docs/api-viewer)
- Proxmox wiki: [click](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- Proxmox FAQ: [click](https://pve.proxmox.com/wiki/Cloud-Init_FAQ)