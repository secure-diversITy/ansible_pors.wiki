## Before you begin

_**(The following might not be needed anymore, WIP, PORS v4.0 BETA)**_

At the moment PORS (Playbooks On Rails for Splunk) is expecting a multi-ansible installation as I currently prepare the full move to ansible v2.

That means:

* the ansible-playbook in your default PATH is expected to be 1.9 (!!!!) (and not: 2.x) 
* for all fully tested ansible v2 tasks a different binary is expected (means 2.x)

The best way to achieve the above is installing ansible v1.9 from your linux distro repositories and ansible v2 from their official git (see topic [interim-task-until-full-ansible-v2-compatible](https://github.com/secure-diversITy/ansible_pors/wiki/Installation#interim-task-until-full-ansible-v2-compatible) )

## Basics

### PORS requirements

The following is needed to be installed on your PORS server:

- `bash` (no other shell supported)
- `vim`
- `git` (client)
- `ansible` (min = 2.8, max = 2.9)
- `dialog`
- `python` >= v2.7
- `python` >= v3.x (Proxmox VE, but as v3 is the future more and more things will depend on it)
- `openssh` (client +server)
- several standard GNU linux tools like: `grep`, `sed`, `tar`, `cat`
- `libselinux-python`* (RHEL) | `python3-selinux`* (SuSE)

(*) _Some ansible modules (like the standard "copy") will require selinux bindings even though you do not make any use of selinux at all. So it is required to have it installed on the PORS server_

### Where to install PORS?

Basically it can run wherever you like - as long as the [requirements](https://github.com/secure-diversITy/ansible_pors/blob/stable/REQUIREMENTS.md) are met and the system can reach everything it needs to (depends on what you want to do with PORS).

It does not conflict with a splunk installation and does not need much resources (1 CPU, 512 MB RAM). In an existing splunk> environment it should be installed on the MC (aka DMC, aka Management Console) otherwise (i.e. you start from scratch) it is recommended to let it run dedicated on the OS of your choice.

### Setup

As recommended in the [requirements](#PORS_requirements) you should have 3 separate partitions already. 

If you want to have everything in 1 partition you need to create the following directories (otherwise skip that and proceed with download & install):

~~~
mkdir -p /opt/pors_data /opt/pors_repo /opt/pors
~~~

download & install PORS to `/opt/pors`. 

Note: You can choose another directory but it is recommended to use the default. You need to adjust at least `roles_path` in `ansible.cfg` but also sudoers and for sure `$HOME/.pors/vars`.

~~~
cd /opt/pors
git clone https://github.com/secure-diversITy/ansible_pors.git .
~~~

Setup PORS user:

You can use any username you like (just requires to change the pors variables) but it is recommended to use the username `pors`.

~~~
useradd pors
chown pors:pors -R /opt/pors /opt/pors_data /opt/pors_repo
~~~


Initialize the PORS variable file (PORSUSER is whatever you chosen as PORS user):

~~~
su - $PORSUSER
cp /opt/pors/EXAMPLES/.pors_vars-example ${HOME}/.pors/vars
~~~

For editing `${HOME}/.pors/vars` see next page [Configuration](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration)

## install ansible-legacy (interim task until all v1 issues have been resolved)

_**(The following might not be needed anymore, WIP, PORS v4.0 BETA)**_

download ansible-git (will setup ansible v1.9 in a different path):

~~~
mkdir -p /opt/ansible-legacy
git clone https://github.com/ansible/ansible.git /opt/ansible-legacy -b stable-1.9
~~~

adjust `$HOME/.pors/vars`:
~~~
ABIN=/opt/ansible-legacy/ansible-playbook
A2BIN=<your-ansible-v2-path>/ansible-playbook
      (usually: /usr/bin/ansible-playbook. Setting this var is mandatory when ABIN has been set!)
~~~

## User setup to run PORS

PORS will run in its own user space and **cannot be started as the PORS user itself** nor as user `root`.
The reason for this is to be able to track:

1. who is currently using PORS
1. who did what changes with PORS (future use)

Basically that means: setup your normal user account and login as that user, then start PORS.

For convenience you can create this profile alias file `/etc/profile.d/pors.sh` (change PORSPATH and/or PORSINV if needed):

`cp /opt/pors/EXAMPLES/pors-server.profile.d-example /etc/profile.d/pors.sh`


## sudoers config

Edit and install the example sudoers file to be able to run PORS as another user (required).

`cp /opt/pors/EXAMPLES/pors-server.sudoers.d-example /etc/sudoers.d/pors`

(add/change `User_Alias USERAE=` to your needs. Using groups here is recommended) 

## Configuration

Go on here: [Configuration](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration)
