# Deploy your splunk infrastructure

PORS is able to deploy a blank VM on supported cloud providers (see [Configuration](Configuration)).

1. Follow all configuration instructions according to your virtual environment
1. start PORS
1. select "VM-Management"
1. select your cloud environment
1. follow the instructions

This PORS action item will:

- deploy a fresh VM based on a given template in a given environment
- configure the hardware of that VM based on defaults and/or user settings
- install all requirements for splunk + PORS on the new VM
- upgrade the system
- configure and optimize the system for splunk

This PORS action item will **not**:

- _install_ splunk - for this go on with: [Install Splunk](install_splunk)