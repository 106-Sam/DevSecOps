# Ansible

Index of Content

1. [Day 1 - Ansible Introduction](https://github.com/106-Sam/DevSecOps/tree/main/Ansible#day-1---ansible-introduction)
2. [Day 2 - AD-HOC Commands](https://github.com/106-Sam/DevSecOps/tree/main/Ansible#day-2---ad-hoc-commands)
3. [Day 3 - Ansible Playbook](https://github.com/106-Sam/DevSecOps/tree/main/Ansible#day-3---ansible-playbok)
4. [Day 4 - Ansible Roles](https://github.com/106-Sam/DevSecOps/tree/main/Ansible#day-4---ansible-roles)


## Ansible Cheatsheet

#### Basic commands

- To list out all the host irrespective of the groups.

`ansible --list-hosts all`

- To list out hosts of particiular inventory group.

`ansible --list-hosts <groupName>`

- To run the ansible playbook yaml file.
  `ansible-playbook <playbook.yamlfile>`

- To pass seperate inventory file.
  `ansible-playbook -i <inventory.ini_file> <playbook.ymlfile>`

- To know the setup module (ad-hoc) prints gathered facts
  `anisble-playbook -m setup <groupName>`

- To list all the tasks and their tags

`ansible-playbook <yamlfile.yml> --list-tasks`

- To execute the specified tags

  `ansible-playbook <yamlfile.yml> --tags "<tag1name>,.....<tagNname>"`

- To skip the specified tags and run other tags
  
  `ansible-playbook <yamlfile.yml> --skip-tags "<tag1name>,.....<tagNname>"`

- To initiate ansible role directory
  
  `ansible-galaxy init <roleName>`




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


#### Best way to create passwordless authentication

`ssh-keygen -t rsa/ed25519 -f ~/.ssh/ansible_key -C "ansible"` - it creates ssh keys .pub mean public key other one is private key.

- If using jumpserver copy the private key to Bastion server.

  `scp -i <.pemfile> <sourcePATH> <user>@<bastionIP>:<destinationPath>`

  example: `scp -i Kali.pem ~/.ssh/ansible_keys <user>@<bastionIP>:~/.ssh/id_rsa`

  or 

  `ssh-add <.pemfile>`
  `scp <sourcePATH> <user>@<bastionIP>:<destinationPATH>`

- Give permission (optional only if it shows errors)

  `ssh <user>@<bastionIP> "chmod 600 ~/.ssh/id_rsa`

- Now copy public keys to to private servers

  `eval "$(ssh-agent -s)"`

  `ssh-add <.pemfile>` - if already added/used no need

  `ssh-copy-id -i <Public_key.pub> -o ProxyJump=<user>@<bastionIP> <user>@<privateSERVER>` - this -o flag for only if using Jumpserver.

  `ssh-copy-id -i ~/.ssh/ansible_key.pub -o ProxyJump=ec2-user@bastionIP ubuntu@privateServerIP`

  
  or (use it if not using jumpserver)

  `ssh-copy-id -i ~/.ssh/ansible_key.pub ubuntu@privateIP`

  - To connect via Jumpserver & normal way
  
    `ssh -i kali.pub -J <user>@<bastionIP> <user>@<privateIP>` - If using JUMPserver

    or 

    `ssh - <user>@1<privateIP>` - If not using it.


## Day 2 - AD-HOC Commands

- Install Ansible and change the folders ownership to the user.
- setup ssh passwordless authentication. 

`ssh-keygen`

`ssh-copy-id <user>@<ansibleworknodeip>`

- We can write the inventory file in the Host file and also seperate. 

filename: /etc/anisble/hosts
``` ansible
[groupName]
<ipaddress of workernode>
```
`ansible --list-hosts all`

- we call linux commands as modules or collection.

- AD-HOC commands are used to execute commands immediately without the need of writing the YAML files and etc.

Officical Doc commands - [link](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/index.html#plugins-in-ansible-builtin)

- It uses python interpreter to execute the commands.

- To execute the linux command in a specific group. (command module)

`ansible -m command -a "ls" ng1` 

- For copy module (source path & destination is required as per the official builitin ansible commands)

`ansible ng1 -m copy -a "src=/etc/ansible/hosts dest=~/hosts"`

- File module (https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/file_module.html#ansible-collections-ansible-builtin-file-module) Dest path required

`ansible ng1 -m file -a "dest=~/newfile mode=777 owner=ansible group=ansible state=directory"`

as `state=directory` means creating a directory in the destination path.

- to delete the directory `state=absent` 

`ansible ng1 -m file -a "dest=~/newfile state=absent"`

![alt text](files/image1.png)

If there is servers in the different VPC we need to establish a transit gateway and VPC Peering.

- To execute the shell command we use SHELL MODULES 

`ansible ng1 -m shell -a 'df -h' --become`

`df -h` - is used to see the disk free space 

--become is for sudo (root privilege)

- To use apt manager we use [APT MODULE](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/apt_module.html)

`ansible ng1 -m apt -a 'name=nginx state=latest' --become` 

latest means installing
absent means uninstalling

`ansible ng1 -m apt -a 'name=nginx state=absent purge=yes' --become`

absent means uninstalling

- To start and stop the services

`ansible ng1 -m service -a 'name=nginx state=started enabled=yes' --become`

`ansible ng1 -m service -a 'name=nginx state=stopped' --become`

#### Playbook syntax

filename: pb1.yaml
``` yaml
---
- name: print message 
  host: ng1
  task:
    - name: Update apt package cache
      debug: 
        msg: "Hello task1 executed!!!!"

```

`ansible-playbook pb1.yaml`

```yaml 
---
- name: FOLDER Creation
  hosts: ng1
  task: 
    - name: create a directory named 'NewDir'
        file: path=~/NewDir state=directory
  
```

`ansible-playbook pb2.yaml`


## Day 3 - Ansible Playbook

#### Copy content to a file

filename: pb3.yaml
```yaml
---
- hosts:ng1 
  task:
    - name: Copy content to file
      copy: content="Hello World \n" dest=/home/azadmin/test1.txt
```

- If we want to pass seperate `inventory` file for the host we can use `inventory.ini`

filename: inventory.ini

```text
[ng1]
172.16.0.5
```

`ansible-playbook -i inventory.ini pb3.yml`

#### Copy file from one place to another

```yaml
---
- hosts: ng1
  become: true
  tasks:
    - name: Copy file to destination path
      copy: 
        src=/etc/ansible/hosts 
        dest=~/host
```

`ansible-playbook -i inventory.ini pb4.yml`

#### Multile Modules (get url, command, file)

```yaml
- hosts: ng1 
  become: true
  gather_facts: no
  tasks: 
    - name: Download Tomcat
      get_url: url=https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.61/bin/apache-tomcat-10.1.61-deployer.tar.gz dest=/home/ubuntu

    - name: Extract the downloaded tomcat file
      command: tar -xvf apache-tomcat-10.1.61-deployer.tar.gz

    - name: Move the Tomcat directory to a smaller one
      command: mv apache-tomcat-10.1.61-deployer tomcat

    - name: Change ownership and group of the Tomcat directory
      file: path=~/tomcat owner=ubuntu group=ubuntu mode=755 state=directory recurse=yes

```

`ansible-playbook -i inventory.ini pb5.yml`


#### Variable Configuration

filename: pb6.yml
```yml
---
- hosts: ng1
  vars: 
    greeting: Hello World!

  tasks:
    - name: greeting with variable example
      debug:
        msg: "{{ greeting }}"

```

`ansible-playbook -i inventory.ini pb6.yml`


```yml
- name: demo on play level variables
  hosts: localhost    # we use 'localhost' to run something on the ansible server not the nodes
  connection: local   #it will not ask for username and password
  vars:
    COURSE: Ansible
    TRAINER: "Krishna Reddy"
    DURATION: "150HRS"
  tasks:
    - debug: 
        msg: "Hi, I am learning {{ COURSE }}, Trainer is {{ TRAINER }}, Duration is {{ DURATION }}"
```

- We need to use connection as a local as it has to use worker nodes ansible server if not it will not execute as it uses internal ansible server. Though it uses SSH 

```yml
- name: demo on play level variables
  hosts: sg1 
  connection: local   #it will not ask for username and password
  vars:
    COURSE: Ansible
    TRAINER: "Krishna Reddy"
    DURATION: "150HRS"
  tasks:
    - debug: 
        msg: "Hi, I am learning {{ COURSE }}, Trainer is {{ TRAINER }}, Duration is {{ DURATION }}"
```

#### Seperate Course.yml file for Variables

filename: course.yml
```yml

COURSE: "Ansible"
TRAINER: "Krishna Reddy"
DURATION: "150 HRS"
```

- now create original yaml and call this variable file into this yaml

filename: pb8.yaml
```yml

- name: demo on vars file
  host: ng1
  vars_file: 
    - course.yml
  tasks: 
    - name: print variable information
      debug:
        msg: "Hi, I am learning {{ COURSE }}, Trainer is {{ TRAINER }}, Duration is {{ DURATION }}"
```

`ansible-playbook -i inventory.ini pb8.yaml`

#### variable prompts

```yml
- name: demo on prompt
  hosts: ng1
  vars_prompt:
    - name: username
      prompt: "Please enter username"
      private: false

    - name: password
      prompt: "Please enter password"
      private: true

  tasks: 
    - name: print information
      debug: 
        msg: "Username: {{ username }}, password: {{ password }}"

```

#### Ansible Variable List Example

```yml
- host: ng1
  vars:
    continents:
      - Africa
      - Asia
      - South America
      - North America
      - Europe

  tasks:

    - name: Ansible Variabe List Example
        debug: 
          msg: "{{ continents [1] }}"
```

Additionally, you can have a list or an array of variables as shown: To list all the items on the list, use the with items modules. This will loop through all the values in the array.

#### with_items

```yml 
- host: ng1 
  vars:
    continents: [Africa, Asia, South America, North America, Europe]

  tasks: 
    - name: Ansible List with_items Example
      debug: 
        msg: "{{ items }}"
      with_items: 
        - {{ continents }}
```

```yml 
- host: ng1
  tasks: 
    - name: Ansible create multiple files example
      file:  
        path: "{{item}}"
        state: touch 
        mode: 0775
      with_items: 
        - sami.log
        - softw.txt
        - config.ini
```

```yml 
- host: ng1
  tasks: 
    - name: multiple file with key value location, mode
      file: 
        path: "{{item.location}}"
        state: touch
        mode: "{{item.mode}}"
      with_items: 
        - { location: 'filex.txt', mode: '566' }
        - { location: 'filey.txt', mode='666' }

```

```yml
- host: ng1
  vars: 
    - sw: [tree, git, maven]

  tasks: 
    - name: ansible list loop
      apt: 
        name: "{{ item }}"
        state: present
      with_items:
        - "{{ sw }}"

```

```yml
- host: ng1
  tasks:
    - name: creating multiple directories
      file: 
        path={{item}} state=directory
      with_items: 
        - /home/ubuntu/sam1
        - /home/ubuntu/sam2
        - /home/ubuntu/sm3

```


```yml
- host: ng1
  vars: 
    Tree: 
      k1: 'v1'
      k2: 'v2'
      k3: 'v3'

  tasks: 
    - name: Ansible with key value pari list 
      debug: 
        msg: "{{ Tree.k1 }}"

```

#### print gathered facts and setup modules

`ansible -m setup ng1`

```yml

- name: print gathered facts
  host: ng1
  
  tasks: 
    - name: print gathered facts
      debug: 
        msg: "{{ ansible_facts }}"

    - name: 
      debug: 
        msg: "{{ ansible_os_family }}"
```

#### Install package as per the OS Family

```yml

- host: ng1
  tasks: 
    - name: java install redhat
      yum: 
        name: java-1.8.0-openjdk
        state: present
      become: yes
      when: ansible_os_family == "RedHat"

    - name: java install debian
      apt:
        name: openjdk-8-jdk
        state: present
      become: yes
      when: ansible_os_family == "Debian"

```

## Day 4 - Ansible Roles

#### Ansible Tags & Execution

```yml
- host: ng1
  become: yes
  tasks: 
    - name: task1 
      debug: 
        msg: "task1 is executed"
      tags: tag1

    - name: task2
      debug: 
        msg: "task2 is executed"
      tags: tag2

    - name: task3
      debug: 
        msg: "task3 is executed"
      tags: tag3
    
    - name: task4
      debug: 
        msg: "task4 is executed"
      tags: tag4
```

- to list out the tasks and tags

  `ansible-playbook pb1.yml --list-tasks`

- to execute the specified tags

  `ansible-playbook pb1.yml --tags "tag2, tag4"`

- to skip the specified tags and run other tags
  
  `ansible-playbook pb1.yml --skip-tags "tag3"`

```yml

- host: ng1 
  become: yes
  taskS: 
    - name: installing tree tool
      apt: 
        name: tree
      tags: install
    
    - name: uninstalling tree tool
      apt: 
        name: tree
      tags: uninstall

```

`ansible-playbook pb.yml --tags "install"`
`ansible-playbook pb.yml --tags "uninstall"`


#### Handler

- HANDLER is kind of notification ==> it will only call when it do some changes on remote env

```yml 
- host: ng1
  gather_facts: no
  tasks: 
    - name: task1
      debug: 
        msg: " Task1 is executed"
      notify: hdl1

  handlers:
    - name: hdl1
      debug: 
        msg: " hdl1 is called !!"
      become: yes       
```

```yml 
- host: ng1 
  gather_facts: no
  tasks: 
    - name: Create Directory
      file: path=~/temp113 state=directory mode=775 owner=sam group=sam
      notify: hdl1
  
  handlers:
    - name: hdl1
      debug: 
        msg: "Created a directory on NG1"
      become: yes
```
These handler gets trigger only when the there some work done. (if it is changed only then it gets notified.)



#### Shell & Register Modules

Shell module, I have list and store the output by using register module and I can use it wherever it required.

```yml
- host: ng1
  tasks: 
    - name: pwd of the directory
      shell: ls
      register: ls out
    
    - name: print output
    ` debug: 
        msg: "{{ ls out }}"

```


#### ROLES (include_tasks)

- Roles are similar to the Terraform Modules
- We will write a play book with the host and then call the nginx or other role. 
- And when we execute the anisble playbook the nginx role will be installed in the particular host.


`ansible-galaxy init nginxrole`

![alt text](files/image2.png)

 file: /etc/ansible/nginxrole/tasks/install.yaml
```yaml

- name: installing nginx server
  apt: 
    name: nginx
    state: present  # absent here to uninstall
```

- we need to include the `install.yml` file in the `main.yml`. So it can run or we can write the installation script in the `main.yml` itself.

file: /etc/ansible/nginxrole/tasks/main.yml

```yml

- include_tasks: install.yml

```

file: /etc/ansible/site.yaml
```yml
- host: ng1
  become: yes
  roles:
    - nginxrole 
```

`ansible-playbook site.yaml`


file: /etc/ansible/nginxrole/tasks/config.yml
```yml
- name: create the webpage index.html
  copy: src=index.html dest=/var/www/html/index.html
```

- edit the `main.yml` file again to add the `config.yml`
file: /etc/ansible/nginxrole/tasks/main.yml

```yml

- include_tasks: install.yml
- include_tasks: config.yml

```
file: /etc/ansible/index.html
```html
<h1>Ansible node is working</h1>
```
 
`ansible-playbook site.yaml`


- we can serve the website

Here, we have created ansible roles manually but in the real time we get it from a website which is like a registry for ansible roles and we can download it from there.

https://galaxy.ansible.com/ui/collections/ 

but generally in companies we only write it and use ansible roles.