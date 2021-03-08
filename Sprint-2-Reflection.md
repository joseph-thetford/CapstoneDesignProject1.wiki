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