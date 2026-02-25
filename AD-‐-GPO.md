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

## Deleting your Test OU
* If you unchecked the earlier box from deletion protection, you can skip this section and right-click to delete it. 

1. First, we need to remove the protection from the OU. To do this, navigate to the **View** tab, then select _Advanced Features_

***
<img width="485" height="303" alt="image" src="https://github.com/user-attachments/assets/aec2c482-27d1-48a0-826e-e40e316cf803" />

***

2. This will add a few extra tabs in the Test OU Properties (close tab and refresh page if you don't get them immediately). Click on the **Object** tab and unselect the _Protect object from accidental deletion_ box. Click **Apply**, then **Ok** to affirm.

***
<img width="429" height="493" alt="image" src="https://github.com/user-attachments/assets/5fcd2ac0-b096-436f-8534-74c5c1f9d48d" />

***

3. Right-click on your OU and select **Delete** then click **Yes**. 

***
<img width="437" height="188" alt="image" src="https://github.com/user-attachments/assets/75d9d80e-67a0-426e-99da-1e0b614bdfd8" />

***

* Your Test OU should be gone now!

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
  * `Move-ADobject 'CN=sophia.levasseur-adm,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'`
  * `Move-ADobject 'CN=wks01-sophia,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'`
  * `Remove-ADOrganizationalUnit -Identity "OU=OU_name,DC=domain,DC=domain(local)" -Recursive -Confirm:$false`












# Resources: 
  1. How to delete a protected OU in Active Directory
      * https://stackoverflow.com/questions/16481110/deleting-ous-in-active-directory-users-and-computers





