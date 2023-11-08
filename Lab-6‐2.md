# Configuring PAT
# Router 1
* interface fa 0/0
* ip address 192.168.0.1 255.255.255.0
* no shutdown
* exit
* interface serial 0/0/0
* ip address 30.0.0.1 255.0.0.0
* no shutdown
* exit
# Router 2
* interface fa 0/0
* ip address 20.0.0.1 255.0.0.0
* no shutdown
* exit
* interface serial 0/0/0
* ip address 30.0.0.2 255.0.0.0
* no shutdown
* exit
# Routing
* R1 (ip route 0.0.0.0 0.0.0.0 30.0.0.2)
* # R1 Inside and Outside interfaces
* interface fa 0/0
* ip nat inside
* exit
* interface serial 0/0/0
* ip nat outside
* exit
# PAT
* Address Pool
* ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
* Access-list
* access-list 1 permit 192.168.0.0 0.0.0.255
* Access rule
* ip nat inside source list 1 pool test overload
# Verify PAT is working
* show ip nat translations