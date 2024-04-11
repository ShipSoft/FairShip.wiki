# FAQ

## Which operating systems are supported?

* Linux
  * Current OS of lxplus and HTCondor (RHEL9 at the time of writing)
  * Current Ubuntu LTS on a best effort basis
  * Whatever distribution @olantwin is using
* Other distributions or OS's might be supported if there is enough interest. 

# Common issues

## Interference due to the LHCb environment being loaded

`lbenv` is known to break the current SHiP software stack. Please [configure `lbenv` to not load automatically](https://lhcb-core-doc.web.cern.ch/LHCbEnvironment.html#user-configuration-of-group-login), in order to avoid this issue. With correct configuration, LHCb and SHiP software can happily coexist within the same computing account.
