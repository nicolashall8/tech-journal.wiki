## Tips for getting VLANs and DHCP working properly
* Make sure DHCP is turned on / enabled on the server
* On the main router, make sure to type `ip routing` to enable it
* Add the default gateway for _each_ VLAN on the main router: `interface vlan (vlan #)` -> `ip address (vlan default gateway) (vlan subnet mask)`
* Make sure to type `no shutdown` when configuring the IP address for VLAN 1 since it's disabled by default
* Make sure core switches and router are connected through trunk ports
* When pointing traffic to the DHCP server, make sure to use `ip helper-address (default gateway of DHCP server's VLAN)` Don't use the DHCP server's IP address
* Use copper-cross over cables to connect the same devices together (example: switches)
* When testing DHCP with PC's, make sure PC's are on the correct VLAN 

## Setting Up DNS Server
* Enable DNS: Click on DNS server -> Services -> DNS -> Turn it On -> Add records by typing the desired hostname and the corresponding IP address
* Syncing DNS with the DHCP server: Go to DHCP services -> Edit the Server Pools to include the IP address of the DNS server -> Refresh clients' DHCP and DNS server IP should be assigned



