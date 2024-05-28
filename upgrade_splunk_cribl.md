# About

PORS can be used to upgrade single splunk and cribl logstream instances or the whole infrastructure.

## splunk>

The steps are usually as follows:

1. `Upgrade/stage splunk`
1. `Download splunk`
1. paste the version (e.g. `splunk-9.2.0.1-d8ae995bf219-Linux-x86_64.tgz`)
1. after the download finished the chosen version is already staged (you can verify or change this by choosing `Stage splunk`)
1. choose the upgrade mode:
   1. `Upgrade splunk` will upgrade splunk in **parallel** on all selected systems (all can also mean just a **single** one)
   1. `Guided-Upgrade` allows to choose an order of a set of systems and runs sequentiell (i.e. one by one)

`Upgrade splunk` is useful to upgrade single instances or for those without dependencies (e.g. a bunch of single SH's etc)

`Guided-Upgrade` is useful to upgrade SH or Indexer clusters, if you have dependent systems or simply for upgrading the whole platform in one run.

### Upgrade a SH cluster

PORS uses the rolling-upgrade function within splunk to initiate the upgrade process within a SH cluster. The approach used in PORS is described [here](https://docs.splunk.com/Documentation/Splunk/9.2.1/DistSearch/SHCrollingupgrade) (note: atm PORS does not support the new [automated rolling upgrade](https://docs.splunk.com/Documentation/Splunk/9.2.1/DistSearch/AutomatedSHCrollingupgrade) available in splunk 9.1 and later).

The recommended method is to use a combination of `Guided-Upgrade` and `Upgrade splunk`:

1. `Upgrade splunk` -> select 1 SHC member
1. if all went fine: `Guided-Upgrade`* -> select all remaining SHC members (e.g. set all to `1` as `Guided-Upgrade` never runs in parallel)
1. if all went fine: `Upgrade splunk` -> select the SH Deployer
1. login on any SHC member and execute: `splunk upgrade-finalize shcluster-members`

_*PORS will abort if there an error occurs during the run._

### Upgrade an indexer cluster

PORS uses the rolling-upgrade function within splunk to initiate the upgrade process within an indexer cluster. The approach used in PORS is described [here](https://docs.splunk.com/Documentation/Splunk/9.2.1/Indexer/Searchablerollingupgrade).

The recommended method is to use a combination of `Guided-Upgrade` and `Upgrade splunk`:

1. `Upgrade splunk` -> select the manager node
1. if all went fine: `Upgrade splunk` -> select 1 peer node
1. if all went fine: `Guided-Upgrade`* -> select all remaining indexer peer nodes (e.g. set all to `1` as `Guided-Upgrade` never runs in parallel)
1. login to the manager node and execute: `splunk upgrade-finalize cluster-peers`

_*PORS will abort if there an error occurs during the run._

## cribl logstream (deprecated)

_Note: due to the integrated upgrade mechanism in newer cribl releases the following is deprecated (while it still works)._
_Just keep in mind that this functionality is marked as deprecated in PORS and will not receive further development._

The steps are usually as follows:

1. `Upgrade/stage logstream`
1. `Download logstream`
1. paste the version, beware of the format (e.g. `cribl-4.6.0-b495abf6-linux-x64` becomes `4.6.0-b495abf6`)
1. after the download finished the chosen version is already staged (you can verify or change this by choosing `Stage logstream`)
1. choose the upgrade mode:
   1. `Upgrade logstream` will upgrade logstream in **parallel** on all selected systems (all can also mean just a **single** one)
   1. `Guided-Upgrade` allows to choose an order of a set of systems and runs sequentiell (i.e. one by one)

`Upgrade logstream` is useful to upgrade single instances or for those without dependencies.

`Guided-Upgrade` is useful to upgrade if you have dependent systems or simply for upgrading the whole platform in one run.

