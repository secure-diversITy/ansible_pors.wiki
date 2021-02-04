## Extending / Customizing PORS

PORS comes with a whole bunch of roles and playbooks but sometimes that is not enough - or the way how PORS handles things does not met your requirements.

For this it is highly recommended to NOT change the main PORS installation directory (usually `/opt/pors`) but instead make use of custom roles and playbooks folders.

The default paths for your custom roles and playbooks:

~~~
/opt/pors_data/custom/roles
/opt/pors_data/custom/playbooks
~~~

If you want to user **other** paths you have to modify the PORS ansible.cfg here:

`{pors_install_dir}/ansible.cfg` (i.e. usually: `/opt/pors/ansible.cfg`)

and change 

- `roles_path` if using a custom `/roles` path.
- `callback_plugins` if using a custom PORS installation directory

Hint: the _playbooks_ dir must not be specified anywhere as you would call your own playbooks with the full path anyways. This might change in the future so better keep the above path naming to avoid future issues.

Now you can place your custom roles and playbooks without interfering with the main PORS installation directory (so upgrading PORS will not break your customizations).

