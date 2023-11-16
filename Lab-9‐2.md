# Configuring BGP
* enable and config t in command line
* router bgp (AS number) Ex. router bhp 1010
* neighbor (IP address) remote-as (AS number of the neighbor) Ex. neighbor 192.168.2.2 remote-as 3033
* network (IP address) mask (subnet mask of the IP) Ex. network 192.168.2.0 mask 255.255.255.252
* # BTV Router
* router bgp 3033
* neighbor 192.168.2.1 remote-as 1010
# Vernont ISP
* router bgp 1010
* neighbor 192.168.2.2 remote-as 3033
* neighbor 192.168.1.2 remote-as 2054
* network 192.168.2.0 mask 255.255.255.252
* network 192.168.1.0 mask 255.255.255.252
# Pacific ISP
* router bgp 2054
* neighbor 192.168.1.1 remote-as 1010
* neighbor 192.168.4.2 remote-as 5132
* neighbor 192.168.3.2 remote-as 34908
* network 192.168.1.0 mask 255.255.255.252
* network 192.168.4.0 mask 255.255.255.252
* network 192.168.3.0 mask 255.255.255.252
# Partner Co.
* router bgp 34908
* neighbor 192.168.3.1 remote-as 2054
* network 10.15.6.0 mask 255.255.255.0
* network 192.168.3.0 mask 255.255.255.252
# Customer Co.
* router bgp 5132
* neighbor 192.168.4.1 remote-as 2054
* network 192.168.4.0 mask 255.255.255.252
* network 10.200.24.0 mask 255.255.255.0