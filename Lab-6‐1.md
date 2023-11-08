# [Config NAT]
# [Router Configs]
* interface fa 0/0
* ip address 10.0.0.1 255.0.0.0
* no shutdown
* exit
* interface serial 0/0/0
* ip address 20.0.0.2 255.0.0.0
* no shutdown
* exit
# [Router 0 Config]
* interface fa 0/0
* ip address 30.0.0.1 255.0.0.0
* no shutdown
* exit
* interface serial 0/0/0
* ip address 20.0.0.1 255.0.0.0
* clock rate 64000
* bandwidth 64
* no shutdown
* exit
# [Routing]
* For R1 (ip route 30.0.0.0 255.0.0.0 20.0.0.1
* For R0 (ip route 50.0.0.0 255.0.0.0 20.0.0.2
* [NAT]
* interface fa 0/0
* ip nat inside
* exit
* interface serial 0/0/0
* ip nat outside
* exit
# [creating static rule]
* ip nat inside source static 10.0.0.2 50.0.0.1