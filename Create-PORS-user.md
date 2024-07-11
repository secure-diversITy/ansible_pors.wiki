### About
You should ensure you have set the PORS user in your deployment template for new servers.
That way you will have it all set when needed.

Of course you can use PORS within your existing environment as long as you prepare your existing systems accordingly.

PORS (since v4.1) comes with a playbook (`playbooks/pors/create_pors_user.yml`) which helps in achieving this. 

There is one pre-requirement needed within your ansible.cfg (which usually should be `/home/pors/.ansible.cfg`):

~~~
[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=600s -o PasswordAuthentication=yes -o PreferredAuthentications=publickey,password
~~~

The new setting here is `-o PasswordAuthentication=yes -o PreferredAuthentications=publickey,password` in order to allow password based authentication.

The other pre-requirement is to initialize the authorized keys file for PORS:

~~~
mkdir -p /opt/pors_repo/common/ssh
cp ~/.ssh/ansible-pors_ed25519.pub /opt/pors_repo/common/ssh/authorized_keys_ansible-pors
~~~

The playbook will:

1. create a new PORS ssh key (if not done yet) on the PORS server
1. create the PORS user as defined (variable: `pors_ssh_user`, which can be different between PORS environments/inventories) - the user will be created without a password (as PORS uses ssh keys only)
1. disable account and password expiry
1. adds the PORS ssh key into authorized_keys of the PORS user
1. gives root permissions (no pw prompt) to the PORS user
1. test ssh key login
1. test becoming root

### Required variables:
- `target`: the target(s) which can be a single or multiple host(s) or ansible groups (syntax identical to `hosts` definition in a playbook)
- `tmp_ssh_user`: any existing account which has root permissions on the target(s)

### Optional variables:
- `tmp_ssh_password`*: the corresponding password of `tmp_ssh_user` (should be either unspecified or set in your [vault](Configuration#encryption-aka-vault)!)
- `username_uid`: the target username and group UID of the PORS user

_*) while the variable itself is required it is not necessary setting it as an extra variable on the cmdline. Actually the recommended approach is not(!) setting it on the cmdline so others cannot access that sensitive value. If unset you get prompted so the play becomes interactive. If you need to stay non-interactive you can set `tmp_ssh_password` in your [vault](Configuration#encryption-aka-vault). Only as a last resort specify it on the cmdline - and keep in mind that this might be a breach of security as others having physical access to the PORS server can see it in the process list and/or cmd history of the PORS user account. Do not set `tmp_ssh_password` as a group/host variable for the same reasons._

### Example calls:

interactive mode (recommended - see above):
~~~
ansible-playbook \
   --ask-vault-pass \
   -i /opt/pors_data/inventories/staging/hosts \
   playbooks/pors/create_pors_user.yml \
   -e 'target=myhostname.somewhere.local tmp_ssh_user=tmpadm username_uid=99999' \
   -vvv
~~~

fully non-interactive mode (**not** recommended - see above):
~~~
ansible-playbook \
   --vault-password-file /path/to/vaultpassword.file \
   -i /opt/pors_data/inventories/staging/hosts \
   playbooks/pors/create_pors_user.yml \
   -e 'target=myhostname.somewhere.local tmp_ssh_user=tmpadm tmp_ssh_password=abc123 username_uid=99999' \
   -vvv
~~~


### Idem-potency/What happens when re-executing?

The tasks are half-idempotent that means some parts will be done again (e.g. disabling account expiry) as there is no Ansible module for it (yet). This is not an issue at all though so you can use the above again on the same target(s). That way you can update e.g the ssh key or change the user UID etc with the same playbook call.