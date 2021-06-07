# Playbooks-On-Rails App (PORA)

PORA is the companion app for Playbooks-On-Rails for Splunk (PORS). It will show some useful information of any playbook run made by PORS.

The main idea and some basic dashboard structures coming from the "_Ansible for Splunk_" app made by Deloitte (available [here](https://splunkbase.splunk.com/app/4023)) but PORA is highly optimized and fully adapted to PORS, several bugs fixed, features added, more detailed .. overall there isn't much left from the origin source ;)

Even though this app has been adapted to work best when using PORS it can be used to visualize any Ansible playbook runs as well.

# Download

* fresh from the sources: [here](https://github.com/secure-diversITy/splunkapp_sd_pors/releases/latest)
* from splunk app base: [here](https://splunkbase.splunk.com/app/5578) **(currently in review so not yet avail!)**

# Installation

on

* SearchHead (or cluster)
* your HEC server (which can be the same then the SH of course)

how

* and as you would install any splunk app ;)

# Configuration

## On a splunk HEC server

Any splunk server could act as a HEC (HTTP Event Collector) but as part of your splunk infrastructure strategy you should have specific "Active Input" and/or HEC servers which you should use for the next steps:

* add a HTTP Event Collector data input with a sourcetype of _json -> Ensure to enable tokens and disable SSL (you can enable SSL but check the note below)

or using a conf file:

add the following to your `sd_pors/local/inputs.conf`:

~~~
[http://pors]
disabled = 0
token = <add-your-token-here>
index = <your-index-name-here>
~~~

**Note:**
 
There is currently no way to ignore invalid SSL certificates when using HTTPS on the Splunk HTTP Event Collector. Valid SSL certificates work fine here though.

## On your PORS server

* Update `/opt/pors/ansible.cfg` and any other with the settings from the Splunk HTTP Event Collector data input as below
~~~
callback_whitelist = splunk

[callback_splunk]
url = http://mysplunkinstance.example.com:8088/services/collector/event
authtoken = <add-your-token-here>
~~~


## On your SearchHead

change the **eventtype** of `pors_plays`:

* replace `index=_internal` with your chosen index name

either do that in the web UI of splunk or add this to your `sd_pors/local/eventtypes.conf`:
~~~
[pors_plays]
search = index=<your-index-name-here> sourcetype=pors:plays
~~~

Alerts tab within the app:

* check if the **alert** matches your needs, adapt if needed and **enable** it to get alerted when there were any failed plays.