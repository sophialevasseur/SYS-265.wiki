# Network Management
* Implies that you are monitoring your resources and not just waiting for problems.

# Various Methods
* SNMP
> Simple Network Management Protocol
* DHCP --> assigns IP, subnets, gives IPs to new devices
* Versions 1 & 2 are not secure
* **Community String** --> basically a password sent in clear text and default to public is used to access Read-Only resources
* **Version 3** --> Supports encryption, but many legacy devices do not support v3
* Default is public
* The same community strings can only communicate with people in the same community string

# Database Driven
* Management Information Base (MIB) --> 

# Ports and protocols
* 2 ports
* pfSense supports SNMP
* When enabled, it will listen for requests to port 161/UDP
* An external system will use SNMP client to query fw01 for SNMP-based information

# Traps
* An alternative is to set a condition on the SNMP-enabled device, where a certain threshold is reached

# Lab 
* Putting SNMP on nmon-01


