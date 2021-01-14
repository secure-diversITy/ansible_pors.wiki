# System

* 2 CPU
* 1 GB RAM
* separate partions recommended (with the following minimum sizes):
  * /opt/pors (1 GB, lvm) --> installation directory of PORS
  * /opt/pors_repo (10 GB, lvm) --> local repository (3rd party apps, installation packages, ..)
  * /opt/pors_data (5 GB, lvm) --> inventories and user files

## Packages & tools

* Ansible: v2.8-v2.9
* dialog
* bash
* python >= v2.7 
* OpenSSH (ssh and scp client)
* several standard GNU linux stuff like: grep, sed, tar, cat
* git (client)

# Cloud / VM deployment

* VMware vSphere VM deployment: [vsphere](vsphere)
* Proxmox VE: [proxmox](proxmox)
* Google Cloud Platform (GCP): [googlecp](googlecp)

