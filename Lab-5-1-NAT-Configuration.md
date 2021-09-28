## Configure Router Interfaces
* Set Router Hostname `hostname R1`
* Determine FastEthernet Interface `interface fastethernet 0/0`
* Set IP address for FE 0/0 `ip address (IP) (subnet mask)`
* Determine Serial Interface `interface serial 0/0/0`
* Set IP address for serial 0/0/0 `ip address (IP) (subnet mask)`
* `no shutdown`
* Configure Routing `ip route (First IP address (subnet mask) (IP address to route first one to)`

## Setting NAT Interfaces
* Specify Interface `interface fastEthernet 0/0` 
* Define Inside NAT Interface `ip nat inside`
* Specify Interface `interface serial 0/0/0`
* Define Outside NAT Interface `ip nat outside`
* Create the Static Rule `ip nat inside source static (first IP) (second IP)`
* Static Example `ip nat inside source static 10.0.0.2 50.0.0.1` allows 50.0.0.1 to be used as a route from 10.0.0.2