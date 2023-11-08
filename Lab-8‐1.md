# Configuring OSPF
## Create the OSPF instance
* In the command line, enable, config t
* router ospf 1
* network (IP address) wildcard mask area 0 (Example: network 10.28.40.1 0.0.0.255 area 0)
* Make sure to advertise the networks it's directly connected to