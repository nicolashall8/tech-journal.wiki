* `mgmt01-nicolas` will be the domain server
* Run PowerShell as administrator
* Install AD services: `Add-WindowsFeature AD-Domain-Services`
* Install the forest, specify domain name, and install DNS: `Install-ADDSForest -DomainName vdom.local -InstallDNS`

In DNS Manager,

* Create A records for workstations and servers joining the domain
* Create `Reverse Zones` for **LAN, MGMT, and DMZ**
* Create the PTR records in the corresponding Reverse Zones

### Joining workstations/servers to domain
* Make sure to change the DNS server that's being used to the new domain IP (mgmt01-nicolas)
