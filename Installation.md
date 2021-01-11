## Before you begin

Check and ensure you met the [requirements](https://github.com/secure-diversITy/ansible_pors/blob/README.md) first

At the moment PORS (Playbooks On Rails for Splunk) is expecting a multi-ansible installation as I currently prepare the full move to ansible v2.

That means:

* the ansible-playbook in your default PATH is expected to be 1.9 (!!!!) (and not: 2.x) 
* for all fully tested ansible v2 tasks a different binary is expected (means 2.x)

The best way to achieve the above is installing ansible v1.9 from your linux distro repositories and ansible v2 from their official git (see topic [interim-task-until-full-ansible-v2-compatible](https://github.com/secure-diversITy/ansible_pors/wiki/Installation#interim-task-until-full-ansible-v2-compatible) )

## Basics

### Where to install PORS?

Basically it can run wherever you like - as long as the [requirements](https://github.com/secure-diversITy/ansible_pors/blob/stable/REQUIREMENTS.md) are met and the system can reach everything it needs to (depends on what you want to do with PORS).

It does not conflict with a splunk installation and does not need much resources (1 CPU, 512 MB RAM). In an existing splunk> environment it should be installed on the MC (aka DMC, aka Management Console) otherwise (i.e. you start from scratch) it is recommended to let it run dedicated on the OS of your choice.

### Setup

create a data directory for PORS (here all inventories and user files will be stored):

~~~
mkdir -p /opt/pors_data
~~~

PORS local repository (3rd party apps, installation packages, ..)

~~~
mkdir -p /opt/pors_repo
~~~

download & install PORS to `/opt/pors`. 

Note: You can choose another directory but it is recommended to use the default. You need to adjust at least `roles_path` in your `ansible.cfg` but also sudoers and for sure `$HOME/.pors/vars`.

~~~
git clone https://github.com/secure-diversITy/ansible_pors.git /opt/pors
~~~

Setup PORS user:

You can use any username you like (just requires to change the pors variables) but it is recommended to use the username `pors`.

~~~
useradd pors
~~~


Initialize the PORS variable file (PORSUSER is whatever you chosen as PORS user):

~~~
su - $PORSUSER
cp /opt/pors/EXAMPLES/.pors_vars-example ${HOME}/.pors/vars
~~~

For editing `${HOME}/.pors/vars` see next page [Configuration](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration)

## INTERIM task until full ansible v2 compatible

download ansible-engine git (will setup ansible v2 in a different path):

~~~
mkdir -p /opt/splunk/ansible-git
git clone https://github.com/ansible/ansible.git
git checkout stable-2.8
~~~

## User setup to run PORS

PORS will run in its own user space and **cannot be started as the PORS user itself** nor as user `root`.
The reason for this is to be able to track:

1. who is currently using PORS
1. who did what changes with PORS (future use)

Basically that means: setup your normal user account and login as that user, then start PORS.

For convenience you can create this profile cmd `/etc/profile.d/pors.sh`:

(change PORSPATH and/or PORSINV if needed)

~~~
# call PORS
PORSPATH=/opt/pors
PORSINV=/opt/pors_data/inventories

alias pors="cd $PORSPATH && ./pors # requires to select an environment on start"
alias pors-prod="cd $PORSPATH && ./pors --env production -i $PORSINV/production/hosts"
alias pors-staging="cd $PORSPATH && ./pors --env staging -i $PORSINV/staging/hosts"
alias pors-dev="cd $PORSPATH && ./pors --env development -i $PORSINV/development/hosts"
~~~

## sudoers config

Edit and install the example sudoers file to be able to run PORS as another user (required).

`cp /opt/pors/EXAMPLES/sudoers.d-example /etc/sudoers.d/pors`


## Configuration

Go on here: [Configuration](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration)
