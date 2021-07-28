## Initialize `vm_recipes`

PORS uses hardware config profiles which can easily extended and even re-played (Infrastructure as code). PORS will also track the full history of changes within which can be also configured to get [auto-pushed to a git server](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration#pors-data-directory-optpors_data). This way you can document, audit and re-use all your deployments fully automatically.

The setup is simple:

`cp -a EXAMPLES/vm_recipes /opt/pors_data/`

vm_recipes contains a `defaults` folder which should not be changed. Feel free to choose other folder names (e.g. _siteX_vmware_ or _googlecp_ ,...). 

PORS will look into this folder and offer what it can find (no sub-dirs here, so `vm_recipes/vmware` is fine but `vm_recipes/vmware/foo/` is not).

So to bring up a new set of default configs simply do: `cp -a /opt/pors_data/vm_recipes/defaults /opt/pors_data/vm_recipes/vmware` and adjust the settings you want there.

Start PORS and select the folder name you have just created to use your own set of hw defaults.

## Re-Play (Infrastructure as code)

Once you have deployed a host PORS will save the config within: `vm_recipes/<source>_IaC/pors_hardware-config_<hostname>` . 

Example:
* you have created the folder `vm_recipes/production` and a hardware profile within
* in the VM deployment menu you select `production` and your hardware profile to deploy a new system
* after successful deployment you will be asked if you want to save it as an IaC profile
* when saying yes you will find this newly saved profile in `production_IaC` (and in the new directory: `vm_recipes/production_IaC`)
* when you want to re-deploy the exact same machine (or another one just based on that) select `production_IaC` and the profile after
* adjust the configuration (or not) and (re-)deploy

This way when you want to re-deploy the same VM just choose `<source>_IaC` and select the corresponding host config. Note: This only reflects the VM itself (so VM hardware setup, disks, cpu etc) and not the installed software (e.g. splunk). This might(!) come in the future though.