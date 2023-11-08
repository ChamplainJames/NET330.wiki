## Consoling into MLS
* Console cable into my PC
* COM4 (Check device manager for what port the cable is using)
* Pulling up Putty application
* Going into “serial” and configuring to run on port COM4
* Back to session, do “serial” and have the port as COM4 and click open
## Configuring MLS
* Enable, Config t
* Changing Hostname: Hostname “Central MLS”
* Creating Vlans: “Vlan 200” and “vlan 210” to create vlans
* Enabling IP routing: “Ip routing” to enable ip routing
* Changing Interfaces: Interface Vlan 200
* Defining Vlans: Name Central-Clinic
* Changing Interfaces: Interface Vlan 210
* Defining Vlans: Name Central-Admin
## Setting up the VLAN's IP's
* Interface vlan 200
* Ip address 192.168.20.1
* Exit
* Interface vlan 210
* Ip address 192.168.21.1
* ## Trunk ports
* Interface GI4/0/3
* switchport trunk encapsulation dot1q
* Interface GI5/0/3
* switchport trunk encapsulation dot1q
## Saving configuration
* Running-config copy-config

## To see configurations and available ports
* show run
* ## Issue we ran into
* The issue was saying native mismatch for ports on vlan 200 between the North and South Switch. They were on different ports on each switch at first, but then I swapped them to both GI2/0/2 for vlan 200. After that, the error went away.
## Improvements for the future
* Keeping better track of what ports are being used, and what kind (access, trunk)