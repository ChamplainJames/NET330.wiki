# ServerPool is the default pool, it is used for VLAN1 management.
# To create a pool
* The default gateway inputted is the router address for the specific VLAN
* Leave DNS as 0.0.0.0
* Starting IP address is the first IP you want to assign
* Subnet Mask for that VLAN
* Maximum users should be set as many hosts are needed
* TFTP will be left at 0.0.0.0
# DHCP Relay
* Go to the router for your VLANS
* In CLI, do enable, config t
* Change interfaces; interface vlan (number)
* ip helper-address (IP of the DHCP Server)