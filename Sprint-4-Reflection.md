# Week 13
This week was dedicated to tweaking the Ubuntu script
* Ran the script and read over the output file looking for "Not in Compliance" checks that had multiple lines of output for the given check's command.
* I repeated the process, this time comparing any "Not in compliance" results with their counterpart in the CIS documentation to see if the correct output was somewhere in the value output by the script.

Ultimately, I was unable to attain functionality on the following commands:
* 1.3.2
* 1.10
* 5.2.17
* 5.6.2
* 6.1.1
* 6.1.10-14

I also added the functionality to run with a system profile setting (level 1 or 2 workstation or server) based on command line tags. This alters which checks are executed.
# Week 14
This week was dedicated to tweaking the RHEL script. The process was similar to that of the Ubuntu script.
Ultimately, I was unable to attain functionality on the following commands:
* 1.1.7
* 1.2.1
* 1.3.2
* 1.3.3
* 1.4.2
* 1.6.1.4
* 1.8.1.1
* 1.8.1.2
* 1.8.1.3

I was able to add the profile functionality from the Ubuntu script to the RHEL script.
# Week 15
This week was dedicated to reconfiguring the environment, testing the scripts over Ansible, and putting together the final presentation. In the end, the reconfiguration of the environment only required the creation of a new SSH keypair for the Ansible transactions. When testing the scripts over Ansible, there was an issue where Ansible would hang on the network after transitioning from the Ubuntu tasks to the RHEL tasks. I was unable to resolve the issue within Ansible. I ended up writing a simple Bash script to run each set of tasks on two different Ansible plays. Preparing the presentation was straightforward but did take a lot of time and re-reading of the CIS documentation.

