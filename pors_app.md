# Playbooks-On-Rails App (PORA)

PORA is the companion app for Playbooks-On-Rails for Splunk (PORS). It will show some useful information of any playbook run made by PORS.

The main idea and some basic dashboard structures coming from the "_Ansible for Splunk_" app made by Deloitte (available [here](https://splunkbase.splunk.com/app/4023)) but PORA is highly optimized and fully adapted to PORS, several bugs fixed, features added, more detailed .. overall there isn't much left from the origin source ;)

Even though this app has been adapted to work best when using PORS it can be used to visualize any Ansible playbook runs as well.

# Download

* fresh from the sources: [here](https://github.com/secure-diversITy/splunkapp_sd_pors/releases/latest)
  * note: in order to receive updates from splunkbase later it is required to re-package the correct app path:
    * download & extract the tgz from github
    * rename the folder `splunkapp_sd_pors` to `sd_pors`
    * re-package it `tar cvzf sd_pors.tgz sd_pors`
    * follow the rest of the guide
* from splunk app base: [here](https://splunkbase.splunk.com/app/5578) **(currently in review so not yet avail!)**

# Installation

on

* your SearchHead (or cluster)
* a HEC server (which can be the same then the SH of course)

how

* as you would install any splunk app ;)

# Configuration

## On a splunk HEC server

Any splunk server could act as a HEC (HTTP Event Collector) but as part of your splunk infrastructure strategy you should have specific "Active Input" and/or HEC servers which you should use for the next steps.

### generate a token uuid

generate a token uuid by executing this on a linux terminal (does not matter where):
* `uuidgen`

the official way doing that is using:
* `splunk http-event-collector create pors -uri https://localhost:8089`

Unfortunately this will create an entry in the splunk hec app (`splunk_httpinput/local/inputs.conf`) and I like to keep things together which belongs together. The above `uuidgen` command produces a unique id like the splunk command does and works as it should.

### configure by inputs.conf file (recommended)

add the following to your `sd_pors/local/inputs.conf`:

~~~
[http://pors]
disabled = 0
token = <generated-token-uuid>
index = <your-index-name-here>
indexes = <your-index-name-here>
~~~

### configure by the Splunk web UI

* in the Splunk web UI choose **Data inputs** -> **HTTP Event Collector** -> open "HTTP Event Collector" (do not create a new one)
* click **Global Settings**:
  * set **All Tokens** -> **enabled**
  * uncheck **Enable SSL** (you can leave SSL enabled but check the note below)
* now you are able to enable the PORS collector by pressing **enable**
* configure the pors collector by pressing **edit**:
   |Option|value|
   |-|-|
   |name| `pors` (do not change)|
   |sourcetype|`_json` (do not change)|
   |allowed index| `<choose-your-index>`|
   |default index| `<choose-your-index>`|
* add this line below the `[http://pors]` stanza within `sd_pors/local/inputs.conf`:
  * `token = <generated-token-uuid>` (see [above](wiki/pors_app/_edit#generate-a-token-uuid))


**Note:**
 
There is currently no way to ignore invalid SSL certificates when using HTTPS on the Splunk HTTP Event Collector. Valid SSL certificates work fine here though.
If you want to use SSL you have to create a new collector within `sd_pors/local/inputs.conf` (or when using the web UI ensure the context is set to PORA) with the details provided above.


## On your Ansible server

### when using PORS

* Copy `/opt/pors/ansible.cfg` to the PORS home directory
~~~
sudo su - pors
cp /opt/pors/ansible.cfg ~/
~~~
* then edit the ansible.cfg within the PORS home directory and update it with the settings from the Splunk HTTP Event Collector data input as below:
~~~
callback_whitelist = splunkpors

[callback_splunkpors]
url = http://<mysplunkinstance.example.com:8088>/services/collector/event
authtoken = <add-your-token-here>
~~~
obviously replace `<mysplunkinstance.example.com:8088>` with the real splunk HEC name and port and `<add-your-token-here>` with the token generated.

### when not using PORS

* Update `/etc/ansible/ansible.cfg` or the one in your home directory (recommended: copy the global one there and edit it here) from the Splunk HTTP Event Collector data input as below
~~~
callback_whitelist = splunk

[callback_splunk]
url = http://<mysplunkinstance.example.com:8088>/services/collector/event
authtoken = <add-your-token-here>
~~~
obviously replace `<mysplunkinstance.example.com:8088>` with the real splunk HEC name and port and `<add-your-token-here>` with the token generated.

## On your SearchHead

change the **eventtype** of `pors_plays`:

* replace `index=main` with your chosen index name

either do that in the web UI of splunk or add this to your `sd_pors/local/eventtypes.conf`:
~~~
[pors_plays]
search = index=<your-index-name-here> sourcetype=pors:plays
~~~

Alerts tab within the app:

* check if the **alert** matches your needs, adapt if needed and **enable** it to get alerted when there were any failed plays.