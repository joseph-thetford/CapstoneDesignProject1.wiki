# Design Project 2 Progress Log
The successful completion of this project will result in the ability to automatically administer the auditing script remotely and return the results to the initiating system.
## Week 1 (10/25-11/1)
### Review and Research Ansible (In progress)

[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/6)

Ansible is my deployment software of choice, since I have used it in my previous classes. That said, it's been a while since I've used it and my usage of it in class was very basic. To make up for that, I have to review my usage of Ansible in class and research new usage of the software, specifically having to do with deploying scripts and sending documents back to the deploying system. This will likely stay in progress alongside Configuring for Remote Auditing.

### Create a Deployer VM (DONE)

[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/8)

I created an Ubuntu 18 VM as a system for Ansible deployment.

### Configure the Virtual Hosts for Remote Auditing (In progress)

[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/10)

Completed:
* I created sudo users named "deployer" on both systems
* I created an "Ansible" directory with a "roles" subdirectory on the Ubuntu  system
* I configured an ssh key pairing for the Ubuntu 18 and CentOS 8 deployer users
* I created an inventory.txt file within the "Ansible" Directory containing the CentOS 8 IP address

Still to do:
* Establish successful Ansible connection
* Create a .yml file to execute a bash script and return a document.

### Objectives Not Started Yet
**Modify the Audit Script to Create a File from its Resulting Output:** [Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/9)

**Expand the Auditing Script:** [Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/11)

## Week 2 (11/1-11/8)
### Configure the Virtual Hosts for Remote Auditing (IN PROGRESS)
On the CentOS 8 system, I created a new file called Capstone in the /etc/sudoers.d/ directory, when I should have created it in the /etc/sudoers directory. Saving this rendered me unable to use sudo commands. I did not realize this at first and continued to try to run an ansible command from the Ubuntu system. I wasted a lot of time trying to troubleshoot the issue from the Ubuntu machine.

Thanks to the help of my faculty advisor Devin Paden, I was able to enter single user mode on the CentOS 8 machine and delete the file causing issues. However, I was still having issues with passwordless ssh access from the Ubuntu machine to the CentOS machine. This is a non-negotiable necessity to this project. After a couple hours of trying to troubleshoot this issue I decided to create another fresh CentOS 8 to act as the ansible controller for the other CentOS 8 machine. Configuring the new machine to act as an ansible controller did not take long.

Still to do:
* Create a .yml file to execute a bash script and return a document.

### Modify the Audit Script to Create a File from its Resulting Output (DONE)
I decided to simply set the output to a file in the ansible shell command.

### Objectives not Started Yet
**Expand the Auditing Script**

## Week 3 (11/8-11/15)

### Configure the Virtual Hosts for Remote Auditing (DONE)

I created the .yml file for the remote audit. This file does the following:
* Copies the script from the controller host to the home directory of the deployer user on the target host.
* Executes the script on the target host, sending the resulting output to a text file in the same directory.
* Copies the new text file of the results back to the controller host under the /etc/ansible/roles/results/ directory.
* Deletes the script and text file from the target host.

[audit.yml]()

[[Ansible Environment Build Documentation]]