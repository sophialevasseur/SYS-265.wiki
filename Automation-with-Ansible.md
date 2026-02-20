### Starting the Environment: 
* Make sure that before you start up ansible01, ansible02, and controller, take a snapshot of them!
* **Note**: ansible01 & ansible02 are both Rocky Vms, whereas the controller01 Vm is an Ubuntu system

***
<img width="492" height="226" alt="image" src="https://github.com/user-attachments/assets/dc57d572-9d65-4f22-a214-2326723007df" />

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

### Commands: 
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

<img width="501" height="252" alt="image" src="https://github.com/user-attachments/assets/1e204e1c-50d5-4794-b9c1-5d177709fbc1" />

***

* Notice how on the controller VM you get the error "wheel group does not exist", this is because the Ubuntu vm does not automatically install the wheel group. 
* To get around this, we can add the wheel group with the following command and then complete the usermod command

  > `sudo groupadd wheel`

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

2. 




