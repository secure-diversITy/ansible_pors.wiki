# About

PORS's app management can access your own or any public git server in order to fetch the latest apps.

## Common pre-requirements

PORS expects the following repository structuring:

1. One repo per app (i.e. not 1 repo with all apps within)
1. repo name = app name
1. no app-name sub dir within the repo (just the content of the app)

Example: https://github.com/secure-diversITy/splunkapp_sd_dell_perc



## Gitlab

_doc in progress_

## Github

1. create your access token: https://github.com/settings/tokens (Personal access token)
1. It needs read-only access only for all orgs, repos where you apps are stored
1. store this token in your vault as: `vault_git_ro_token` <br/>
(`ansible-vault edit /opt/pors_data/inventories/<environment>/group_vars/all/vault.yml --ask-vault-pass`)
1. set `git_server` within `/opt/pors_data/inventories/<environment>/group_vars/all/git.yml` to either `api.github.com` or to your internal server's FQDN
1. set `git_server_type` to `github`
1. tbc