# Set up Web01
## Set up Network Config: 
* type the command `nmtui` to pull up the network settings

* IP Address:
> 10.0.5.200
* Subnet Mask: 
> /24
* Gateway: 
> 10.0.5.2
* DNS Server:
> 10.0.5.5

* Once you have set up your config it should look like this:

***

<img width="855" height="693" alt="image" src="https://github.com/user-attachments/assets/9d71fd1a-5c26-471e-b3b5-904084bc5454" />

***

* Set your hostname before you exit out of nmtui

***

<img width="677" height="304" alt="image" src="https://github.com/user-attachments/assets/133ac008-c7d8-40ac-92ed-d303bad38e6d" />

***

## Create a new user and add to the root group
* Adding a user
> `useradd sophia`
* Giving the new user a password
> `passwd sophia`
* Adding the new user to the privileged user group
> `usermod -aG wheel sophia`

### Make sure that your network connectivity is working smoothly: 
* Ping Google
> ping 8.8.8.8
* Ping your gateway
> ping 10.0.5.2

***

<img width="767" height="518" alt="image" src="https://github.com/user-attachments/assets/25da4a5a-45ce-447b-b0fd-4c381dfd6a43" />

***

# Configure fw01's SNMP Service
* Open your wks01 and navigate to pfSense:
> Google search your firewall's IP: **http://10.0.5.2**

***

<img width="526" height="152" alt="image" src="https://github.com/user-attachments/assets/068ea1a9-3874-46fc-a41b-1bfa56e1502d" />

***

 * In the drop-down bar, select Services -> SNMP









