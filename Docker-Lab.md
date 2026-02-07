# Docker Setup
* Take a snapshot of VM before powering on
* Change hardware from WAN to LAN-yourname
* Power on

# Create user account
* elevate to root: 
> `sudo su`

* Create user: 
> `useradd sophia`

* Give user password: 
> `passwd sophia` 

* Give user root priveledge: 
> `usermod -aG wheel sophia`

* If the wheel group isn't present, enter this command then do the above command again
> `sudo groupadd wheel`

* Set hostname: 
> `hostnamectl set-hostname docker01-sophia`

* Exit and log back in as your new user
> `exit`
 

# Network Config
* navigate to the netplan directory
> `cd /etc/netplan`

* Edit the config file
> `sudo vi 00-installer-config.yaml`

* Edit the file to look like the following file:

***
<img width="421" height="457" alt="image" src="https://github.com/user-attachments/assets/8b1f0f44-a9b0-4d11-a2e8-a02e6c444419" />

***

* Save and quit: 
> Esc `:wq`

* Apply the changes
> `sudo netplan apply`

* Check to see if the changes worked
> `ip addr`

***
<img width="613" height="227" alt="image" src="https://github.com/user-attachments/assets/3c572525-792b-4eb5-b07c-e9cdffadb7e9" />

***














