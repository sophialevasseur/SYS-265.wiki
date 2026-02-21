### Note: Follow the Automation with Ansible | Environment Setup to prep your vm for the lab!

# Installing Ansible
1. On controller01-sophia install ansible with the folowing command: 
    * `sudo apt install ansible sshpass python3-paramiko` 

2. Check the version of ansible with the command below (Deliverable 3) 
    * `ansible --version`

***
<img width="660" height="147" alt="image" src="https://github.com/user-attachments/assets/ff6193ed-b223-4b8e-b161-80f6893b9dca" />

***

3. Create the directory and file /etc/sudoers.d/sys265 on all Linux systems (ansible01/02 & controller01)

    * sudo vi /etc/sudoers.d/sys265

        > Add the following lines to the file:

        > Allows the deployer user to elevate without having to use credentials which is necessary for ansible deployments
***
<img width="679" height="202" alt="image" src="https://github.com/user-attachments/assets/2e3a4769-fe81-4145-b962-afbce13fbd48" />

***

4. As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.

        > Make sure that you are using your deployer acc and not your name acc!!
        > All on controller01

    * Generate the key:
        * `ssh-keygen`
    * Copy key to ansible01/02:
        * `ssh-copy-id -i ~/.ssh/id_ed25519 sophia@ansible01-sophia`
    * Start the agent:
        * `eval $(ssh-agent)`
    * Increase the time needed before requiring credentials (This sets it to 4 hours in between)
        * `ssh-add -t 14400`

***
<img width="1017" height="231" alt="image" src="https://github.com/user-attachments/assets/68d7b5c2-7f26-49fc-8cfb-e1b7f026c964" />

***

5. Demonstrating passwordless login (Deliverable 4)

***
<img width="494" height="262" alt="image" src="https://github.com/user-attachments/assets/03d827dd-5b01-4e47-8edd-e3872e7a73a4" />

***

# First Run

* Setup the following directory hierarchy and inventory file on controller-yourname.  The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS.  Run the ansible ping module.  

## Commands to run on controller01:

  * Creates an Ansible directory with a nested roles folder:
    * `mkdir -p ansible/roles`
  * Moves into the Ansible working directory:
    * `cd ansible/`
  * Adds the host ansible01-sophia to the Ansible inventory file: 
    * `echo ansible01-sophia >> inventory.txt`
  * Adds the host ansible02-sophia to the Ansible inventory file: 
    * `echo ansible02-sophia >> inventory.txt`
  * Displays the contents of the inventory file to verify hosts:
    * `cat inventory.txt`
  * Tests SSH connectivity to all listed hosts using Ansible’s ping module:
    * `ansible all -m ping -i inventory.txt`

***
<img width="1039" height="463" alt="image" src="https://github.com/user-attachments/assets/c60b1f0e-bb15-4a9b-821e-8a01cd6014c7" />

***

### Deliverable 5.  Provide a screenshot of one of your executed commands (not id)

  * `ansible all -a hostname -i inventory.txt`

***
<img width="697" height="136" alt="image" src="https://github.com/user-attachments/assets/b9cef8a4-9867-457a-89f1-ef0b51f302dc" />

***

* Update your inventory to categorize your ansible2 host by type. Then test ping against just the hosts under the [webmin] tag.

    * Move to the Ansible directory:
        * cd ~/ansible
    * Edit the inventory.txt file to add webmin below ansible 01:
        * sudo vi inventory.txt

***
<img width="323" height="185" alt="image" src="https://github.com/user-attachments/assets/f0c3ed3a-be5e-4a75-ad71-a03ba17d9fd1" />

***

* `ansible webmin -m ping -i inventory.txt`

***
<img width="712" height="260" alt="image" src="https://github.com/user-attachments/assets/30fd1cda-c265-46f2-a642-38e2d0085d74" />

***








