# About

PORS can be used as an ultimate all-in-one app deployment system. 

**No need to login to your deployer, masternode, deploymentserver, single instances anymore!** Just use PORS to push the apps to the right places. 

All that **without interfering with the splunk deployment mechanism**! You can use PORS one day and the other doing it manually as well! **Everything is compatible between**.

## Apps as a compressed file

When using 3rd party packages or you simply do not want to use a git repo (why??) then PORS is able to manage these as well.<br/>
Most common example is when you download an app from [apps.splunk.com](https://apps.splunk.com) and do not want to store that in your git.

Repo directories (on your PORS server):

1. splunk supported apps: `/opt/pors_repo/staging/apps/splunk/`
1. any other app: `/opt/pors_repo/staging/apps/other/`

Just put the app here and PORS will detect it. Note: Keep it in its packaged format!

PORS supports these file extensions: `.tar | .tgz | .spl`

## Apps stored in Gitlab

(doc follow asap)

## Apps stored in Github (WIP)

WIP - unfinished