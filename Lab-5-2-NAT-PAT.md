### Configure PAT
* All routers must be configured correctly (refer to Lab 5-1 router configuration)
* Define inside & outside interfaces: `interface fastethernet 0/0` or `interface serial 0/0/0` -> `ip nat inside` or `ip nat outside`
* Create an Address Pool with the Public IP address for the clients: `ip nat pool test (public IP) (same public IP) netmask (subnet mask)`
* Create an Access List with the Internal IP addresses that can access the Address Pool: `access-list 1 permit (private IP) (wildcard subnet mask)`
* Set the Access Rule that allows Inside IP addresses to be translated to outside IP addresses: `ip nat inside source list 1 pool test overload`
* Verify PAT is Working: `ping (server IP)` or access web server via server IP through PC browser
* Verify PAT connections by Showing NAT Table: `show ip nat translations`
* Access Simulation Mode: Click on the stopwatch icon in the bottom right of packet tracer (next to Realtime)
* Edit Packet/Protocol Filters: On the bottom left of the Simulation panel there is a button called `edit filters` click this and choose what filters you want to look for during the simulation