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
  5. Name your OU (Organizational Unit) "**Test Ou**", then click _Ok_ 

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













