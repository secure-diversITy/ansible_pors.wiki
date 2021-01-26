## install ansible-legacy (interim task until all v1 issues have been resolved)


_**(The following might not be needed anymore, WIP, PORS v4.0 BETA)**_

PORS (Playbooks On Rails for Splunk) is expecting a multi-ansible installation as I currently prepare the full move to ansible v2.

That means:

* the ansible-playbook in your default PATH is expected to be 1.9 (!!!!) (and not: 2.x) 
* for all fully tested ansible v2 tasks a different binary is expected (means 2.x)

The best way to achieve the above is installing ansible v1.9 from your linux distro repositories and ansible v2 from their official git (see topic [interim-task-until-full-ansible-v2-compatible](https://github.com/secure-diversITy/ansible_pors/wiki/Installation#interim-task-until-full-ansible-v2-compatible) )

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