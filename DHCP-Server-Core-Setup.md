# DHCP on Server Core

**Commands Used:**
* Add-DhcpServerv4Scope -Name "Internal" -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0 -Description "Internal Network"
* Set-DhcpServerv4OptionValue -DNSServer 10.0.5.5 -DNSDomain nicolas.local -Router 10.0.5.2
* Add-DhcpServerInDC -DNSName nicolas.local

`Remember to change network configurations of devices to automatic instead of static`

