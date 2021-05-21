*May 21 2021*

Community 2.10 Tagging build testing https://jenkins.openbmc.org/job/release-tag/9/ 

Status: IN PROGRESS
```
Build: https://jenkins.openbmc.org/job/release-tag/9/
BMC Driver Version: 2.10.0-rc1-dirty    
(Linux witherspoon 5.10.36-fa5949e #1 Thu May 20 16:34:31 UTC 2021 armv6l GNU/Linux)
System: Witherspoon
```

*June 9 2020*

Community 2.8 Tagging build testing report https://lists.ozlabs.org/pipermail/openbmc/2020-June/021961.html

*Nov 20 2019*
> From Kurt Taylor IRC note:

> There isn't an official yocto 2.8 (they are jumping to 3.0) and we won't release openbmc until May 2020 to line up with > the 3.1 yocto release since November was too soon after the August release. > https://github.com/openbmc/openbmc/wiki/Releases

*Note:* So we won't be releasing 2.8 bellow schedule to align with OpenBMC release.

*Nov 08 2019*
Community,

Its time for the 2.8 release of  OpenBMC test automation  which is scheduled on Dec 6th, 2019.

The testing is progressing on the latest master and we are accepting patches only to get a stable release on the following test
* Local User (Redfish / IPMI )
* LDAP
* Firmware update 
* Certificate
* Network
* BMC web GUI
* Others for back compatible

`Note:` There is no support planned for earlier versions of Python (<3.x) and Robot CLI package releases after OpenBMC test automation 2.8 release.


