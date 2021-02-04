# About

PORS can be used as an ultimate all-in-one app deployment system. 

**No need to login to your deployer, masternode, deploymentserver, single instances anymore!** Just use PORS to push the apps to the right places. 

All that **without interfering with the splunk deployment mechanism**! You can use PORS one day and the other doing it manually as well! **Everything is compatible between**.

## Manage your app(s)

### ... as a compressed pre-packaged file

When using 3rd party packages or you simply do not want to use a git repo (why??) then PORS is able to manage these as well.<br/>
Most common example is when you download an app from [apps.splunk.com](https://apps.splunk.com) and do not want to store that in your git.

Repo directories (on your PORS server):

1. splunk supported apps: `/opt/pors_repo/staging/apps/splunk/`
1. any other app: `/opt/pors_repo/staging/apps/other/`

Just put the app here and PORS will detect it. Note: Keep it in its packaged format!

PORS supports these file extensions: `.tar | .tgz | .spl`

### ... stored in Gitlab

(doc follow asap)

### ... stored in Github (WIP)

WIP - unfinished

## Link app(s)

1. start PORS
1. select "Link-app"
1. choose the target
1. choose the method (local,gitlab,github)
1. choose the app(s)


## (Re-)Deploy app(s)

1. start PORS
1. select "Deploy-apps"
1. decide if you want to deploy `ALL` apps linked to a target group or select `Choose` if you want to deploy specific app(s) only
