# Hosts
**Ansible Control System**: This host will deploy the script
* IP Address: 192.168.80.135/24
* OS: CentOS 8
* Users: joe, deployer

**Ansible Target System**: This host will receive and execute the script before sending the results back to the Control System
* IP Address: 192.168.80.133/24
* OS: CentOS 8
* Users: joe, deployer

# Initial Installations
## Ansible Control System

Installed epel-release: `yum install epel-release -y`

Installed Ansible: `yum install ansible -y`

## Ansible Target System
Installed Python: `yum install platform-python -y`

Installed Python SELinux library: `yum install python3-libselinux`

# Passwordless SSH Authentication
On Ansible Control System:

1. Generate a keypair: `ssh-keygen`
* Saved as audit_key2 and audit_key2.pub under the /home/deployer/.ssh directory
* Remember the password for this keypair
2. Copied the public key to the Target System: `ssh-copy-id -i /home/deployer/.ssh/audit_key2.pub deployer@192.168.80.133`
3. ssh into the target system: `ssh deployer@192.168.80.133`

Passwordless access is now granted

# Ansible Directory
On Ansible Control System:

1. Created the following inventory.txt file in the /etc/ansible directory:

![image](https://user-images.githubusercontent.com/54678845/99603989-7bb0fe00-29d2-11eb-8091-faed12d49af0.png)

2. Created the following audit.yml ansible playbook file in the /etc/ansible/roles directory:

![image](https://user-images.githubusercontent.com/54678845/99604120-cb8fc500-29d2-11eb-8d2d-e5f37293343b.png)

3. Created a new directory called "files" within the roles directory and copied the auditing script into it.

4. (from the /etc/ansible directory) Ran the ansible playbook: `sudo ansible-playbook -i inventory.txt roles/audit.yml -k`
* Entering the deployer user password is necessary right now. I will get around that in the future.

**Audit results text file will be in /etc/ansible/roles/results.**