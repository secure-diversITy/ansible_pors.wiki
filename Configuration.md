## ${HOME}/.pors/vars
|type|required|
|:---|:---|
|filename|yes|

open the file **_${HOME}/.pors/vars_** in an editor and adjust variables if needed. Here some good examples:

* **ABIN** (if not in your default path)
* **A2PATH** (if ansible v2 is installed elsewhere)
* **EDITBIN** (if you want to use another editor when editing system local configs)
* **DEFSPLAPIADMIN** (this user here requires admin perms in splunk. credentials will be requested when needed.)


## inventories/[environment]/
|type|required|
|:---|:---|
|directory|yes|


**pors** is able to use different environments. atm fully supported are:

* production
* development
* staging

It is not recommended to change these environment names (will break things).

you can extend that list easily if needed:

1. `cp filter_plugins/linked_apps_development.py filter_plugins/linked_apps_YOUR-NEW-ENV-NAME.py`
1. replace all occurrences of "list_development" with "list_YOUR-NEW-ENV-NAME"
1. `cp roles/common/templates/ae_deploy_apps_development.yml.j2 roles/common/templates/ae_deploy_apps_YOUR-NEW-ENV-NAME.yml.j2`
1. replace all occurrences of "list_development" with "list_YOUR-NEW-ENV-NAME"
1. cp -a inventories/development inventories/YOUR-NEW-ENV-NAME

Every _inventories_ sub-directory will be detected by **pors** on start.

### inventories/[environment]/hosts | hosts_dynamic.gcp.yml
|type|required|
|:---|:---|
|filename|yes|

Your ansible inventory holding all groups and hosts for that environment.

There are several options to set your inventory up:

- **Classic static:**
  - `cp EXAMPLES/inventories/production/hosts.example-static /opt/pors_data/inventories/hosts`
- **Dynamic (Google CP):** 
  - `cp EXAMPLES/inventories/production/hosts_dynamic.gcp.yml.example /opt/pors_data/inventories/hostshosts_dynamic.gcp.yml`

Important: 

1. The stanza names (classic) and/or "groups" names (GCP) should not be changed as they are used in several places by ansible later
1. The file HAS TO contain the following in order to work properly:

~~~
[all:vars]
target_env=YOUR-ENVIRONMENT-NAME
~~~

### inventories/[environment]/group_vars/all
|type|required|
|:---|:---|
|directory|yes|

Contains variables for ae for all targets/groups

#### inventories/[environment]/group_vars/all/ansible
|type|required|
|:---|:---|
|filename|yes|

Set a name to identify this ansible instance. Will be used in several tasks (e.g. when using system/local config tasks)

#### inventories/[environment]/group_vars/all/shelper_installation 
|type|required|
|:---|:---|
|filename|if you plan to use the shelper features|

The [splunk helper](https://github.com/secure-diversITy/splunk) (shelper) configuration

important vars (only one of these can be used the same time!):
* _install_shelper_git_ -> install shelper from git
* _install_shelper_pkg_ -> install shelper from a ZIP file
* _install_shelper_ansible_ -> install shelper from the local ansible repo

#### inventories/[environment]/group_vars/all/splunk_auth 
|type|required|
|:---|:---|
|filename|if you plan to use the splunk _installation_ feature|

#### inventories/[environment]/group_vars/all/splunk_configuration 
|type|required|
|:---|:---|
|filename|if you plan to use the splunk _installation_ feature

#### inventories/[environment]/group_vars/all/splunk_installation
|type|required|
|:---|:---|
|filename|yes|

#### inventories/[environment]/group_vars/all/splunk_packages
|type|required|
|:---|:---|
|filename|if you plan to use the splunk _upgrade_ feature

#### inventories/[environment]/group_vars/all/splunk_repository 
|type|required|
|:---|:---|
|filename|yes|

#### inventories/[environment]/group_vars/all/vmtools_installation
|type|required|
|:---|:---|
|filename|if you plan to use the splunk _vmtools_ feature (included in the _installation_ and _upgrade_ feature)

#### inventories/[environment]/group_vars/all/vmtools_packages
|type|required|
|:---|:---|
|filename|if you plan to use the splunk _vmtools_ feature (included in the _installation_ and _upgrade_ feature)

