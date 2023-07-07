# About

PORS's app management can access your own or any public git server in order to fetch the latest apps.

## Common pre-requirements

### git user account

Accessing your git server will happen as the defined **splunk** user from the **remote** machine (i.e not the PORS user). Some git repositories require having a SSH key set up even for reading an org/project and even if you do not have that requirement it is recommended following this step regardless.

First of all generate (e.g on the PORS server) a new temporary SSH key:

1. `ssh-keygen -a 100 -t ed25519 -N '' -f privkey.pem`
1. `cat privkey.pem | tr -d '\n'` (in your [VAULT](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration#encryption-aka-vault) set "vault_ssh_**privkey**_splunk" with this output)
1. `ssh-keygen -y -f privkey.pem` (in your [VAULT](https://github.com/secure-diversITy/ansible_pors/wiki/Configuration#encryption-aka-vault) set "vault_ssh_**pubkey**_splunk" with this output)
1. `rm privkey.pem`

The private key will be pushed automatically to any splunk instance when doing a "Configure" task within PORS.

### repository structure

PORS expects the following repository structuring:

1. One repo per app (i.e. not 1 repo with all apps within)
1. repo name = app name
1. no app-name sub dir within the repo (just the content of the app)
1. all apps are located in 1 "organisation" (github) or "group" (gitlab)
1. every PORS environment can have its own repo location, of course

Github example: https://github.com/secure-diversITy/splunkapp_sd_dell_perc<br/>
(secure-diversITy = organisation, splunkapp_sd_dell_perc = app name)

Gitlab example: https://gitlab.com/LineageOS/android/android_system_core<br/>
(LineageOS = group, android = sub-group, android_system_core = app name, `gitlab_groupname = LineageOS%2Fandroid` )


## Gitlab (self-hosted or gitlab.com)

1. set `git_server` within `/opt/pors_data/inventories/<environment>/group_vars/all/git.yml` to the API URL of the gitlab server.<br/>Example: `https://gitlab.com/api`<br/>
1. set `git_server_type` to `gitlab`
1. set `gitlab_groupname`. PORS expects all repos (aka "projects") within a single "group". If the group name contains spaces or other special characters or when being a subgroup the group name must be URL-encoded (see [example above](git_access#common-pre-requirements)).
1. set `git_access_type` to either `http` or `ssh` (note: `http` includes https repos as well and is recommended)<br/>If you plan to use `ssh` instead the user defined in `remote_system.local_gituser` must have its public key allowed in all repos of that gitlab group.
1. create a gitlab user account for PORS (e.g. `ansible_pors`)
1. create a **personal access token** for that PORS user: https://gitlab.com/-/profile/personal_access_tokens
   * read-only access for the API is sufficient (Scopes: `read_api`, `read_repository`)
   * this user token must have access to the specified group name and so all projects within
1. store this token in your vault as: `vault_git_ro_token` <br/>
(`ansible-vault edit /opt/pors_data/inventories/<environment>/group_vars/all/vault.yml --ask-vault-pass`)
1. start PORS, choose -> `Link-app` -> choose `gitlab` -> enjoy :)

## Github (self-hosted or github.com)

1. set `git_server` within `/opt/pors_data/inventories/<environment>/group_vars/all/git.yml` to the API URL of the apps github organisation.<br/>Example: `https://api.github.com/orgs/secure-diversITy`<br/>(of course it will work with an user URL instead, too but that would be uncommon in companies)<br/>
You have to construct the correct string as defined on https://api.github.com (github.com hosted). Usually that means:<br/>
   * **Organization** (recommended):<br/>`https://api.github.com/orgs/{org}` (github.com) or<br/>`https://<your-github-server>/api/v3/orgs/{org}` (self-hosted)<br/>(replace `{org}` with the organization name as in the example above)
   * **User** (for testing etc):<br/>`https://api.github.com/users/{user}` (github.com)<br/>`https://<your-github-server>/api/v3/users/{user}` (self-hosted)<br/>(replace `{user}` with the actual username)
1. set `git_server_type` to `github`
1. set `git_access_type` to either `http` or `ssh` (note: `http` includes https repos as well and is recommended)<br/>If you plan to use `ssh` the user defined in `remote_system.local_gituser` must have its public key allowed in all repos of that github organization.
1. set `git_default_branch_override` only when you do not want to let PORS auto-detect the default branch of your git repo's
1. create a github user account for PORS (e.g. `ansible_pors`)
1. create a **personal access token** for that PORS user as described [here](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token)
   * read-only access for the API is sufficient - unfortunately github [has no read-only scope](https://docs.github.com/en/developers/apps/scopes-for-oauth-apps) to access all repos so you have to select read/write (Scopes: `repos`)
   * this user token must have access to all your app repos, projects, groups
   * when using SAML authentication you also have to follow [this](https://docs.github.com/en/github/authenticating-to-github/authorizing-a-personal-access-token-for-use-with-saml-single-sign-on)
1. store this token in your vault as: `vault_git_ro_token` <br/>
(`ansible-vault edit /opt/pors_data/inventories/<environment>/group_vars/all/vault.yml --ask-vault-pass`)
1. start PORS, choose -> `Link-app` -> choose `github` -> enjoy :)