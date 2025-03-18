# PORS Server Setup

Basically PORS can run wherever you like - as long as the requirements are met and the system can reach everything it needs to (depends on what you want to do with PORS).

It is recommended using a dedicated system for PORS even though in an existing splunk> environment it might be installed on the MC (aka DMC, aka Management Console, aka Monitoring Console).

The following is the recommended setup for your PORS server:

## Hardware / System

PORS can run on any modern Linux OS you like (**tested on: RHEL, CentOS, SuSE**).<br/>
The target systems which should be managed by PORS can be any current Linux OS while it has been tested on RHEL, CentOS, SuSE only.

For the rest checkout the following table:

||Minimum|up to 20 systems|More then 20 systems|
|:--|:--|:--|:--|
|**CPU***|1|4|8|
|**RAM***|768 MB|2 GB|4 GB|
|**Network***|100Mbps|1Gbps|>1Gbps|
|**Disk***|2 x 20GB|2 x 20GB|2 x 20GB|
|**Where***|parallel on an existing system|parallel or dedicated|dedicated|

_*CPU:_<br/>_CPU power is mainly needed when it comes to multi-tasks actions like for example installing or upgrading splunk. So it depends on your usage, of course. Let's say you want to setup just one environment but then only adding a new system from time to time the minimum settings is likely enough. If you re-deploy every week 10 new systems or re-create new environments then you can save time by using more CPU cores._

_*RAM:_<br/> _The actual minimum depends on your OS choice and if you run any other applications (not recommended) ont the same machine_

_*Network:_<br/>_your network speed can be a (first) bottleneck when it comes to do heavy tasks like installing/upgrading splunk/cribl: so the recommendation is here "as fast as possible" :)_

_*Disk:_<br/>_See next topic_

_*Where:_<br/>_As mentioned above you can install PORS even in parallel to an existing server (e.g the splunk MC or another complete different server). Regardless whenever possible it is recommended to have it run dedicated even when starting small (from experience landscapes grow / not shrink usually and even though it is simple to migrate PORS from one server to another it might be better starting with a small VM which can be extended when needed instead). Other then that: PORS has no known issues with any application when run in parallel - so it is all about resources and ease for administrating._

#### Disks/Partitions

- **20 GB:** `/` for the OS (size and other partitions are up to you. it can be just like your standard OS setup)
- **20 GB:** `/opt` for PORS (this amount of space should be available for just PORS, so if you have other applications installed in `/opt` adjust that value accordingly)

Create the following directories:

~~~
mkdir -p /opt/pors_data /opt/pors_repo /opt/pors
~~~

#### PORS directories explained

- `/opt/pors`: installation directory of PORS itself
- `/opt/pors_repo`: local PORS repository: 3rd party apps, installation packages, ..
- `/opt/pors_data`: user inventories & files, will be pushed to your own git repository

## Software

### Packages

The following is needed to be installed on your PORS server:

- `bash` (no other shell supported)
- `vim`
- `git` (client)
- `ansible` (min = 2.8, max = 2.X)
- `python2-jmespath` or `python3-jmespath` - if you plan to connect to a git server (gitlab,github)
- `dialog`
- `python` >= v2.7
- `python` >= v3.x (required for: Google CP, Proxmox VE, but as v3 is the future more and more things will depend on it)
- `openssh` (client + server)
- several standard GNU linux tools like: `grep`, `sed`, `tar`, `cat`
- python bindings for selinux*: depends on your distribution but usually should be one of: <br/>`libselinux-python` or `libselinux-python3` or `python3-libselinux`  or `python3-selinux`

Example call of the above on a recent RHEL/Rocky/AlmaLinux v9: 

~~~
dnf install bash vim python3-jmespath python3 openssh git ansible-core dialog python3-libselinux
~~~

(*) _Some ansible modules (like the standard "copy") will require selinux bindings even though you do not make any use of selinux at all. So it is required to have it installed on the PORS server_

### Install PORS

download & install PORS to `/opt/pors`. 

Note: You can choose another directory but it is highly recommended to use the default. You need to adjust at least `roles_path` in `ansible.cfg` but also sudoers and for sure `$HOME/.pors/vars`.

~~~
cd /opt/pors
git clone https://github.com/secure-diversITy/ansible_pors.git .
~~~

Setup the PORS user:

You can use any username you like (just requires to change the pors variables) but it is highly recommended to use the username `pors`. All future references will reference the username `pors` though.

~~~
useradd pors
chown pors:pors -R /opt/pors /opt/pors_data /opt/pors_repo
passwd -x -1 pors
~~~

Initialize the PORS variable file (PORSUSER is whatever you chosen as PORS user):

~~~
su - pors
mkdir ${HOME}/.pors/
cp /opt/pors/EXAMPLES/.pors_vars-example ${HOME}/.pors/vars
~~~

For editing `${HOME}/.pors/vars` see next page [Configuration](Configuration)


### PORS user setup

PORS will run in its own user space and **cannot be started as the PORS user itself** nor as user `root`.
The reason for this is to be able to track:

1. who is currently using PORS
1. who did what changes with PORS (future use)

Basically that means: setup your normal user account and login as that user, then start PORS.

For convenience you can create this profile alias file `/etc/profile.d/pors.sh` (change PORSPATH and/or PORSINV if needed):

`<switch back to root user>`
~~~
cp /opt/pors/EXAMPLES/pors-server.profile.d-example /etc/profile.d/pors.sh
~~~

#### sudoers config

Edit and install the example sudoers file to be able to run PORS as another user (required).

~~~
cp /opt/pors/EXAMPLES/pors-server.sudoers.d-example /etc/sudoers.d/pors
~~~

(add/change `User_Alias USERAE=` to your needs. Using groups here is recommended) 

## Ansible requirements

PORS uses some ansible galaxy collections by the community (e.g. pam_limit). Use the following command to install these (mandatory if you plan to install / configure splunk or cribl logstream):

~~~
sudo su - pors
cd /opt/pors
ansible-galaxy install -f -r roles/requirements.yml --force-with-deps

# older ansible versions (v2.9 and earlier) cannot handle requirement files
# if you are on such an old version do this instead:
# 1. cat roles/requirements.yml # -> identify all collection names
# 2. ansible-galaxy collection install <collection1> <collection2> ...
# e.g.: "ansible-galaxy collection install community.general community.crypto ansible.posix"
~~~

... if you plan to use the [vSphere](vsphere) integration, then also execute:
```
sudo su - pors
cd /opt/pors
ansible-galaxy collection install community.vmware
```

... if you plan to use the [Google cloud](googlecp) integration then also execute:

~~~
sudo su - pors
cd /opt/pors
ansible-galaxy install -f -r roles/requirements_gcp.yml --force-with-deps
~~~


# Target servers / OS - template requirements

The target servers which should be managed by PORS need to be prepared once. When using PORS to deploy a virtual machine set this in your base template. For an existing environment you have to do it once manually.

## PORS ssh account

### general

You are free to choose any username you like for the SSH account on all your servers you want to manage. Just set it up in [pors.yml (pors_ssh_user)](https://github.com/secure-diversITy/ansible_pors/blob/develop/EXAMPLES/inventories/staging/group_vars/all/pors.yml).

Next step is creating a SSH key on your PORS server which will be used to connect:

~~~
sudo su - pors
ssh-keygen -a 100 -t ed25519 -N '' -f ~/.ssh/id_ed25519
~~~

Adding the public key to the PORS vault variable: `vault_ssh_pubkey_pors` will enable the deployment of that key into `~/.ssh/authorized_keys` on remote servers - where supported (e.g. during proxmox VM deployment).
If your environment is not supported by the automatic approach you have to ensure that the above key is set in your OS template and that it gets placed on any existing machine you want to manage with PORS into the PORS' user account in `~/.ssh/authorized_keys`:
~~~
cat ~/.ssh/id_ed25519.pub
~~~

### Account note

It is highly recommended to ensure that the PORS user in your OS template or when adding it to your existing servers has no password expiration. If you are able to track password expiration and can ensure that it get extended in time feel free though.

### Permissions

Ansible cannot be limited to specific sudo commands as explained [here](https://docs.ansible.com/ansible/latest/user_guide/become.html#privilege-escalation-must-be-general).
So what permissions are actually required to run PORS on the target servers? While parts of PORS would run without full root permissions most features will become useless or even break without it.

Several tasks require obviously root permissions like VM deployment (add,format disks etc) or setting ulimits but also installing and upgrading splunk as PORS will enable systemd/initd services, create the splunk user and more. 

**TL;DR:**<br/>
use the recommended approach and set the following in your OS template and / or existing servers:

`echo -e "# Ansible management for the splunk> platform\nansible-pors\tALL=(ALL)\tNOPASSWD: ALL\n" > /etc/sudoers.d/ansible-admin-root`

That will allow the user `ansible-pors` (adjust if needed) to execute any command without prompting for a password.

On the other site some tasks won't actually require root permissions at all, e.g. when you just want to use the App deployment feature of PORS it should work even without full root permissions while this is completely untested.

## TTY in sudoers

Ensure the following is **not set** in your sudoers config:

`Defaults requiretty`

# PORS app

check the PORS app installation guide here: [PORS Splunk App](pors_app)

# Configuration

Go on here: [Configuration](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration)
