## Before you begin

Check and ensure you met the [requirements](https://github.com/secure-diversITy/ansible_pors/blob/README.md) first

At the moment PORS (Playbooks On Rails for Splunk) is expecting a multi-ansible installation as I currently prepare the full move to ansible v2.

That means:

* the ansible-playbook in your default PATH is expected to be 1.9 (!!!!) (and not: 2.x) 
* for all fully tested ansible v2 tasks a different binary is expected (means 2.x)

The best way to achieve the above is installing ansible v1.9 from your linux distro repositories and ansible v2 from their official git (see topic [interim-task-until-full-ansible-v2-compatible](https://github.com/secure-diversITy/ansible_pors/wiki/Installation#interim-task-until-full-ansible-v2-compatible) )

## Basics

create a data directory for PORS (here all inventories and user files will be stored):

~~~
mkdir -p /opt/pors_data
~~~

download & install PORS to `/opt/pors`

~~~
git clone https://github.com/secure-diversITy/ansible_pors.git /opt/pors
~~~

Initialize the PORS variable file:

~~~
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

## ~/.bashrc

add this to the bashrc of the user who will execute **pors**:

(change AEINSTPATH if needed)

~~~
# call ansible engine
AEINSTPATH=/opt/pors

F_CALLAE(){
        ARGS="$@"
        #echo calling ae with $ARGS
        (cd $AEINSTPATH;./pors $ARGS)
}

alias pors="F_CALLAE $@"
~~~

## Configuration

Go on here: [Configuration](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration)
