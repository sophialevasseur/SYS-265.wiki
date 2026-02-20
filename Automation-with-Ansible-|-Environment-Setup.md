### Starting the Environment: 
* Make sure that before you start up ansible01, ansible02, and controller, take a snapshot of them!
* **Note**: ansible01 & ansible02 are both Rocky Vms, whereas the controller01 Vm is an Ubuntu system
* Set the network device to your LAN!


***
<img width="492" height="226" alt="image" src="https://github.com/user-attachments/assets/dc57d572-9d65-4f22-a214-2326723007df" />

***

<img width="960" height="339" alt="image" src="https://github.com/user-attachments/assets/16e0197c-e4b9-46a5-99c2-b11be431e90b" />

***

# Environment Setup

## Adding Users: 
### For each of the following VMs create users matching these descriptions: 

  > Make sure that all deployer passwords are the same!
   
    * ansible01-sophia
        * Create a sudo user named ‘deployer’
    * ansible02-sophia
        * Create a sudo user named ‘deployer’
    * controller01-sophia
        * Create a named sudo user (your name), & another sudo user named ‘deployer’

### Commands for ansible01 & ansible02: 
  * Elevate to root: 
    * `sudo su`
  * Creating a user: 
    * `useradd sophia`
  * Creating a password for the user: 
    * `passwd sophia`
  * Giving the user admin privileges: 
    * `usermod -aG wheel sophia`

***

<img width="485" height="233" alt="image" src="https://github.com/user-attachments/assets/d3ce8ebc-4d4c-4d2b-b985-1fda46eaf562" />

***

### Commands for controller01-sophia
  * Adds a user named sophia
    * `sudo adduser sophia`
  * Creates a password for sophia: 
    * `sudo passwd sophia`
  * Adds sophia to the admin group
    * `sudo usermod -aG adm sophia`
  * Adds sophia to the sudo group
    * `sudo usermod -aG sudo sophia` 
  * Shows what groups you are a part of 
    * `id sophia`

***

<img width="501" height="252" alt="image" src="https://github.com/user-attachments/assets/1e204e1c-50d5-4794-b9c1-5d177709fbc1" />

***

* Notice how on the controller VM you get the error "wheel group does not exist", this is because the Ubuntu vm does not automatically install the wheel group. 
* To get around this, we can add the wheel group with the following command and then complete the usermod command

  > `sudo groupadd wheel`

  > `sudo usermod -aG wheel sophia`

***

<img width="503" height="130" alt="image" src="https://github.com/user-attachments/assets/717439a1-e231-4af9-ac46-17972b0b8f9f" />

***

## Networking: 
* We are adding three new Linux VMs today and they will need to be configured with the following IPs.
    * ansible01-sophia
        * 10.0.5.91/24
    * ansible02-sophia
        * 10.0.5.92/24
    * controller01-sophia
        * 10.0.5.90/24

### Commands & Actions for ansible01 & ansible02:
* To reach the Linux config settings use the following command: 

  > `nmtui`

1. Click _Edit a connection_, then _Edit_: 

***

<img width="390" height="395" alt="image" src="https://github.com/user-attachments/assets/fd2eb13c-e88e-4730-b9ef-b1fc886c41e7" />

***
<img width="498" height="279" alt="image" src="https://github.com/user-attachments/assets/d5c54664-c149-420c-b7cd-27c3cf814e32" />

***

2. Add the following networking information: 
 
    * Change IPv4 setting from Automatic to **Manual**
    * IPv4 address -> 10.0.5._/24
    * Gateway -> 10.0.5.2
    * DNS Servers -> 10.0.5.5
    * Search Domains -> sophia.local
    * Automatically connect -> X

  > Ansible01 Example Config: 
***
<img width="906" height="802" alt="image" src="https://github.com/user-attachments/assets/550778fa-3ccf-485a-8ecc-a124426d0cfb" />

***

3. Click _Ok_, _Back_, _Set System Hostname_

    * Hostname -> ansible01-sophia 

***
<img width="759" height="347" alt="image" src="https://github.com/user-attachments/assets/bc5bee4f-5eb4-4280-a54c-cac78562eafe" />

***

4. Click _Ok_ then _Quit_

***
<img width="407" height="410" alt="image" src="https://github.com/user-attachments/assets/3763866f-d687-4a57-b750-aabe4769fc7c" />

***

5. Restart your network: 

    * `ip addr`
        * If the new settings aren't there exit out and log back in
    * `exit`

***
<img width="1245" height="406" alt="image" src="https://github.com/user-attachments/assets/e607d3b3-068d-4e49-afd6-382fe15e53cf" />

***
<img width="670" height="159" alt="image" src="https://github.com/user-attachments/assets/e557a5dc-7662-4e9a-84c2-669ed5df4c49" />

***

6. Repeat this process on ansible02

### Commands and actions for controller01

* As mentioned previously, since controller01 is Ubuntu rather than Rocky, it does not have all of the same processes, such as _nmtui_. 

***
<img width="343" height="72" alt="image" src="https://github.com/user-attachments/assets/d66cab5a-22aa-46c6-8c00-364eea6fcb70" />

***

* With this in mind, we need to configure the network settings for an Ubuntu system.

1. Edit the networking config file: 
    * Navigate to the netplan directory
        * `cd /etc/netplan`
    * Edit the file: 
        * `sudo vi 00-installer-config.yaml`
    * Save and close the file: 
        * esc -> :wq -> enter
    * Apply the config:
        * `sudo netplan apply`
    * Check the config
        * `ip addr`
    * Check the routing table
        * `ip route show`

***
<img width="509" height="445" alt="image" src="https://github.com/user-attachments/assets/3f15c66e-5584-4e1c-a28e-a993e3155df6" />

***

### Troubleshooting: 
* If you receive the following error, your file permissions on your config are too open. Follow these troubleshooting steps to fix the error message: 

***
<img width="2205" height="337" alt="image" src="https://github.com/user-attachments/assets/59e1cc7e-0faa-4723-a9cc-4fd34e8a8520" />

***

1. Run the following steps to change the file permissions: 
    * Set the file owner and group to root: 
      * `sudo chown root:root /etc/netplan/00-installer-config.yaml`

    * Restricts file permissions to read/write for root only: 
      * `sudo chmod 600 /etc/netplan/00-installer-config.yaml`

    * Applies the network config:
      * `sudo netplan apply`

***
<img width="617" height="218" alt="image" src="https://github.com/user-attachments/assets/117ce826-5338-4941-8188-503d6d2f09d5" />

***

### Hostname Config for Ubuntu: 
1. Go to the hostname config file, and change Ubuntu to **controller01-sophia**

    * `sudo vi /etc/hostname`

***
<img width="390" height="105" alt="image" src="https://github.com/user-attachments/assets/9d8da026-90ce-4a23-b00b-8e416a895d5b" />

***

2. Repeat this same process in the hosts file: 

    * `sudo vi /etc/hosts`

***
<img width="388" height="134" alt="image" src="https://github.com/user-attachments/assets/775dd144-1123-4ad4-8167-4b6aa05aa116" />

***

3. Reboot the system

    * `sudo systemctl reboot`

***
<img width="569" height="156" alt="image" src="https://github.com/user-attachments/assets/8eaf0969-f3ab-4d55-8577-f70c56538466" />

***

## Disable Root login on controller01

1. Navigate to the config file: 

  * sudo vi /etc/ssh/sshd_config

2. Find PermitRootLogin, change the yes to **no**, and remove the #

***
<img width="329" height="172" alt="image" src="https://github.com/user-attachments/assets/9def3857-e3c9-474e-bb7e-57c5becbd411" />

***

3. Save, reset, then start the service: 

  * `service ssh restart` 
  * `service ssh start`

***
<img width="867" height="525" alt="image" src="https://github.com/user-attachments/assets/b51de092-3aa2-45a5-8241-f4483d0705e6" />

***

# Adding ansible01, ansible02, and controller01 to the DNS

1. On mgmt01 navigate to Server Manager

2. Navigate to _Tools_, then _DNS_

***
<img width="608" height="505" alt="image" src="https://github.com/user-attachments/assets/02c5840c-a189-4d6b-97e6-a24c3d894d15" />

***

3. Create a forward & reverse lookup zone: 

  * Select **New Host (A or AAAA)**
  * Format your New Host file similar to the example below 
  * The selected box should automatically create a reverse lookup zone but check to make sure its there!

***
<img width="772" height="505" alt="image" src="https://github.com/user-attachments/assets/cae3e1c4-a61a-4b2d-9a71-32763cfb570e" />

***
<img width="528" height="549" alt="image" src="https://github.com/user-attachments/assets/8ffc5e46-21b8-4a02-beda-d24bfaf4a2e0" />

***
<img width="367" height="131" alt="image" src="https://github.com/user-attachments/assets/6f90399b-b72f-42e4-8e77-a6f86192e20c" />

***
<img width="511" height="214" alt="image" src="https://github.com/user-attachments/assets/d38ce394-e643-4b77-a2d2-ee1bc04534f8" />

# Adding controller01 to the realm

1. Install realmd 
    * `sudo apt-get install realmd`

2. Locate the sophia.local realm
    * `realm discover sophia.local`

***
<img width="515" height="401" alt="image" src="https://github.com/user-attachments/assets/fb475c14-7e2a-4764-ad7d-683eb496eac2" />

***

3. Download the necessary tools to join: 
    * `sudo apt-get update`
    * `sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit`
    * `sudo realm join sophia.local`

***
<img width="386" height="81" alt="image" src="https://github.com/user-attachments/assets/af6c6b7f-3c2d-4761-b069-83902e133f1d" />

***

### Continue to Part 2 to follow the next steps of the lab!