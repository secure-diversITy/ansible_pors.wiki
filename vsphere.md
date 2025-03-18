# About

PORS allows to deploy and manage your splunk/cribl/... instances.
This way you can use the full potential of PORS:

1. deploy a new VM
1. configure VM hardware
1. install splunk/cribl/.. on that new VM
1. configure splunk/cribl (e.g. make this splunk install a masternode, lm, ..)

# Installation

For the latest guide checkout: [Ansible for VMware](https://docs.ansible.com/ansible/latest/scenario_guides/vmware_scenarios/vmware_intro.html)

Basically it should be just:

`ansible-galaxy collection install community.vmware`

and:

`pip install --upgrade git+https://github.com/vmware/vsphere-automation-sdk-python.git` 

# Configuration

## vSphere (or ESXi when standalone)

Create an ansible user with the following permissions:

##### Datastore

 * Allocate space
    
##### Network

 * Assign network

##### Resource

 * Assign virtual machine to resource pool
    
##### Virtual machine

 * Change Configuration
    * Acquire disk lease
    * Add existing disk
    * Add new disk
    * Add or remove device
    * Advanced configuration
    * Change CPU count
    * Change Memory
    * Change Settings
    * Change Swapfile placement
    * Change resource
    * Configure Host USB device
    * Configure Raw device
    * Configure managedBy
    * Display connection settings
    * Extend virtual disk
    * Modify device settings
    * Query Fault Tolerance compatibility
    * Query unowned files
    * Reload from path
    * Remove disk
    * Rename
    * Reset guest information
    * Set annotation
    * Toggle disk change tracking
    * Toggle fork parent
    * Upgrade virtual machine compatibility
    * privilege.VirtualMachine.Config.Unlock.label
 * Edit Inventory
    * Create from existing
    * _optional:_ Remove (if you want to allow PORS to redistribute a VM)
    * _optional:_ Unregister (if you want to allow PORS to redistribute a VM)
 * Guest operations
    * Guest operation modifications
 * Interaction
    * Power off
    * Power on
 * Provisioning
    * Allow disk access
    * Allow file access
    * Allow read-only disk access
    * Allow virtual machine download
    * Allow virtual machine files upload
    * Clone template
    * Clone virtual machine
    * Customize guest
    * Deploy template
    * Mark as template
    * Mark as virtual machine
    * Modify customization specification
    * Promote disks
    * Read customization specifications

## PORS

### configure `vsphere` in the variable section

`/opt/pors_data/inventories/production/group_vars/all/vm_deploy.yml`

### Optional: activate the dynamic inventory

~~~
mv /opt/pors_data/inventories/production/hosts_dynamic.vmware.yml.example /opt/pors_data/inventories/production/hosts_dynamic.vmware.yml
edit --> /opt/pors_data/inventories/production/hosts_dynamic.vmware.yml
~~~
adjust `target_env` (if needed) and replace `<replace-this-as-in-vm_deploy.yml>` with what you defined in `vm_deploy.yml` above

### add the credentials to your `vault`

`ansible-vault edit /opt/pors_data/inventories/production/group_vars/all/vault.yml --ask-vault-pass`

### init the default `vm_recipes`

see [VM recipes](vm_recipes) to initialize the default and your custom hardware configuration settings.