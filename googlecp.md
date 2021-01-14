# About

PORS allows to deploy and manage your splunk/cribl/... instances.
This way you can use the full potential of PORS:

1. deploy a new VM
1. configure VM hardware
1. install splunk/cribl/.. on that new VM
1. configure splunk/cribl (e.g. make this splunk install a masternode, lm, ..)

# Requirements

## PORS server

For the latest guide checkout: [Ansible Google Platform Guide](https://docs.ansible.com/ansible/latest/scenario_guides/guide_gce.html)

Basically it should be just: 

~~~
pip install requests google-auth
ansible-galaxy collection install community.general
~~~

## GCP

see above guide

## PORS

activate the dynamic inventory and adjust projects, regions here:
~~~
mv /opt/pors_data/inventories/production/hosts_dynamic.gcp.yml.example /opt/pors_data/inventories/production/hosts_dynamic.gcp.yml
edit --> /opt/pors_data/inventories/production/hosts_dynamic.gcp.yml
~~~

configure `googlecp` in the variable section:

`/opt/pors_data/inventories/production/group_vars/all/vm_deploy.yml`