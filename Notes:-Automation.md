# The trouble with one-off builds
* technologies enable infrastructure as code (IaC)
> Puppet, Chef, Ansible

* Chef and Puppet are far more complex

# What is Ansible
* Developed by Red Hat, written in Python
* An open source automation engine used for configuration managemnet and application deployment
* Uses YAML for a human-readable "source of truth"

## Docker vs Ansible
* Docker: 
> Primary Goal: containerization and app isolation

> state: immutable, you destroy and replace

> Managed: via docker engine/kubernetes

> Best for: packaging and application

* Ansible
> 

* The agentless revolution
* Co



# Connecting to Targets: SSH vs WINRM
* Ansible doesn't use a proprietary protocol

# The inventory file
* the address book of your infrastructure
* lists of hostnames or IPs
* Allows grouping (Webservers or databases)
* Format: can be .ini or .yaml

# Inventory Example: 
* .ini -> 

# Modules: The units of Action
* 

# Repeatable: The golden rule
* Running the same operation multiple times results in the same outcome
* If the system is already in the "desired state", ansible does nothing
* Cyber value: ...

# Intorduction to playbooks
* The "instruction manual" for your automation
* written in yaml
* maps a group of hosts ot a series of tasks

# Variables
* Allows playbooks ...

# Roles (ansible)
* As a playbook gets larger, they become hard to manage
* Roles provide a standardized directory structure
* Promotes" DRY" (Dont repeat yourself)

# Priviledge Escalation
* How ansible gains admin rights
* ...

# Handlers: 
* Tasks that only run when notifies by another task
* Classic Use Case: Only restart the Apache service if the config actually changed

# Anatomy of a playbook via YAML
* Every playbook starts with 3 dashes (---) and defines the target hosts
* become: yes" = tels ansible to use sudo to execute commands with root privileges
* Plays: high-level goals 
* Tasks: individual steps
* use "lineinfile" module to modify system config
* this triggers a handler to restart the service, but only if the file was changed
* handlers reside at the bottom of playbook, intended at the same level as tasks
* 

---
-name: Hardening web servers
 hosts: web
 become: yes 
 
  -name: update

# Security: Ansible Vault
* in cyber contect, we never store passwords in plain text
* vault encrypts variables or entire files ...

# Verify and run the playbook
> Before executing it is best practice to check your syntax

* Check Syntax
* dry run (check mode) 
* Execute the playbook

# Error handling and debugging
* ignores errors for non-critical failures
* Fails when: for custom failure logic
* Use the debug: module to print 

# Ansible Galaxy: The "Docker Hub" for Ansible
* geerlingguy.nginx  







