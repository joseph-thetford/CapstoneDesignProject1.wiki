# Week 2
## A change in direction
After much consideration, I decided to rescope my project. I will now be creating more auditing scripts for more Operating Systems. I don't think that writing a script for a Microsoft system is feasible. There are over 1000 checks for a single OS that use a UI Path, a technology that I'm not familiar with. I will stick to Unix-based OS's for this project. I have selected two more for the coming sprints: Mac OS Catalina and Ubuntu Linux 20.04. Along with CentOS 8, I think these will diversify my selection of Unix-based operating systems enough that hopefully there won't be too much overlap in security check commands. Mac OS Catalina may be tricky to figure out without an apple computer but I will see what I can come up with through research.

## Firewalls
I also want to find a good Firewall OS or other network device that I can write a script for. Devin suggested VyOS and I think that'd be a great idea but I've been having trouble finding a good benchmark/STIG for it. CIS has benchmarks for Cisco, Palo Alto, Check Point, and Juniper devices.

## The Coming Week
Next week I will begin setting up the OS's that I have selected on VMWare and continue searching for a good network device.

# Week 3
## Mac OS Trouble
(https://github.com/joseph-thetford/CapstoneDesignProject1/issues/15 / https://github.com/joseph-thetford/CapstoneDesignProject1/issues/14)

I'm having trouble with getting a working Mac OS VM. Additionally, I found that Apple would not approve of a MacOS Virtual Machine on my system. I have two alternative routes I can take from this development.

### Route 1: AWS
I can try to figure out how I can work with MacOS over Amazon Web Services. I would have to figure out A. What that would cost, and B. How I would integrate that infrastructure into the current scope of the project involving VMs on my local system?

* A: The charge for a MacOS VM on AWS is $1.083 per hour ($25.99 per day). With my given AWS educate credit, I would be able to afford 92 hours of uptime. I would only need to have the system up for its initial configuration and when testing the script.

### Route 2: Change to FreeBSD or Open BSD
Integrating the FreeBSD or OpenBSD OS would be a much more simple process and would be a fairly close relative of MacOS. However, finding an up-to-date security benchmark for either of these OS's may be a challenge. The most recent benchmark for FreeBSD from CIS was from 2003.

## Install Ubuntu 20.04 and configure for Ansible
(https://github.com/joseph-thetford/CapstoneDesignProject1/issues/13)

I created an Ubuntu 20.04 VM and configured the VM as an Ansible node.

# Week 4
## Research and Select OS's to Create Scripts For 
(https://github.com/joseph-thetford/CapstoneDesignProject1/issues/15)

I decided to change my operating systems for the project to these three:
* Ubuntu Linux 20.04
* Red Hat Enterprise Linux 8.3
* SUSE Linux 15 SP2

These three distributions are solid representations of their respective branches of the Linux family tree. There may be time for more OS's, but these three will give me a starting point for writing the scripts.

## Install RHEL 8.3 and configure for Ansible
(https://github.com/joseph-thetford/CapstoneDesignProject1/issues/16)

I had to register the OS with a Redhat account. Otherwise, installation and configuration were straightforward.

## Install SUSE Linux 15 SP2 and Configure for Ansible
(https://github.com/joseph-thetford/CapstoneDesignProject1/issues/14)

I had to specify the services and role that I wanted to install in the machine. Misconfigured on the first attempt. Other than that, installation and configuration went smoothly.

## Next week

Next week I will focus on documentation for the setup, creating the demo of the ready systems, and reconstructing my implementation landing page and Kanban board for the rest of the sprints.

# Week 5 (End of Sprint)
## Cleaning up
I organized my Implementation [wiki landing page](https://github.com/joseph-thetford/CapstoneDesignProject1/wiki/Implementation-Project) and [project board](https://github.com/joseph-thetford/CapstoneDesignProject1/projects/4) for the remainder of the sprints in the project. I prepared my sprint 1 [demonstration](https://drive.google.com/file/d/1xOamBvadY8J8tdcyWK6M2mbHzEtAl-nb/view?usp=sharing) and [build documentation](https://github.com/joseph-thetford/CapstoneDesignProject1/wiki/Sprint-1-Build-Documentation).

## Next Week/Sprint
I'm going to start on the Ubuntu 20.04 script. My goal is to complete the first two sections of the CIS benchmark document next week.