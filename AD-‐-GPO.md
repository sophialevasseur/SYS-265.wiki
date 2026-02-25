# AD Group Policy & SW Deployment

## Objectives: 
* Setup GPO
* Deploy Application 

# Prepare an OU, user & workstation: 
* Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), let’s set the AD stage to deploy a software package. Via AD Users & Computers, create a “Test OU”.

  1. Open Server Manager 
  2. Navigate to Tools 
  3. Select Active Directory Users and Computers
  4. Right-click on _sophia.local_, select _New_, then choose _Organizational Unit_
  5. Name your OU (Organizational Unit) "**Test Ou**", uncheck _Protect unit from accidental deletion_, then click _Ok_ 

***
<img width="457" height="392" alt="image" src="https://github.com/user-attachments/assets/48cccba0-c825-4ad7-8fe7-4beaa458c558" />

***

* Under the sophia.local domain, you should now be able to see your new organizational unit!


***
<img width="322" height="308" alt="image" src="https://github.com/user-attachments/assets/acaec629-d081-4490-a3ee-daff261d1e9f" />

***

* For some fun … use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.

***
<img width="643" height="54" alt="image" src="https://github.com/user-attachments/assets/511ed873-5e75-4f54-8fd5-af20d9d0ec60" />

***

## Fixing Test OU accidental deletion permissions: 
* If you unchecked the earlier box for deletion protection, you can skip this section. 

1. First, we need to remove the protection from the OU. To do this, navigate to the **View** tab, then select _Advanced Features_

***
<img width="485" height="303" alt="image" src="https://github.com/user-attachments/assets/aec2c482-27d1-48a0-826e-e40e316cf803" />

***

2. This will add a few extra tabs in the Test OU Properties (close tab and refresh page if you don't get them immediately). Click on the **Object** tab and unselect the _Protect object from accidental deletion_ box. Click **Apply**, then **Ok** to affirm.

***
<img width="429" height="493" alt="image" src="https://github.com/user-attachments/assets/5fcd2ac0-b096-436f-8534-74c5c1f9d48d" />

***

* Your Test OU should be set to delete via PowerShell commands!

# Creating an OU via PowerShell on AD01: 
* To use PowerShell using ad01, navigate to All Servers on _Server Manager_, right-click **ad01**, select _Windows Powershell_.

***
<img width="840" height="369" alt="image" src="https://github.com/user-attachments/assets/bbe4341d-c70a-4021-bf82-deddd28e1ea8" />

***
<img width="577" height="156" alt="image" src="https://github.com/user-attachments/assets/4007b2ca-9010-4323-b12b-70b9eac93876" />

***

## Deliverable 1.  Screenshot showing only your Powershell commands & output on AD01 via MGMT01:
  1. Creating another OU called Software Deploy under your domain.local 
  2. Moving WKS01 and your regular named account into it, and then
  3. Deleting the Test OU 
  4. Extra Cyber Karma if you successfully craft this within an optional .ps1 script.

* Commands to create another OU, move wks01/ our named acc to it, then delete the Test OU (I deleted mine manually but will add the script for how to do it: 

  * `New-ADOrganizationalUnit -Name 'Software Deploy' -ProtectedFromAccidentalDeletion $FALSE`
  * `Move-ADobject 'CN=sophia levasseur,CN=Users,DC=sophia,DC=local' -TargetPath 'OU=Software Deploy,DC=sophia,DC=local'`
  * `Move-ADobject 'CN=wks01-sophia,CN=Computers,DC=sophia,DC=local' -TargetPath 'OU=Software Deploy,DC=sophia,DC=local'`
  * `Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=sophia,DC=local" -Recursive -Confirm:$false`


***
<img width="1333" height="182" alt="image" src="https://github.com/user-attachments/assets/97819c3e-88ca-4af6-936b-a0e21806b6ed" />

***

* After deliverable 1, the ad users and computers environment should have a new OU named software deploy with wks01 and your admin user in it: 

***
<img width="692" height="328" alt="image" src="https://github.com/user-attachments/assets/c7fdc6e3-adda-4be5-966c-3c3b569b46e4" />

***

# Deploying Software via GPO
1. One popular GPO feature is deploying software across an AD domain. On MGMT01, download the current Putty x64-bit Windows Installer Package.

***
<img width="654" height="533" alt="image" src="https://github.com/user-attachments/assets/e660ead0-6ea2-43e5-85d9-369cb07f1e42" />

***

2. Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.
  * First we need to fix the permissions on mgmt01. Go to _Server Manager_, navigate to _All Servers_, right-click on **mgmt01**, then select _Add Roles and Features_. This will open the _Add Roles and Features Wizard_. 

***
<img width="407" height="252" alt="image" src="https://github.com/user-attachments/assets/2910f8b0-1482-4324-9790-eafa504cfedc" />

***

3. Scroll to the _Server Roles_ page and select the following roles before finishing the installation: 
  * This installation allows us to use mgmt01 as a share location 


***
<img width="590" height="519" alt="image" src="https://github.com/user-attachments/assets/e9dbbc6f-800b-44d7-a5d9-1635eee89dc5" />

***

4. Go to _Server Manager_ -> _File and Storage Services_ -> _Shares_ -> right click to make a _New Share_. This will show the _New Share Wizard_. 

***
<img width="702" height="385" alt="image" src="https://github.com/user-attachments/assets/5d8e8b50-35a2-482e-b881-d0ced8e355b4" />

***

5. In the New Share Wizard, select _SMB Share - Quick_. Ensure your mgmt01 server is selected. Make the share name **Software**. Click through then Create the new share!

***
<img width="457" height="273" alt="image" src="https://github.com/user-attachments/assets/cfc1145b-67c2-44a4-9a6d-35b4ba8bc84e" />

***
<img width="464" height="200" alt="image" src="https://github.com/user-attachments/assets/b97c16af-308f-40b7-b93c-b09b5d5dbaf2" />

***
<img width="545" height="366" alt="image" src="https://github.com/user-attachments/assets/2d206ec4-9d7d-4fe3-b66b-4882fb660868" />

***
<img width="515" height="145" alt="image" src="https://github.com/user-attachments/assets/024312ed-c9ac-4f70-b994-bedc0565262b" />

***

6. Adding the putty file to the new share: 
  1. Copy the putty.msi file
  2. In _Server Manager_, navigate to the newly created _Software_ share, right-click and select **Open Share**.
  3. Paste putty into the share

***
<img width="421" height="201" alt="image" src="https://github.com/user-attachments/assets/f9e2bff5-7e5f-40d9-b9c2-e567eb28f28b" />

***

## Deliverable 2.  
* Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it:

***
<img width="688" height="447" alt="image" src="https://github.com/user-attachments/assets/6ad2a08c-8500-427f-a536-7a5026c434eb" />

***

### SUPER easy troubleshoot: 
* Once I got to the Network Folder on wks I got the following error that file share was turned off on workstation. To fix this I just clicked _Click to Change..._, then selected _Turn on network discovery and file sharing_.

***
<img width="809" height="287" alt="image" src="https://github.com/user-attachments/assets/31790682-1fd8-42f0-a174-f182ee58f64d" />

***

# Navigating GPOs
* Via Group Policy Management feature on MGMT (You may need to install this), create a new GPO named ‘Deploy SW’ within the Software Deploy OU.

## Installing Group Policy Management
  1. Navigate to Server Manager -> Add Roles and Features 
    * Server Selection
      * Select mgmt01
    * Features
      * Group Policy Management
  2. Install

***
<img width="560" height="285" alt="image" src="https://github.com/user-attachments/assets/3365120a-aee7-4083-995b-c54c59acf2c6" />

***

## Creating a GPO
  1. Navigate to _Server Manager_ -> _Tools_ -> _Group Policy Management_. Once in GPO follow the path _Group Policy Management_ -> _Forest: sophia.local_ -> _Domains_ -> _sophia.local_ -> right-click _Software Deploy_ and select _Create a GPO in this domain, and Link it here..._.

***
<img width="560" height="318" alt="image" src="https://github.com/user-attachments/assets/f9cfa887-5c12-4f99-8631-a84717bf9120" />

***

  2. Name the new GPO **Deploy SW** and click _Ok_.

***
<img width="526" height="192" alt="image" src="https://github.com/user-attachments/assets/02df6b2e-834c-4e44-bff0-74e692b6c30d" />

***

  3. Editing the GPO: 
  * Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.
    * Right-click **Deploy SW** and select _edit_
    * Follow the path of _Deploy SW_ -> _Computer Config_ -> _Policies_ -> _Software Settings_ -> right click _Software installation_ -> _New_ -> _Package_ -> Navigate to your putty file via the share folder -> select the putty.msi file and click _Ok_.

***
<img width="870" height="577" alt="image" src="https://github.com/user-attachments/assets/a8a6a40d-f7fa-47e8-b50b-745097c833c9" />

***
  
    * Bypass the warning and stick with the pre-selected option on Deploy Software before clicking _Ok_.

***
<img width="412" height="284" alt="image" src="https://github.com/user-attachments/assets/c6c46052-f33e-460d-92b2-e3c2401a9dd6" />

***
<img width="668" height="203" alt="image" src="https://github.com/user-attachments/assets/9c5f52a3-ec18-4e2a-833e-df8b4871dc99" />

***

4. With the new GPO setting, run “gpupdate /force” on WKS01, and then allow the restart when prompted. As always, read the message MS provides to understand why.
  * On wks01 navigate to CMD and run the command `gpupdate /force`

***
<img width="1335" height="449" alt="image" src="https://github.com/user-attachments/assets/cc27a397-a081-4b81-87c3-b7e630644afc" />

***

5. Log on WKS01 under your regular named account, and voila ... your new GPO installed Putty.

***
<img width="561" height="573" alt="image" src="https://github.com/user-attachments/assets/43f0bb6b-e881-46a7-9efb-2c44c789b13e" />

***

### Deliverable 3:  
* One screenshot of Event Viewer using the GUI displaying the only single System information event log from the source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.

***
<img width="884" height="285" alt="image" src="https://github.com/user-attachments/assets/9881d745-12f2-484a-bc2d-f34f254d97e6" />

***

* One screenshot of Powershell displaying the only single System information event log from source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01. 

* Run the below command to see confirm on PowerShell what we saw on Event Viewer:
        * `Get-EventLog -LogName System -InstanceID 301`

***
<img width="1155" height="229" alt="image" src="https://github.com/user-attachments/assets/5363f471-6787-4ff6-b25f-b1bd0b04bc90" />

***


# Resources: 
  1. How to delete a protected OU in Active Directory
      * https://stackoverflow.com/questions/16481110/deleting-ous-in-active-directory-users-and-computers
