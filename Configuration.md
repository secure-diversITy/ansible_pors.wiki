# ansible.cfg

First of all you need to copy the ansible configuration file in the PORS' users home directory. This step is mandatory and PORS will reject to start if that is missing.

As your PORS user (usually `pors`) do that:

~~~
sudo su - pors
cd /opt/pors
cp EXAMPLES/ansible.cfg ~/.ansible.cfg
~~~

# ${HOME}/.pors/vars

open the file **_${HOME}/.pors/vars_** in an editor and adjust variables if needed. Here some good examples:

* **ADIR** (<-- highly recommended not changing this as this might break things)
* **DATADIR** (<-- highly recommended not changing this as this might break things)
* **EDITBIN** (if you want to use another editor when editing system local configs)
* **DEFSPLAPIADMIN** (this user here requires admin perms in splunk. credentials will be requested when needed.)

# PORS data directory (/opt/pors_data)

You should have created that directory already but it is highly recommended to connect this directory to a remote git repository. This way you can not just keep track what and who changed something but also using that as a live backup which just works transparently in the background while using PORS.

If you do **not** plan to push your PORS data directory to a git repo (why?) then you do not need to do anything and just continue with the next topic.

**If you plan to let PORS auto-push any local changes you just need to do the following:**

1. Initialize your PORS data dir as a git repo
~~~
cd /opt/pors_data
git init
git branch -m main
~~~
2. connect a remote repository with the PORS data dir:
~~~
git remote add origin <REPO-URL>
~~~
3. enable auto-push in `/opt/pors_data/inventories/<target-env>/group_vars/all/pors.yml`:
~~~
git_pors_data_push: yes
~~~
4. from now on PORS will push any changes automatically on program exit

# Inventories (/opt/pors_data/inventories)

Initialize your first inventory with:

`cp -a /opt/pors/EXAMPLES/inventories/ /opt/pors_data/`

PORS is able to use different environments. atm fully supported are:

* production
* development
* staging

When you want to enable `staging` and/or `development` do this afterwards as well:

~~~
cp -a /opt/pors/EXAMPLES/inventories/production/* /opt/pors_data/inventories/staging
cp -a /opt/pors/EXAMPLES/inventories/production/* /opt/pors_data/inventories/development
~~~

Then adjust `target_env = production` with either staging/development accordingly in these files:

~~~
/opt/pors_data/inventories/[staging|development]/group_vars/all/outputs.conf.yml
/opt/pors_data/inventories/[staging|development]/hosts*
~~~

It is not recommended to change the default `target_env` names production,staging,development (it will break things).<br/>
BUT: you are free **to add complete other ones** of course! For this checkout: [Customize](Customize)


### inventories/[environment]/
#### hosts | hosts_dynamic.gcp.yml | hosts_dynamic.proxmox.yml | hosts_dynamic.vmware.yml

Your ansible inventory(ies) holding all groups and hosts for that environment.

There are several options to set your inventory up:

- **Static hosts:**
  - `cp EXAMPLES/inventories/production/hosts.example-static /opt/pors_data/inventories/[environment]/hosts`
- **Dynamic hosts (vSphere, Proxmox, Google CP):** 
   * [VMware vSphere](vsphere)
   * [Proxmox VE](proxmox)
   * [Google (GCP)](googlecp)

Important: 

1. The stanza names (static hosts) and/or "groups" names (PVE, GCP,..) should not be changed as they are used in several places by ansible later
1. The hosts file HAS TO be set `target_env` properly in order to work properly

### inventories/[environment]/group_vars/all/

|filename|description|
|:---|:---|
|pors|PORS related configurations (e.g. base install path etc)|
|shelper_installation|The [splunk helper](https://github.com/secure-diversITy/splunk) (shelper) configuration<br>important vars (only one of these can be used the same time!):<br>_install_shelper_git_ -> install shelper from git<br>_install_shelper_pkg_ -> install shelper from a ZIP file<br>_install_shelper_ansible_ -> install shelper from the local ansible repo|
|splunk_auth|splunk _installation_ and _upgrade_ features|
|splunk_configuration|if you plan to use the splunk _installation_ feature|
|splunk_installation||
|splunk_packages|if you plan to use the splunk _upgrade_ feature|
|splunk_repository||
|vault.example|Example vault file (plain-text, do not add/change anything within)|
|vmtools_installation|if you plan to use the splunk _vmtools_ feature (included in the _installation_ and _upgrade_ feature)|
|vmtools_packages|if you plan to use the splunk _vmtools_ feature (included in the _installation_ and _upgrade_ feature)|
|vm_deploy|vSphere, Proxmox, Google Cloud Platform configurations|

# Encryption aka vault

## initializing the PORS vault

PORS depends on using ansible vault so you need to initialize a vault in every `target_env` you have activated:

`ansible-vault encrypt inventories/[environment]/group_vars/all/vault.yml-example --output inventories/[environment]/group_vars/all/vault.yml`

e.g.:

`ansible-vault encrypt inventories/production/group_vars/all/vault.yml-example --output inventories/production/group_vars/all/vault.yml`

**The given password will be asked by PORS on every start-up to unlock the vault.** That also means every user who is using PORS need to know that password. In theory ansible-vault can handle multiple id's and so multiple passwords but that is not supported by PORS.

## Setup your vault

Now that you have an encrypted vault it is time to setup all credentials within:

`ansible-vault edit /opt/pors_data/inventories/[environment]/group_vars/all/vault.yml --ask-vault-pass`

e.g.:

`ansible-vault edit /opt/pors_data/inventories/production/group_vars/all/vault.yml --ask-vault-pass`

# Splunk License(s)

Install your Splunk license(s) in PORS like this:

~~~
mkdir -p /opt/pors_repo/[environment]/licenses/enterprise/

e.g:
mkdir -p /opt/pors_repo/production/licenses/enterprise/
~~~

Now place any license file you want to have available in that directory. These get copied to the LM when choosing to configure the LM. Same applies if you get a new license or extend your existing license, just place all license files here.

Once done open PORS and choose **Configure -> LicenseMaster** to (re-)apply the configuration and restart the LM afterwards.