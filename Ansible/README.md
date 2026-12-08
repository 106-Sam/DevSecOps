# Ansible

Index of Content

1. [Day 1 - Ansible Introduction](https://github.com/106-Sam/DevSecOps/tree/main/Ansible#day-1---ansible-introduction)
2. [Day 2 - ]()




## Day 1 - Ansible Introduction


Anisble is a configuration management tool, where we can configura a group of machine to change the configuration (creating or deleting a file or installing of an software). 

Other configuration management tools are Chef, Puppet, and Salt.


**Chef Information**:

![alt text](files/image.png)

The drawback of Chef:

- We need to install agent in all the servers.
- Unnecessary network choke (network gets blocked) as agent keeps connecting the chef server to check for any changes.


#### Ansible

- In ansible server, we don't need to install any agent on servers.
- Ansible gets installed in the /etc/ansible path
- All configuration file will be in `/etc/ansible/ansible.cfg` a host file and a role directory
- Host file (inventory file) it will have all machines information in the host file.
- Role is nothing but modules like in terraform.
- For installing any application we need to write Playbook{YAML files}.
- Ansible works on Push architecture.
- It uses ssh (linux) & winrm (windows) connection is establish and the playbook will be pushed to server and install it.


`uname -a` - to check the operating system name.

To establish connection from ansible to servers, we need ssh key name and private ip. So, we require passwordless or keyless authentication.


✅ Step-by-Step: Install Ansible on Ubuntu
🔹 Step 1: Update the System
`sudo apt update && sudo apt upgrade -y`

🔹 Step 2: Install Required Dependencies
`sudo apt install software-properties-common -y`

🔹 Step 3: Add the Ansible PPA
Ansible provides an official maintained PPA (for latest versions):
`sudo add-apt-repository --yes --update ppa:ansible/ansible`

🔹 Step 4: Install Ansible
`sudo apt install ansible -y`

🔹 Step 5: Verify the Installation
`ansible --version`

✅ STEP 2: Inject Public Key into EC2s
You now have 2 options:

✅ Manual Way: Use .pem to Add Ansible Master’s Public Key
Let’s assume:
You already have access to the EC2 instances using a .pem file
Your Ansible master has a public key at: ~/.ssh/id_rsa.pub

🔹 Step 1: Create Ansible Public Key Locally
On your Ansible control node (master):
`ssh-keygen -t rsa -b 4096 -C “Ansible_master”`
`cat ~/.ssh/id_rsa.pub`
`Copy the full output (starts with ssh-rsa ...)`

🔹 Step 2: SSH into Target EC2 Using Existing .pem
`chmod 400 Laptopkey02.pem`
`ssh -i mykey.pem ubuntu@<TARGET_IP>`

🔹 Step 3: Manually Add Ansible Public Key [ which we have created on Step 1]
Once inside the EC2 instance:
`mkdir -p ~/.ssh`
`echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDb..." >> ~/.ssh/authorized_keys`
`chmod 600 ~/.ssh/authorized_keys`
`chmod 700 ~/.ssh`
✅ Now your Ansible master can connect without .pem, just using:
`ssh ubuntu@<TARGET_IP>`


If Servers Already Exist
Create a bash script (inject-ansible-key.sh):
``` bash
#!/bin/bash
# inject-ansible-key.sh

ANSIBLE_PUB_KEY=$(cat ~/.ssh/id_rsa.pub)
PEM_FILE="Laptopkey02.pem"

for ip in $(cat ec2-ip-list.txt); do
  echo "Injecting key into $ip"
  ssh -o StrictHostKeyChecking=no -i $PEM_FILE ubuntu@$ip "
    mkdir -p ~/.ssh
    echo '$ANSIBLE_PUB_KEY' >> ~/.ssh/authorized_keys
    chmod 700 ~/.ssh
    chmod 600 ~/.ssh/authorized_keys
  "
Done
```
Run it:
`chmod +x inject-ansible-key.sh`
`./inject-ansible-key.sh`



#### After installing Ansible

- move to `/etc/ansible` directory
- change ownership to current/ansible user
  
  `chown -R <user>:<group> ansible/`

- open `host` file and add the private ip address of the servers (work nodes)

`ansible --list-host all` - it will list all the host written in the host(inventory) file.

- we can all the bash commands as modules.


## Day 2 -