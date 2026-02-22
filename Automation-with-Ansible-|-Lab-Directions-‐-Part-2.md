# Windows Automation

## Preparing MGMT01 for Ansible

***
<img width="650" height="175" alt="image" src="https://github.com/user-attachments/assets/d2d65592-42d9-4209-9d11-b4cfa0a83254" />

***

### Make sure OpenSSH is running on mgmt01
* Go to the Windows Services application, to checkif OpenSSH SSH Server is there
* Mine was not so I had to go to Powershell and run these commands as an admin: 

  * `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
  * `Start-Service sshd`
  * `Set-Service -Name sshd -StartupType 'Automatic'`

***
<img width="727" height="239" alt="image" src="https://github.com/user-attachments/assets/6b1cd234-d305-44f1-afb6-ad3c6f8db75a" />

***
<img width="894" height="343" alt="image" src="https://github.com/user-attachments/assets/b453af4d-adb3-4788-9f86-5d925fb61a4a" />

***

## Set PowerShell to be the Default Shell for SSH

* If you get a normal command prompt when logging in over SSH, Run the following 2 commands to change the ssh shell to powershell (*Could Copy/Paste this, instead of typing)

### Troubleshoot
* The registry key we are trying to write doesn't exist on this machine
* Fix: Create the key then set the value

  * `New-Item -Path "HKLM:\SOFTWARE" -Name "OpenSSH" -Force`
  * `New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name "DefaultShell" -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`


***
<img width="896" height="188" alt="image" src="https://github.com/user-attachments/assets/13f2354d-9954-46bf-975b-ea88eefc0e70" />

***
<img width="882" height="381" alt="image" src="https://github.com/user-attachments/assets/170b10cc-f9c9-447a-9b52-fb035266dd2d" />

***
<img width="878" height="255" alt="image" src="https://github.com/user-attachments/assets/bf06d7b1-d0d3-49e4-b9e1-ad1eb779060f" />

***

* Deliverable 9: 

***
<img width="1076" height="301" alt="image" src="https://github.com/user-attachments/assets/c30f5956-7cd9-40e2-b01c-37d2901783f8" />

***

* Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group.  Also include the variables associated with that group [windows:vars].

* vi inventory.txt

***
<img width="509" height="208" alt="image" src="https://github.com/user-attachments/assets/0b0e7ef1-8489-4dcb-8972-eb212d8be70c" />

***














