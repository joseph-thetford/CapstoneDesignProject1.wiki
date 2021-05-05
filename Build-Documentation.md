# Virtual Machines
## Deployer
* **OS:** CentOS 8
* **IP Address:**: 192.168.45.128
### VM Settings:
![image](https://user-images.githubusercontent.com/54678845/109389369-36a63d00-78da-11eb-8e2f-a58d8f686a39.png)

## Target 1
* **OS:** Ubuntu 20.04
* **IP Address:** 192.168.45.131/24
### VM Settings:
![image](https://user-images.githubusercontent.com/54678845/109389292-fa72dc80-78d9-11eb-9a33-0a640080a686.png)
### Notes:
* Does not come with OpenSSH.
    * Install with: `sudo apt-get install openssh`
    * Activate with `sudo systemctl start sshd`

## Target 2
* **OS:** Red Hat Enterprise Linux 8.3
* **IP Address:** 192.168.45.142/24
### VM Settings:
![image](https://user-images.githubusercontent.com/54678845/109389244-c5668a00-78d9-11eb-802c-1e19fbc7e84d.png)
### Notes
* In order to install anything on a RHEL system, the user must register the system with their Redhat account: `subscription-manager register --username [username] --password [password] --auto-attach`

# Ansible configuration:
* Install Ansible on the Ansible server
* On each target system:
    * Create user "deployer"
    * Give deployer passwordless sudo permissions: `sudo nano /etc/sudoers` and enter the following `deployer ALL=(ALL) NOPASSWD: ALL`
* Create an ssh keypair on CentOS 8: `ssh-keygen -t rsa -C "Capstone"` keep the default id_rsa file name
* Copy the public key to each of the three targets: `ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@192.168.80.[host]` (each address must be done in a separate command)
* Set the private key to only require a password every five minutes:
    * `eval $(ssh-agent)`
    * `ssh-add -t 300`
    * Enter the password

**From this point on, keep both the deployer passwords and the private key password as confidential as you would a root password!**

Create Ansible directory structure on the CentOS 8 VM:

![image](https://user-images.githubusercontent.com/54678845/117174983-53f4fd00-ad9c-11eb-88b8-bf0574acb16a.png)

There should be subdirectories under /etc/ansible/roles/results/ for each Ansible group (operating system). Each of these should hold subdirectories for each system that is a member of the Ansible group.

inventory.txt should reflect the following:

![image](https://user-images.githubusercontent.com/54678845/117174568-d9c47880-ad9b-11eb-8804-1bcca4abf092.png)

Additional Inventory Options
* Clone the target VMs for multiple hosts in each host group. Enter the hosts in the inventory file
* Set up a DNS server so that hostnames can be entered in the directory

audit.yml in the /etc/ansible/roles directory should reflect the following:

![image](https://user-images.githubusercontent.com/54678845/117173947-425f2580-ad9b-11eb-8511-876565ba6091.png)

The scripted audit files are held in the /etc/ansible/roles/files/ directory.

Because Ansible seems to have an issue transitioning from the Ubuntu play to the Redhat play, we need to create a simple bash script (mine is called "runPlay.bash") in the /etc/ansible/ directory that reflects the following:

![image](https://user-images.githubusercontent.com/54678845/117174454-b994b980-ad9b-11eb-959c-38206feba866.png)

This will run the Ansible plays separately so that they do not interfere with each other.

Now we can execute runPlay.bash to run the Ansible plays: `bash runPlay.bash`

Result files will be stored in their respective OS/system directories found under /etc/ansible/roles/results.