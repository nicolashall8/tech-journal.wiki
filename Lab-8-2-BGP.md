### Configuring BGP on Routers
* Enter BGP router config mode: `router bgp asnumber` Example: `router bgp 3033`
* Configure the router's neighbors in BGP: `neighbor ipaddress remote-as asnumberoftheneighbor` Example: `router bgp 1010` > `neighbor 192.168.1.2 remote-as 2054`
* Advertise network on BGP: `network ipaddress mask subnetmask` Example: `router bgp 2054` > `network 192.168.3.0 mask 255.255.255.252`
* Delete BGP router interface: `no router bgp asnumber` Example: `no router bgp 1010`
* What is an AS number? It stands for Autonomous System number and it's used to identify a network under a unique routing policy


