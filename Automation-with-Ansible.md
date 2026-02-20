### Starting the Environment: 
* Make sure that before you start up ansible01, ansible02, and controller, take a snapshot of them!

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

* To reach the Linux config settings use the following command: 
  > `nmtui`