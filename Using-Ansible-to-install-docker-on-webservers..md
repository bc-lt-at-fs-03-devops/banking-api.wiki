# Table of contents
[What is Ansible?](#what-is-ansible)  
[Usage in this project](#usage-in-this-project)  
[ - Ansible playbook](#ansible-playbook)  
[ - Ansible's inventory](#ansibles-inventory)  
[ - Command to Execute](#command-to-execute)  

***

# What is Ansible?
Ansible is an open-source automation tool used for configuration management, application deployment, and IT orchestration. It is designed to simplify and streamline IT processes by allowing users to automate repetitive tasks, reduce human error, and improve efficiency.


 ![Ansible](https://th.bing.com/th/id/OIP.7Xs0NDjaLKE9-p2o7aBhMwHaDd?pid=ImgDet&rs=1)  

Ansible uses a simple and intuitive markup language called YAML (Yet Another Markup Language) for defining automation workflows, playbooks, and inventory. YAML is a human-readable data serialization format that is commonly used for configuration files, data exchange, and other types of structured data.

# Usage in this project
## Install Ansible
* Linux installation:
  * Run:
     * sudo apt-add-repository ppa:ansible/ansible
     * sudo apt update
     * sudo apt install ansible


## Ansible playbook
Ansible playbooks are written in YAML and define a set of tasks to be performed on one or more remote hosts. Each task is a discrete unit of work, such as installing a package, configuring a service, or copying a file. Playbooks can be executed locally or remotely using the ansible command-line tool.

For our project, we created "_docker-install.yml_" which is a playbook that basically installs and runs docker for one or more servers.


## Ansible's inventory
The inventory file contains information about the hosts you’ll manage with Ansible.
To set up the inventory file run:
* sudo vim `/etc/ansible/hosts`

write the following code to the 2 first lines of the file:


1 - [webserver]


2-  _**IP address of the server**_ ansible_user=ubuntu


save and exit the text editor.


## Command to Execute

For this step, your Current Working Directory should be your project root and have on it your private key, so you can configure your server with this command:

* ```bash
  sudo ansible-playbook docker-install.yml --private-key _**the name of you private key.pem**_
  ```