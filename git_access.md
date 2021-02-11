# About

PORS's app management can access your own or any public git server in order to fetch the latest apps.

## Common pre-requirements

PORS expects the following repository structuring:

1. One repo per app (i.e. not 1 repo with all apps within)
1. repo name = app name
1. no app-name sub dir within the repo (just the content of the app)
1. all apps are located in 1 github "organisation" (1 per PORS environment)

Example: https://github.com/secure-diversITy/splunkapp_sd_dell_perc



## Gitlab (self-hosted or gitlab.com)

**_doc in progress_**

1. create a gitlab user account for PORS (e.g. `ansible_pors`)
1. create a **personal access token** for that PORS user: https://gitlab.com/-/profile/personal_access_tokens
   * read-only access for the API is sufficient (Scopes: `read_api`, `read_repository`)
   * this user token must have access to all your app repos, projects, groups

## Github (self-hosted or github.com)

1. set `git_server` within `/opt/pors_data/inventories/<environment>/group_vars/all/git.yml` to the API URL of the apps github organisation.<br/>Example: `https://api.github.com/orgs/secure-diversITy`<br/>(of course it will work with an user URL instead, too but that would be uncommon in companies)<br/>
You have to construct the correct string as defined on https://api.github.com . Usually that means:<br/>
   * **Organization** (recommended): `https://api.github.com/orgs/{org}`<br/>(replace `{org}` with the organization name as in the example above)
   * **User** (for testing etc): `https://api.github.com/users/{user}`<br/>(replace `{user}` with the actual username)
1. set `git_server_type` to `github`
1. set `git_access_type` to either `http` or `ssh` (note: `http` includes https repos as well and is recommended)<br/>If you plan to use `ssh` here the user defined in `remote_system.local_gituser` must have its public key allowed in all repos of that github organization.
1. create your access token: https://github.com/settings/tokens (Personal access token)
1. It needs read-only access for the above github organization, i.e. where all your apps are stored
1. store this token in your vault as: `vault_git_ro_token` <br/>
(`ansible-vault edit /opt/pors_data/inventories/<environment>/group_vars/all/vault.yml --ask-vault-pass`)
1. start PORS, choose -> `Link-app` -> choose `github` -> enjoy :)