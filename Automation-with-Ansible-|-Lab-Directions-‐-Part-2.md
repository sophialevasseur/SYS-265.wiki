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

* SSH Username from mgmt01-sophia: ssh sophia.levasseur-adm@sophia.local@mgmt01-sophia

***
<img width="1176" height="326" alt="image" src="https://github.com/user-attachments/assets/508c20c3-3bd6-40ab-a457-7ad8299d2376" />

***

## Adding wks01 to the inventory: 
1. In the inventory.txt file add wks01-sophia under the windows section: 

***
<img width="614" height="389" alt="image" src="https://github.com/user-attachments/assets/813fd0c6-699f-4207-ada0-84289377dcab" />

***

2. Edit the ansible config file: 
  * `vi ansible.cfg`
      * add the following lines 

***
<img width="788" height="247" alt="image" src="https://github.com/user-attachments/assets/2fa14bde-0abb-4162-948b-2f716a80e85c" />

***

### Download OpenSSH on wks01:
1. Download the latest release: https://github.com/PowerShell/Win32-OpenSSH/releases
2. Unblock-File C:\Users\sophia.levasseur-loc\Downloads\OpenSSH-Win64.zip
3. Expand-Archive C:\Users\sophia.levasseur-loc\Downloads\OpenSSH-Win64.zip "C:\Users\sophia.levasseur-loc\Downloads"
4. Copy-Item -Recurse C:\Users\sophia.levasseur-loc\Downloads\OpenSSH-Win64\ 'C:\'
5. &icacls C:\Users\sophia.levasseur-loc\Downloads\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX
6. &sc.exe config sshd start= auto
7. &sc.exe config ssh-agent start= auto
8. &sc.exe start sshd
9. &sc.exe start ssh-agent
10. On wks01 open port 22/tcp
  * `netsh advfirewall firewall add rule name="Open Port 22" dir=in action=allow protocol=TCP localport=22`
  * `netsh advfirewall firewall add rule name="Open Port 22" dir=out action=allow protocol=TCP localport=22`

***
<img width="1617" height="324" alt="image" src="https://github.com/user-attachments/assets/9a103478-5c5a-47c0-8fc6-d69c5deab6d4" />

***

11. New-ItemProperty `
  -Path "HKLM:\SOFTWARE\OpenSSH" `
  -Name DefaultShell `
  -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" `
  -PropertyType String `
  -Force

12. Restart-Service sshd

### Deliverable 11

***
<img width="1473" height="396" alt="image" src="https://github.com/user-attachments/assets/0f893a2c-a654-43cb-853e-e3a48486965a" />

***

## Software deployment using win_chocolatey

***
<img width="991" height="140" alt="image" src="https://github.com/user-attachments/assets/f7a2a7c8-698d-44a5-ae5e-d07e6de41464" />

***

* Construct a new playbook within the roles directory called windows_software.yml.  This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role.  The list of tasks below will use a module called [win_chocolatey](https://chocolatey.org/) which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.








