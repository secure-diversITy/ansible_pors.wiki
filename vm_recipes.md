## Initialize `vm_recipes`

PORS comes with a set of default VM hardware configs which can easily extended and even re-played (Infrastructure as code).

The setup is simple:

`cp EXAMPLES/vm_recipes /opt/pors_data/`

vm_recipes contains a `defaults` folder which should not be changed. Feel free to choose other folder names (e.g. _siteX_vmware_ or _googlecp_ ,...). 

PORS will look into this folder and offer what it can find (no sub-dirs here, so `vm_recipes/vmware` is fine but `vm_recipes/vmware/foo/` is not).

So to bring up a new set of default configs simply do: `cp -a /opt/pors_data/vm_recipes/defaults /opt/pors_data/vm_recipes/vmware` and adjust the settings you want there.

Start PORS and select the folder name you have just created to use your own set of hw defaults.

## Re-Play (Infrastructure as code)

Once you have deployed a host PORS will save the config within: `vm_recipes/IaC/pors_hardware-config_<hostname>` . 

This way when you want to re-deploy the same VM just choose `IaC` and select the corresponding host config. Note: This only reflects the VM itself (so VM hardware setup, disks, cpu etc) and not the installed software (e.g. splunk). This might(!) come in the future though.