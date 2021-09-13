### Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
* Enter Configuration Mode: `configure terminal`
* User EXEC Mode: On by default (Ex: Switch>)
* Privileged EXEC Mode: `enable` (Ex: Switch> enable)
* Global Configuration: `configure` (Ex: Switch# configure)
* Interface Configuration: `interface` (Ex: Switch(config)# interface)
* VLAN Interface Configuration: `interface vlan (vlan# here)` (Ex: (config) interface vlan 100)
* Display Interface Configuration: `show interface`
* Display Interface & Port Info: `show interface switchport`


### Commands to create VLANS on switch
* Create VLAN: `vlan (vlan #)` & `name (vlan name)` (Ex: vlan 1 name Students)
* Turn on IP routing on Switch: `ip routing` (Ex: (config) ip routing)
* Set VLAN IP's on Routing Switch: `interface vlan (vlan# here)` & `ip address (ip address here) (subnet mask here)` (Ex:  


### Setting access and trunk ports on switch
* Configuring Trunk Port: `configure terminal` -> `interface (interface name)` -> `switchport trunk allow vlan (vlan# range)`
* Configuring Access Port: `configure terminal` -> `interface (interface name)` -> `switchport access vlan (vlan#)`

### Configure interfaces in "ranges"
* Configure VLAN Ports on Switch: `interface range FastEthernet 0/x-y` (Ex: (config) interface range FastEthernet 0/5-12)
* Set VLAN Port Range: `switchport access vlan x` (Ex: (config-if-range) switchport access vlan 100)
