# Environment: 
  * Controller – Ubuntu (Ansible)
  * AD01 – Windows Server Core (AD + DNS)
  * MGMT01 – Windows Server GUI
  * WKS01 – Windows 11
  * Ansible01 – Rocky Linux
  * Ansible02 – Rocky Linux

# Prompt: 
  * You are in a cybersecurity college course, and you want to create your own labs for self-learning and practice.

Your environment consists of a Windows Server 2022 Core DC with AD DS and DNS named "AD01", member Windows Server 2022 GUI used to manage services named "MGMT01", member Windows 11 client named "WKS01", a stand alone Ubuntu  server with Ansible installed named "Controller", and two stand alone Rocky OS  servers in the Rocky ansible_os_family named "Ansible01" and "Ansible02" (both containing no services). You created an inventory file to be used with Ansible containing accurate hostnames and tags [windows] over Windows hosts and [rocky] for Rocky hosts. The only DNS Server contains 2 zones (a forward and reverse lookups) with the hosts' A and PTR records present. The network interfaces are correctly configured, would prefer to avoid iptables, avoid both BitLocker and installing massive updates due to bandwidth and time. Syntax might contains logical blocks, conditionals, debug, and error handling in playbooks, as needed. Using ansible-playbook with --check to test changes before applying is a preferred. 

Your objective is to create unique learning exercises. Specifically, please create 5 Ansible groupings (named "Group 01", etc) containing every commented syntax, logical steps with good summarizes. Each Group will contain random elements including: 

* 2 elements related to System Administration involving each server.

* 2 elements related to System Hardening involving each server.

* 3 elements in a AD DS GPO hardening user and computer settings for each Windows Domain joined host, without using Group Policy Management Console.

Finally, you are about to start Spring Break this weekend, and while you do want to learn and explore, you also want to avoid excessively challenging exercises for any one group. 

If you understand this, then provide a uniquely funny cat joke at the very beginning. Also at the beginning, you pause to ask for either an entire yml file or separate yml files, and wait until for a response. At the end of each group, you pause and display a two second countdown, then continue to the next group.

# 1. Five Generated Groups (35 total elements)

## Group 01 - System Administration

  1. Ensure htop is installed on Ansible01 and Ansible02
   
  2. Create a local support user named springadmin on Rocky servers

_System Hardening_

  3. Disable root SSH login on Rocky servers
  
  4. Ensure password authentication in SSH is disabled on Rocky servers
    

_AD DS GPO Hardening_ 

  5. Disable Control Panel on domain joined Windows hosts
  
  6. Disable Command Prompt on domain joined Windows hosts
  
  7. Hide the Network page in Settings on domain joined Windows hosts

## Group 02 - System Administration
  1. Ensure vim is installed on Rocky servers
  2. Create a folder C:\ITTools on MGMT01 and WKS01

_System Hardening_

  3. Ensure SSH service is enabled and running on Rocky servers

  4. Remove the telnet package from Rocky servers if present

_AD DS GPO Hardening_

  5. Disable Registry Editor on domain joined Windows hosts

  6. Prevent access to Task Manager on domain joined Windows hosts

  7. Disable access to removable storage on domain joined Windows hosts

## Group 03 - System Administration
  1. Create a folder `/opt/ansible_lab` on Rocky servers
  2. Create a text banner file `/etc/motd` on Rocky servers

_System Hardening_

  3. Ensure firewalld is installed on Rocky servers
  4. Ensure SELinux is enforcing on Rocky servers

_AD DS GPO Hardening_

  5. Disable Microsoft consumer experiences on Windows hosts
  
  6. Prevent changing desktop background on Windows hosts

  7. Disable the Settings app on Windows hosts

## Group 04 - System Administration
  1. Install `tree` on Rocky servers
  2. Create a log folder `C:\AuditLogs` on **MGMT01** and **WKS01**

_System Hardening_

  3. Ensure `chronyd` is enabled and running on Rocky servers

  4. Set account lockout threshold locally on Windows hosts using security policy tooling

_AD DS GPO Hardening_

  5. Disable Run menu from Start Menu on Windows hosts

  6. Disable access to Control Panel and PC settings on Windows hosts

  7. Hide the specified drives in File Explorer on Windows hosts

## Group 05 - System Administration
  1. Install `git` on Rocky servers

  2. Create a file `C:\ITTools\readme.txt` on **MGMT01** and **WKS01**

_System Hardening_

  3. Ensure unused package `ftp` is absent on Rocky servers

  4. Set a legal notice banner for Rocky login

_AD DS GPO Hardening_

  5. Disable Windows Store on Windows hosts

  6. Prevent users from changing proxy settings on Windows hosts

  7. Disable access to the command prompt and batch files on Windows hosts

# 6 Elements: 
1. System Administration

  * Element 1: Ensure htop is installed on Rocky servers

    * `sudo dnf install epel-release -y`

    * `sudo dnf install htop -y`

***
<img width="1036" height="523" alt="image" src="https://github.com/user-attachments/assets/fa9746dd-1f43-4a08-9e2c-8d6f6aa005a8" />

***

  * Element 2: Create local support user springadmin on Rocky servers
    
    * `sudo useradd -m springadmin`

    * `id springadmin`

***
<img width="410" height="60" alt="image" src="https://github.com/user-attachments/assets/b94c3306-a39a-457a-ac1a-301dbb1dc074" />

***

2. System Hardening

  * Element 3: Disable root SSH login on Rocky servers

    * `sudo nano /etc/ssh/sshd_config`

    * `sudo systemctl restart sshd`

***
<img width="141" height="74" alt="image" src="https://github.com/user-attachments/assets/1b14318a-9bb0-4461-bd78-961f5ef92838" />

***

  * Element 4: Remove telnet package from Rocky servers if present

    * `sudo dnf remove telnet -y`

3. AD DS GPO Hardening

  * Element 5: Disable Control Panel on MGMT01 and WKS01

    * In PowerShell cmd run: 

      * `reg add "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" /v NoControlPanel /t REG_DWORD /d 1 /f`

    * Verify with the following command that it worked: 

      * `reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" /v NoControlPanel`

***
<img width="673" height="95" alt="image" src="https://github.com/user-attachments/assets/60d9691f-96b3-42fb-bfd4-33d7d858b9ab" />

***

  * Element 6: Disable Command Prompt on MGMT01 and WKS01

    * In PowerShell cmd run: 

      * `reg add "HKLM\Software\Policies\Microsoft\Windows\System" /v DisableCMD /t REG_DWORD /d 1 /f`

    * Verify with the following command that it worked: 

      * `reg query "HKLM\Software\Policies\Microsoft\Windows\System" /v DisableCMD`

***
<img width="662" height="139" alt="image" src="https://github.com/user-attachments/assets/f5be6ef7-9f74-48b7-8606-da8b4cdf5f1d" />

***


* Why choose these elements? 
  * They do not require GPMC
  * They are easy to automate with Ansible
  * They are easy to verify with either command output or registry screenshots
  * They avoid giant updates, BitLocker, and messy firewall work

# Playbook: 


* Insert a link and screenshot of your playbook*******************************************************










