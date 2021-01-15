## (Re-)Configure splunk instances

PORS will do all the hard configuration stuff for you.

1. Ensure you properly set all yml files according to [Configuration](Configuration))
1. start PORS and select "Configure"
1. Choose the splunk role you want to apply and when on a blank new infrastructure follow the next topic briefly

#### Order for a complete new infrastructure

It is a higly recommended configuring splunk instances in the following order to avoid configuration issues:

1. MasterNode
1. all PeerNodes
1. LicenseMaster
1. DeploymentServer
1. any standalone (i.e **NOT** clustered) SearchHeads
1. ActiveInput's (e.g. DB-Connect instances, opsec lea etc)
1. all HeavyForwarders
1. Deployer
1. all SHC members
1. very last step should be the ManagementConsole (if you install that any time sooner you need to re-apply the DMC config in PORS)

### This PORS action item will

- fully automate the configuration of the selected splunk type
- re-apply any changed item when needed only (settings are [idempotent](https://en.wikipedia.org/wiki/Idempotence))

### This PORS action item will not

- destroy anything when re-applying a role config on an already configured instance


## Re-applying splunk role settings

Some actions like:

- add a new / extended license(s) -> Role LicenseMaster
- adding foreign splunk instances -> Role ManagementConsole (see the following)

will likely require to re-apply the splunk role. 

PORS should take care of adding a new instance to the ManagementConsole when deploying a new instance automatically but if the instance was not installed by PORS or was already existent before you had setup PORS you would need to re-apply the ManagementConsole role to make them appear in the MC etc.

Other possible use-cases are when you change something, e.g the replication factor in your indexer cluster etc. Then you would re-apply _MasterNode_ and _PeerNode_ roles to push these changes out.