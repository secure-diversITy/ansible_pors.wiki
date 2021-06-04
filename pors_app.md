# [WIP - UNFINISHED]

The PORS splunk app will show some useful information of any past playbook runs made by PORS.

It is based on the "_Ansible for Splunk_" app made by Deloitte and available here: https://splunkbase.splunk.com/app/4023 but enhanced with PORS related stuff and fixed known issues.

# Installation

on your Searchhead only and as you would install any splunk app ;)

# Configuration

## Input

* add a HTTP Event Collector data input with a sourcetype of _json -> Ensure to enable tokens and disable SSL
* Update `/opt/pors/ansible.cfg` and any other with the settings from the Splunk HTTP Event Collector data input as below
~~~
callback_whitelist = splunk

[callback_splunk]
url = http://mysplunkinstance.example.com:8088/services/collector/event
authtoken = <add-your-token-here>
~~~

**Note:**
 
There is currently no way to ignore invalid SSL certificates when using HTTPS on the Splunk HTTP Event Collector. Valid SSL certificates work fine here though.