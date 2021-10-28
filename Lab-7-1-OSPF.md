### Configuring OSPF on Routers
* OSPF must be configured on ALL routers
* Using the same instance number and area number is fine
* Create OSPF instance: `router ospf _instancenumber_` Example: `router ospf 1`
* Configure network for instance: `network _networkaddress wildcardmask areanumber_` Example: `network 10.6.40.0 0.0.0.255 area 0`
* Routers should only advertise their **directly connected networks**
* Delete OSPF instance: `no router ospf _instancenumber_` Example: `no router ospf 1`
* If you mess up when configuring an instance just delete it, remake, and reconfigure
* View OSPF database: `show ip ospf database`
* View the IP route on routers: `show ip route`

