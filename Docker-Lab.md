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

* Set hostname: 
> `hostnamectl set-hostname docker01-sophia`

* Exit and log back in as your new user
> `exit`

## 
















