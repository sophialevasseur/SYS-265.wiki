# Set up Web01
## Set up Network Config: 
* type the command `nmtui` to pull up the network settings

* IP Address:
> 10.0.5.200
* Subnet Mask: 
> /24
* Gateway: 
> 10.0.5.2
* DNS Server:
> 10.0.5.5

* Once you have set up your config it should look like this:

***

<img width="855" height="693" alt="image" src="https://github.com/user-attachments/assets/9d71fd1a-5c26-471e-b3b5-904084bc5454" />

***

* Set your hostname before you exit out of nmtui

***

<img width="677" height="304" alt="image" src="https://github.com/user-attachments/assets/133ac008-c7d8-40ac-92ed-d303bad38e6d" />

***

## Create a new user and add to the root group
* Adding a user
> `useradd sophia`
* Giving the new user a password
> `passwd sophia`
* Adding the new user to the privileged user group
> `usermod -aG wheel sophia`

### Make sure that your network connectivity is working smoothly: 
* Ping Google
> ping 8.8.8.8
* Ping your gateway
> ping 10.0.5.2

***

<img width="767" height="518" alt="image" src="https://github.com/user-attachments/assets/25da4a5a-45ce-447b-b0fd-4c381dfd6a43" />

***

# Configure fw01's SNMP Service
* Open your wks01 and navigate to pfSense:
> Google search your firewall's IP: **http://10.0.5.2**

***

<img width="526" height="152" alt="image" src="https://github.com/user-attachments/assets/068ea1a9-3874-46fc-a41b-1bfa56e1502d" />

***

* In the drop-down bar, select Services -> SNMP
* Enter the following information: 

***

<img width="748" height="719" alt="image" src="https://github.com/user-attachments/assets/217a9e88-e81c-4c2c-964e-3901d3942aca" />

***

<img width="668" height="724" alt="image" src="https://github.com/user-attachments/assets/b458d82c-ee84-4470-8f7c-ee6c62d6ff5b" />

***

* Click Save, then restart SNMP services by going to the top of the SNMP page and clicking the red restart button

***

<img width="136" height="51" alt="image" src="https://github.com/user-attachments/assets/043166b0-6bd9-4848-8260-7f6467d32ff1" />

***

# Configure nmon01: 
## Set up Network Config: 
* type the command `nmtui` to pull up the network settings

* IP Address:
> 10.0.5.11
* Subnet Mask: 
> /24
* Gateway: 
> 10.0.5.2
* DNS Server:
> 10.0.5.5

* Set your hostname before you exit out of nmtui

## Create a new user and add to the root group
* Adding a user
> `useradd sophia`
* Giving the new user a password
> `passwd sophia`
* Adding the new user to the privileged user group
> `usermod -aG wheel sophia`

## Add both web01-sophia and nmon-sophia to the PTR records: 
* Open mgmt01-sophia VM, go to Server Manager, then open the Tools panel and navigate to DNS
* Make sure that you add the Forward and reverse lookup zones under the ad01 server rather than the mgmt01 server

## SSH from mgmt01 to nmon01
* In the mgmt01 server, open either PowerShell or CMD and ssh to nmon01

> `ssh sophia@nmon01-sophia`

# Install and Test SNMP Client on nmon01
* sudo yum install net-snmp-utils
* sudo dnf install bind-utils

## Deliverable 1: 
> `nslookup 10.0.5.2`
> `snmpwalk -Os -c SYS265 -v2c fw01-sophia system`

***

<img width="443" height="204" alt="image" src="https://github.com/user-attachments/assets/dfaea012-2fba-4ab7-b9ca-cbbe30c7affb" />

***

# Install SNMPD (a SNMP Server) on web01
* Run the following command: 
> `sudo yum install net-snmp-utils net-snmp`

* Make a backup copy of /etc/snmp/snmpd.conf and create a new/blank version: 
> `cp snmpd.conf snmpd2.conf`

***

<img width="754" height="167" alt="image" src="https://github.com/user-attachments/assets/85814c61-3332-4cd0-aea2-533bcd515cb4" />

***

* to remove file contents
> `sudo rm snmpd.conf`


***

<img width="589" height="243" alt="image" src="https://github.com/user-attachments/assets/44d60ae5-674f-473a-bed5-82a4c235908e" />

***

> `sudo systemctl enable snmp`

> `sudo systemctl start snmp`

> `sudo systemctl status snmpd`

> `sudo systemctl list-unit-files | grep snmp`


## Reload your firewall and add ports 161/162

***

<img width="978" height="225" alt="image" src="https://github.com/user-attachments/assets/6e149ea9-d655-456b-9dd3-1ac1f65d4d55" />

***

* Make sure your server is listening on the right ports (mine was not oops)
> sudo ss -tulnp | grep snnmpd

## On your nmon01 run the following commands for the deliverable 
> `nslookup 10.0.5.200`

> `snmpwalk -Os -c SYS265 -v2c web01-sophia system`

***

<img width="894" height="573" alt="image" src="https://github.com/user-attachments/assets/26a3fe6f-fbbe-4639-8e82-0ea60d8363e2" />

***

## Install SNMP Service on AD01
* Go to server manager on mgmt01 and click All Servers
* Right-click your AD01 and select Add roles and Features
* Skip to features and select SNMP Service then install

***

<img width="748" height="544" alt="image" src="https://github.com/user-attachments/assets/a3b7a695-e90d-4939-96bb-874931d0f69a" />

***

* Follow those same steps on the mgmt server but instead click Remote Server Administration tools and select SNMP tools.

***

<img width="734" height="523" alt="image" src="https://github.com/user-attachments/assets/7824b789-3511-4ab7-9043-28f9411336d9" />

***

## Enable Remote Management on AD01
* First we need to change the firewall permissions. Open PowerShell and run the following 2 commands: 
> `Enter-PSSession -ComputerName ad01-sophia -Credential sophia\administrator`

> `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`

***

<img width="1207" height="275" alt="image" src="https://github.com/user-attachments/assets/87d0c365-57d4-488a-913a-37b4ccaccb63" />

***

* Now in Server Manager, go to all servers, right-click on ad01, and select Computer Management. If you successfully did the last two PowerShell commands right that should be successful

# SNMP Service Security Properties on AD01
* Click Service and Applications -> Services -> Scroll to and select SNMP Service
* In the security tab add SYS265 to the community and add nmon01-sophia to the list of hosts
* Click apply then ok

***

<img width="394" height="454" alt="image" src="https://github.com/user-attachments/assets/75a8abf2-0d87-4a54-a657-2c3a995cacce" />

***

* Click the restart service button 

***

<img width="249" height="80" alt="image" src="https://github.com/user-attachments/assets/d652a869-12ed-4843-9883-ca49f3cfdb48" />

***

* You should see the following result on nmon01

***

<img width="311" height="71" alt="image" src="https://github.com/user-attachments/assets/5a73ab7e-db1d-4c57-965a-2e8dfac3a737" />

***

## tcpdump

* Install tcpdump on your web01 (if yum doesn't work, try dnf)
> `sudo yum install tcpdump`

* Run the following command: 
> `sudo tcpdump -i ens18 port 161 -c 10`

* While this is running, go to your nmon01 and type the following command: 
> snmpwalk -Os -c SYS265 -v2c web01-sophia system

* You should see this output on your WEB01:
***

<img width="566" height="153" alt="image" src="https://github.com/user-attachments/assets/3b647731-1293-47f9-b9f1-8e00b7fd5d57" />

***







