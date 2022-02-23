* `mgmt01-nicolas` will be the domain server
* Run PowerShell as administrator
* Install AD services: `Add-WindowsFeature AD-Domain-Services`
* Install the forest, specify domain name, and install DNS: `Install-ADDSForest -DomainName vdom.local -InstallDNS`

* The following can be done with PowerShell
* Create A records for workstations and servers on the network (fw01, fw-mgmt, log01, web01, wks01, mgmt01)
* `Add-DnsServerResourceRecordA -Name [Hostname here] -ZoneName [Zone Name here] -IPv4Address [IP here]`
* Create `Reverse Zones` for **LAN, MGMT, and DMZ**
* `Add-DnsServerPrimaryZone -NetworkID [Net ID here] -ReplicationScope [Replication Scope here]`
* Create the PTR records for workstations and servers in the newly created Reverse Zones
* `Add-DnsServerResourceRecordPtr -Name [Name here] -ZoneName [Zone Name here] -AllowUpdateAny -PtrDomainName [Name here]`
* Records can be easily created through the DNS Manager GUI as well

Access DNS Manager:
1. Go to Server Manager
2. Click on DNS tab on the left-hand side
3. Right-click on mgmt01-nicolas and select DNS Manager

### Joining workstations/servers to domain
* Double check DNS records are made correctly for the workstations/servers joining the domain
* Make sure to change the DNS server that's being used to the new domain server IP (mgmt01-nicolas)
* On Windows workstations, `Control Panel` > `System and Security` > `System` > `Change Settings` > `Change Domain`
