# Virtual Machines
## Deployer
* **OS:** CentOS 8
* **IP Address:**: 192.168.80.135
### VM Settings:
![image](https://user-images.githubusercontent.com/54678845/109389369-36a63d00-78da-11eb-8e2f-a58d8f686a39.png)
## Target 1
* **OS:** Ubuntu 20.04
* **IP Address:** 192.168.80.141/24
### VM Settings:
![image](https://user-images.githubusercontent.com/54678845/109389292-fa72dc80-78d9-11eb-9a33-0a640080a686.png)
### Notes:
* Does not come with OpenSSH.
    * Install with: `sudo apt-get install openssh`
    * Activate with `sudo systemctl start sshd`
## Target 2
* **OS:** Red Hat Enterprise Linux 8.3
* **IP Address:** 192.168.80.142/24
### VM Settings:
![image](https://user-images.githubusercontent.com/54678845/109389244-c5668a00-78d9-11eb-802c-1e19fbc7e84d.png)
### Notes
* In order to install anything on a RHEL system, the user must register the system with their Redhat account: `subscription-manager register --username [username] --password [password] --auto-attach`
## Target 3
* **OS:** SUSE Linux Enterprise Server 15 SP2
* **IP Address:** 192.168.80.147/24
### VM Settings:
![image](https://user-images.githubusercontent.com/54678845/109389211-889a9300-78d9-11eb-8199-bae6b5ad884a.png)
### Notes:
* During Installation:
    * At the "Language, Keyboard and Product Selection" section, select SUSE Linux Enterprise Desktop 15 SP2
    * At the "Extension and Module Selection" section, select:
        * Basesystem Module
        * Desktop Application Module
        * Python 2 Module
        * SUSE Linux Enterprise Workstation Extension 15 SP2
    * At the "System Role" section, select GNOME Desktop (Wayland)

# Ansible configuration:
* On each target system:
    * Create user "deployer"
    * Give deployer passwordless sudo permissions: `sudo nano /etc/sudoers` and enter the following `deployer ALL=(ALL) NOPASSWD: ALL`
* Create an ssh keypair on CentOS 8: `ssh-keygen -t rsa -C "Capstone"` keep the default id_rsa file name
* Copy the public key to each of the three targets: `ssh-copy-id -i /home/deployer/.ssh.id_rsa.pub deployer@192.168.80.14[1, 2, 7]` (each address must be done in a separate command)
* Set the private key to only require a password every five minutes:
    * `eval $(ssh-agent)`
    * `ssh-add -t 300`
    * Enter the password

**From this point on, keep both the deployer passwords and the private key password as confidential as you would a root password!**

Create Ansible directory structure on the CentOS 8 VM:

![image](https://user-images.githubusercontent.com/54678845/109390771-82a8b000-78e1-11eb-9024-b3a7be9b9f16.png)

inventory.txt should reflect the following:

![image](https://user-images.githubusercontent.com/54678845/109391279-41fe6600-78e4-11eb-898e-f1f29cd3877a.png)

audit.yml should reflect the following:

![image](https://user-images.githubusercontent.com/54678845/109391312-6ce8ba00-78e4-11eb-836c-6a72bcaa00fe.png)


