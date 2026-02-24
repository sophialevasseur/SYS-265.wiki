# Network Management
* Implies that you are actually and proactively managing resources connected to your network and not waiting for problems.
* Proactive versus reactive response to many system problems and issues.
* Systems can be queried about their general health:
  * CPU Utilization, Disk Utilization and Status, Temperature, Memory, etc

# Various Methods
* SNMP (Today's Lab)
* Proprietary Agents
* Log Centric systems
* Homegrown
* We will examine SNMP, and student groups will pick another technology to evaluate

# SNMP
* Simple Network Management Protocol
  * Usually the least common denominator for Network Management.
  * Version 1 + 2 == not secure
  * A community string is basically a password, sent in clear text & defaulted to “public”, is used to access Read-Only resources.  
  * Version 3 Supports Encryption, but many legacy devices do not support v3.

# Database Driven
* Three Components
  * Managed Device
  * SNMP Service/Agent (Runs on the Device)
  * Network Management System


* Management Information Base ([MIB](https://en.wikipedia.org/wiki/Management_information_base))
  * Contains a Hierarchical List of Object Identifiers ([OID](https://en.wikipedia.org/wiki/Object_identifier)s)
  * SNMP Compliant systems map OIDS to system parameters such that someone can Query the System Location OID on multiple devices and the device will know which data to return.

# Ports and protocols
* Example
  * pfSense supports SNMP
  * When enabled, it will listen for requests to port 161/UDP.
  * An external system (typically a management system) will use an SNMP client to query fw01 for SNMP based information.
  * This is a Client->Server Pull Method.  
    * SNMP Get/Set Requests

# Traps
* An alternative is to set a condition on the SNMP enabled device, where when a certain threshold is reached (ex: CPU temperature)
  * The device will send an SNMP Trap to a management system listening on UDP/162 for a more proactive response
  * SNMP Trap/Inform

# Lab 
* SNMP Agents
  * Enable existing SNMP agent on fw01
  * Configure a management system to launch SNMP queries (nmon01)
  * Install SNMP agents on:
    * ad01
    * web01
  * Command line tests

# Project: Network Management Server: 
* Research Open Source Network Management Systems
  * Meet with new teammate and select the system you are going to evaluate today and see if you can each get it installed
  * Be prepared to discard it if it doesn’t look useful and move on to another
  * Requirements:
    * Open Source
    * Can support SNMP
    * Supports another type of monitoring agent (Windows/Linux)
    * Dashboard that shows all your resources
      * This means you will need to install agents on other SYS-265 systems
    * Alerts that show a system that is down (hasn’t reported in)
    * Alert that shows a system with hard drive space problems
      * See if you can create a threshold event (ex:  drive is 55% full)

# Project Advice: 
* **Sense of Priority**: two weeks will come and go faster than you know it
* **Split research**: pick the project that shows the most promise, and have a backup
* Arrange virtual team meetings 
* Have something working by next week
* **Video Demo**: the following week, followed by next module

# General Notes From Lecture: 
* DHCP --> assigns IP, subnets, gives IPs to new devices
* Versions 1 & 2 are not secure
* **Community String** --> basically a password sent in clear text and default to public is used to access Read-Only resources
* **Version 3** --> Supports encryption, but many legacy devices do not support v3
* Default is public
* The same community strings can only communicate with people in the same community string