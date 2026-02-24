### Notes from Ansible Lab: 
* Ports: 
    * ICMP -> Has no port
    * TCP -> Port 445

* Management (mgmt) CAN ping Controller, whereas Controller CANNOT ping mgmt

* OS -> 64 Bit

# GPO: Putting the Uber in Admin Powers: 
* Group POlicy Objectives -> (GPOs)
* Tons of policy settings affecting User and Computer Objects within Active Directory (AD)
  * Computer policies (Read from book to prompt):
    * specific system behavior, app settings, security settings, startup/shutdown scripts independent of any account accross a system. 
  * User Policies (Read after logon): 
    * Specifies system behavior, app settings, security settings, login/logoff, scripts related to specific successful logged-in account.
* Active directory -> your realm of authority, you create manage, fix

# GPS: Setting take Precedence:
* Within AD, Group Policies are ****inherited**** and ****cumulative****
* Local GPOs are applied first, and then: 
  * Site (physical network topology, i.e. Joyce <=> Lakeside <=> Foster)
    * Domain (administrative domain, i.e. cyber.local)
      * Organization Unit (OU) (admin hierarchy, i.e. SYS-265)
        * Sub-OU (more admin hierarchy, i.e. Section_05)

***
<img width="585" height="507" alt="image" src="https://github.com/user-attachments/assets/119d5994-9890-4a42-b09a-71ee892eac0c" />

***

* Sites train your network topology on how to work
* Doman is a default policy

# Example AD Structure: 
  * There are ****9 GPOs**** in this example (Every color represents a different policy)

***
**Insert picture from slides**

***

* You can c

# Group Policy Management: 
* Create, configure, and Link GPOs with ADs hierarchical structure

* **2 default GPO**s in every AD: 1) Domain, and 2) Domain Controllers (Servers w/ AD installed) 

***
Insert Images from slides

***












