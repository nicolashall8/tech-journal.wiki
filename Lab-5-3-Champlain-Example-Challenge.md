
- Network Configuration (IP's, default gateway, subnet mask) are configured for: 
Foster PC's, Skiff PC's, Server's

- I designated inside and outside for CC Border Router

- created ip nat pool called group1 (for skiff and foster) 
`ip nat pool group1 219.93.144.4 219.93.144.4 netmask 255.255.255.0`

- created access-list for foster
`access-list 1 permit 192.168.3.0 0.0.0.255`

- created access-list for skiff
`access-list 1 permit 192.168.1.0 0.0.0.255`

- set access rule allowing inside IP's to be translated to outside IP's
`ip nat inside source list 1 pool group1 overload`

Configure Static NAT on Border Router so that BT Server can access Ireland Pub Web Server

on border router: `ip nat inside source static 192.168.7.3 219.93.144.3`

try - ip route on all routers

on BT router: `ip route 192.168.7.0 255.255.255.0 219.93.144.1`

on border router: `ip route 192.168.7.0 255.255.255.0 192.168.7.1`

on ireland data center: `ip route 219.93.144.0 255.255.255.0 192.168.7.3`
