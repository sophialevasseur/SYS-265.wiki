# **Configuring your FW01:**
## Snapshot
* When you open Proxmox, select fw01-sophia.levasseur
* In the sidebar, select **Snapshot** and take a fresh snap in case you need to restart

## Network Adapters
* In the same sidebar as the snapshots tab, navigate to **Hardware**, click **Add**, and select **Network Device**
> You will add two network devices, one for the LAN and the other for the WAN
* WAN --> SYS-265-01-WAN
* LAN --> SYS-265-01-LAN-sophia.levasseur

***

<img width="982" height="335" alt="image" src="https://github.com/user-attachments/assets/744e0d00-29e4-40cf-85ea-f8ea78e1dc2a" />

***

## Assign Interfaces

### Select 1 to reassign Network Interfaces and follow the following steps:
* "Should VLANS be set up now?" --- > **No**
* WAN Interface Name: **vtnet0**
* LAN Interface Name: **vtnet1**
* "Would you like to proceed?" --- > **Yes**

### Select 2 to Set WAN interface IP address
* "Enter the number of the interface you wish to configure" --- > **1** (WAN)
* "Configure IPv4 address WAN interface via DHPC?" --- > **No**
* "Enter the new WAN IPv4 address" --- > **10.0.17.110** 
* **Self Note**: Every person has an individually assigned IP address that should be linked to the top of the lab
* "Enter the new WAN IPv4 subnet bit count" --- > **24**
* "For a WAN, enter the new WAN IPv4 upstream gateway address" --- > **10.0.17.2**
* "Configure IPv6 address WAN interface via DHPC6" --- > **No**
* "Press enter for none"
* "Do you want to revert to http as the web configurator protocol?" --- > **No**
* **You should be back at the main firewall screen**

### Select 2 to set the LAN interface IP address
* "Enter the number of the interface you wish to configure" --- > **2** (LAN)
* "Enter the new LAN IPv4 address" --- > **10.0.5.2**
* "Enter the new LAN IPv4 subnet bit count" --- > **24**
* "For a LAN, enter the new WAN IPv4 upstream gateway address" --- > **None**
* "Enter the new LAN IPv6 address " --- > **No**
* "Do you want to enable the DHCP server on LAN?" --- > **No**
* "Do you want to revert to http as the web configurator protocol?" --- > **No**

## Firewall should look like this: 

***

![image](https://github.com/user-attachments/assets/474ffd06-8055-41dc-a8a8-c4999c007295)
-----

# Configuring your WKS01:
## Snapshot
* When you open Proxmox, select wks01-sophia.levasseur
* In the sidebar, select **Snapshot** and take a fresh snap in case you need to restart

## Network Adapters
* In the same sidebar as the snapshots tab, navigate to **Hardware**, click **Add**, and select **Network Device**
* LAN --> SYS-265-01-LAN-sophia.levasseur

## Computer Hostname
* Open File Explorer
* Right-click on **This PC**
* Click **Properties**
* Click on **Change Settings**
* Click **Change** next to **To rename this computer…**
* Rename: **wks01-sophia**

## Admin Privileges 
* In the Windows search type **lusrmgr.msc**
* Right-click on **Users** and select **New User**
* Username: **sophia.levasseur-loc**
* Full Name: **sophia.levasseur-loc**
* Description: **New Local Admin Acct**
* Create a password
* select **Password never expires** and then **Create**

***
<img width="795" height="809" alt="image" src="https://github.com/user-attachments/assets/46a1f53d-147d-4bc5-b6f4-99bda49d5b0d" />

***

* Add your user to the local administrator's group.
* Under Users click on the user you just added
* Enter the following information: 

***

![{3ED655F0-7F32-4A12-A4B5-528E72BA7310}](https://github.com/user-attachments/assets/1c1bb5fa-1469-450e-8be1-298abb57eb83)

***

* Click Ok and Ok 
* Logout and log back in again

***

## Network Configuration
* **Network and Sharing Center** ---> **Ethernet0** --- > **Properties** --- > Select **Internet Protocol Version (TCP/IPv4)** and click **Properties**
* Select "Use the following IP address" 
* IP Address: **10.0.5.100**
* Subnet Mask: **255.255.255.0**
* Default Gateway: **10.0.5.2**
* Select "Use the following DNS server address"
* Preferred DNS Server: **10.0.5.2**
* Click **Ok** to save work

***

## fw01 gui configuration
* On your wks open up Chrome
* Type in the IP address of your firewall --- > **10.0.5.2**
* Click **Advanced** and then **Proceed to 10.0.5.2**
* This will bring you to the pfsense website
* pfsense username: **admin**
* pfsense password: **pfsense**
* Click next until you see the following screen: 

***

![{DCBE616B-EE94-4412-8A21-9567D37847A6}](https://github.com/user-attachments/assets/0ef48a6c-cd51-4b6a-a2d7-4f3826b4f9d1)

***

* Hostname: **fw01-sophia**
* Domain: **sophia.local**
* Primary DNS Server: **8.8.8.8**
* Ensure **Override DNS** is checked
* Click **Next**
* No changes to the Time Server Information, click **Next**
* At the bottom of the Configure WAN interface page uncheck **Block private networks from entering via WAN** and click **Next**
* if LAN interface page looks like this then you are all good and click **Next **

***

![{342E9493-5C0A-49C5-AA76-BEF6112619AA}](https://github.com/user-attachments/assets/971cebec-9f82-4121-a16e-86c5570ce2a2)

***

* Set and confirm admin password then click **Next**
* Click **Reload**
* Once page is loaded click **Finish**, **Accept**, then **Close**
* To test if everything was configured correctly you should be able to open up Champlains website or Google

# Configuring your AD01:
## Snapshot
* When you open Proxmox, select wks01-sophia.levasseur
* In the sidebar, select **Snapshot** and take a fresh snap in case you need to restart

## Network Adapters
* In the same sidebar as the snapshots tab, navigate to **Hardware**, click **Add**, and select **Network Device**
* LAN --> SYS-265-01-LAN-sophia.levasseur

## Network Settings
### Choose option 8
* Change network settings accordingly:
* > IP address (static) --> 10.0.5.5
* > Subnet Mask --> 255.255.255.0
* > Default Gateway --> 10.0.5.2
* > DNS Server --> 10.0.5.2

### Choose option 2
* Change computer name to fs01-sophia

## Install Active Directory
* Choose option **15**
* Enter the following commands
> `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

***
<img width="1005" height="257" alt="image" src="https://github.com/user-attachments/assets/f0d56b0e-5843-4163-a192-d6141b1c5f33" />

***

> `Install-ADDSForest -DomainName sophia.local`

* Check to see if you are the domain admin:
> `whoami`

***
<img width="807" height="188" alt="image" src="https://github.com/user-attachments/assets/c6e33cc3-0aa8-4d9d-a739-f8bc6f1defa7" />

***

* When prompted for an admin user to verify the domain enter the following information: 

***
<img width="913" height="372" alt="image" src="https://github.com/user-attachments/assets/fad666e5-11c4-4105-a693-b7d77a28d855" />


# Configuring your MGMT01:
## Snapshot
* When you open Proxmox, select wks01-sophia.levasseur
* In the sidebar, select **Snapshot** and take a fresh snap in case you need to restart

## Network Adapters
* In the same sidebar as the snapshots tab, navigate to **Hardware**, click **Add**, and select **Network Device**
* LAN --> SYS-265-01-LAN-sophia.levasseur

## Network Configuration
* Open Command Prompt and type `sconfig`
* Same setup as ad01

### Choose option 8
* Change network settings accordingly:
* > IP address (static) --> 10.0.5.10
* > Subnet Mask --> 255.255.255.0
* > Default Gateway --> 10.0.5.2
* > DNS Server --> 10.0.5.6

### Choose option 2
* Change computer name to fs01-sophia

### Choose option 1
* Change domain to **sophia.local**
* When prompted for an admin user to verify the domain enter the following information: 

***
<img width="913" height="372" alt="image" src="https://github.com/user-attachments/assets/fad666e5-11c4-4105-a693-b7d77a28d855" />

***
* Log back in using the admin username

## Server Manager adding Features
* Open up Server Manager
* Click on Add Roles and Features
* Scroll to the features page and select the following features: 

***
<img width="415" height="433" alt="image" src="https://github.com/user-attachments/assets/f0934308-b4f9-4549-88a0-32c0c21d51a3" />

***

## Adding ad01 to mgmt01
* Click add other servers to manage
* Search ad01-sophia and double click on the name that pops up, click Ok.
* Go to All Servers, right click on ad01-sophia, and click Manage as.
* Enter admin credentials: sophia.local\administrator

***
<img width="802" height="432" alt="image" src="https://github.com/user-attachments/assets/3215b566-f9f0-4c21-b2c8-78831765ec48" />

***

## Domain Users
* Open up your **Server Manager**, click on _Tools_, and then click _Active Directory Users and Computers_
* Arrow down until you see your domain's folders, then right-click on _Users_ → _New_ → _User_

***
![image](https://github.com/user-attachments/assets/59dfa032-4988-45d4-83e8-673101da09c5)

***

* Fill out your user information as it applies to you

***
![image](https://github.com/user-attachments/assets/a8b7656c-dfff-4aa6-9609-e47bca3875c0)

***
* In your users folder you should now be able to see the user you created, right-click it then select _Add to Group..._
* In the select groups section click _Advanced_ then _Find_, from there you can scroll down and select Domain Admins
* You should see something similar to this:

***
![image](https://github.com/user-attachments/assets/1cb6fb02-dd44-4fb7-afad-4d5fb72674c0)

***
* Once you see that screen, click _OK_ 
* To add a non-priviledged account complete the same process but skip the addition to Domain Admins

## DNS
* Open up Server Manager
* Click tools and select DNS
* Right click on DNS and select add new Zone
* Search and select your ad01-sophia
* Create a Reverse Lookup Zone for the 10.0.5 network
* Create an A record and PTR record for fw01-yourname
* Manually add the PTR records for ad01 and mgmt01
* On MGMT01, logout and then re-login as your -adm@yourdomain account.

# Joining wks01 to the domain
* Go ahead and join wks01 to the domain as your Named Domain user
* Q:What needs to be changed to facilitate these changes?
> To make these changes you need to change the prefered DNS server to the IP of ad01 (10.0.5.5)

* Go to **Network and Sharing Center** ---> **Ethernet0** --- > **Properties** --- > Select **Internet Protocol Version (TCP/IPv4)** and click **Properties**
* Preferred DNS Server: **10.0.5.5**
* Click **Ok** to save work

# Terms from class that caused me some confusion

* Distributed Systems
> "Security in a distributed system poses unique challenges that need to be considered when designing and implementing systems. A compromised computer or network may not be the only location where data is at risk; other systems or segments may also become infected with malicious code"

* Segmentation of Services
> Segmentation divides a computer network into smaller parts.