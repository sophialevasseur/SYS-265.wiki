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

## webmin playbook installation
 * Ansible Galaxy is similar to Docker Hub, and contains a rich set of Ansible scripts.  We are going to use a relatively simple script that installs an administration tool on Rocky server.

* Install with the following command: 
  * `ansible-galaxy install semuadmin.webmin -p roles/`

***
<img width="881" height="173" alt="image" src="https://github.com/user-attachments/assets/6e3c97fd-bb85-47ed-9921-f58928f52f4e" />

***

* Configure the inventory so that ansible2 is in the webmin group. Create a playbook called webmin.yml within the roles directory that has the displayed content. Also, YAML formatting is similar to Python regarding spaced indentation style. 

* Move to the roles directory: 
  * cd roles

* Create a file (the playbook) named webmin.yml: 
  * sudo vi webmin.yml

* Add the following lines to the playbook: 

***
<img width="549" height="338" alt="image" src="https://github.com/user-attachments/assets/f9c01b0a-d8e8-45e2-abe4-e9c026217b38" />

***

## Execute the playbook (may take a moment):

* From the Ansible directory, run the following command to execute the playbook: 
  * `ansible-playbook -i inventory.txt roles/webmin.yml`

***
<img width="913" height="577" alt="image" src="https://github.com/user-attachments/assets/2cc2b3db-db92-4e2c-95b1-08c9a59e9147" />
<img width="967" height="391" alt="image" src="https://github.com/user-attachments/assets/3394b6f8-3f45-4fc1-8763-c190a1429feb" />

***

## Login to webmin as root@ansible2

* Navigate to your mgmt01 VM and go to the following website: 
  * https://ansible02-sophia.local:10000

***
<img width="828" height="531" alt="image" src="https://github.com/user-attachments/assets/36aff33a-6c1c-4b76-9d77-e4a491b21a0e" />

***

### Deliverable 6.  Provide a screenshot that shows some aspect of Webmin's logged-in interface like the one shown below:

***
<img width="1340" height="586" alt="image" src="https://github.com/user-attachments/assets/0d50d669-53cc-40c4-bc61-1af95f9351f5" />

***

## Ansible Galaxy

* Head over to galaxy.ansible.com and spend some time looking for roles that are built for your server’s OS family.

* `cd ansible`
* `vi inventory.txt`
  * Add [git] above ansible01 as seen in the screenshot below

***
<img width="526" height="183" alt="image" src="https://github.com/user-attachments/assets/917c059b-94b9-4521-8031-8ffa7e59e430" />

***

* Install command: 
  * `ansible-galaxy role install mauromedda.ansible_role_git`

***
<img width="900" height="228" alt="image" src="https://github.com/user-attachments/assets/ffa39633-286d-46d1-b5f6-c6fc9e00a726" />

***

* Config: 

***
<img width="538" height="168" alt="image" src="https://github.com/user-attachments/assets/f520f529-3b58-4a20-8da2-b9fb241269e9" />

***

* Successful deployment (Deliverable 7): 

***
<img width="1003" height="236" alt="image" src="https://github.com/user-attachments/assets/bbf75031-b319-47ef-8ed4-d8510a3778bd" />

***

### Deliverable 8: 
* IDK, imma circle back to this one




