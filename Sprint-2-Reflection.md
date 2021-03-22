# Week 6
## [Script Ubuntu 20.04 CIS Benchmark Sections 1 and 2](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/23)
I had some issues with my host computer that required reinstalling Windows. I had to reinstall VMWare and make modifications to the VMs to make them usable again. After this, the SSH keypair that I had set up in the previous sprint was not working. I will have to figure that out but I focused on the scripting.

I managed to script the first two sections of the CIS benchmark for Ubuntu 20.04 as they appear in the document with some changes where I saw immediate issues. However, I was not able to check all of them to make sure that the commands are always giving outputs that, when valid, are consistent with those found in the document. This will require additional grep and awk subcommands. Further work is also needed on the following checks:
* 1.1.19-21: Requires new function
* 1.4.2: Remediation formatting
* 1.5.1: Remediation formatting
* 1.6.4: Remediation formatting
* 1.10: Requires additional script argument and if/then handling
* 2.2.1.1-4: will require additional script arguments and if/then handling

Next Week I will try to get the next two sections (three and four) of the benchmark scripted and go back to fix the mentioned issues. If the work continues to get backed up, I may have to rethink my project plans and potentially drop an OS (likely SUSE) in favor of a sprint dedicated to cleaning up the scripts and preparing a working demo.
# Week 7
## [Script Ubuntu 20.04 CIS Benchmark Sections 1 and 2](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/24)
I was able to script the majority of the checks in Sections two and three of the benchmark but there were a good number that I was not able to. I will have to come back to them. Some of them may not even be able to be scripted. Further work is needed on the following checks:
* 3.1.2 Needs external script
* 3.3.1.5-8 needs IPv6 checks
* 3.3.2.3.2 & 3.3.4.2 need valid output argument $2
* 3.3.2.5-8 need IPv6 checks
* 3.3.3.3.3.2 & 3.3.3.4.2 create check call with valid output argument $2
* 3.3.4.3.2 & 3.3.4.4.2 create check call with valid output argument $2
* 3.3.5.2.2 create check call with valid output argument $2
* 3.3.6.2.2 create check call with valid output argument $2
* 3.3.7.3.2 & 3.3.7.4.2 create check call with valid output argument $2
* 3.3.8.2.2
* 3.3.9.3.2, 3.3.9.4.2
* 3.5.2 requires a new script
* 3.5.2.3 Need proper output
* 3.5.2.3.2 Need IPv6
* 3.5.2.10
* 3.5.3.1.1 Find way to parse output
* 4.1.3-16 Find a way to parse outputs
* 4.2.1.6 Find a way to parse outputs
* 4.3. Manual check of files required

I did not have time to go back to fix the issues from last week. It's looking likely that I will drop SUSE 15 support and use the last sprint to fix my scripts. Next week I will script the rest of the Ubuntu 20.04 benchmark sections (five and six).

# Week 8
## [Script Ubuntu 20.04 CIS Benchmark Sections 5 and 6](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/25)
I was able to complete sections 5 and 6 of the benchmark with relatively few commands that I will need to come back to later for revision:
* 5.2.17 Needs new function
* 5.4.4 Needs new function
* 5.4.5 Needs new function
* 5.6 requires better parsing
* 6.1.1 large process. I may need to omit this from the script.
* 6.1.10-14 Partition searching

I have decided to drop SUSE 15 for a sprint dedicated to coming back to these checks, cleaning up the format, and adding argument functionality for options such as system type (Sever/Workstation 1 and 2), IPv6, and firewall software. Next week I will start the RHEL 8 script.