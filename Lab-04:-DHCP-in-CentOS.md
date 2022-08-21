## DHCP 

In this lab, I setup DHCP in CentOS so that I don't have to manually configure IP addresses. 

***


**Three other items related to DHCP:**

1. User Datagram Protocol (UDP)

* DHCP uses UDP on port 67 to communicate to clients. Clients use port 68. 
* DHCP packets show up under UDP and the filter to find them is: UDP == 67
2. Address Resolution Protocol (ARP)

* ARP is very similar to DHCP in that instead of assigning IP addresses, it assigns physical addresses to systems on the network.
* ARP sends out broadcasts to every device on the network
* These broadcasts show up as purple packets in wireshark with info regarding questions of who is at a certain address.

3. Domain Name System (DNS)

* DNS and DHCP work together. DNS associates names with the IP addresses that are assigned by DHCP.

* DNS shows up in wireshark in light blue packets with the DNS protocol. The packets are labeled with query info. 

**Helpful (New) Commands Used:**

default-lease-time (time in seconds); - This sets the default lease time of the assigned IP addresses. 

max-lease-time (time in seconds); - This sets the maximum lease time of the assigned IP addresses. 

ipconfig /release - releases current DHCP

ipconfig /renew - renews DHCP info

systemctl status dhcpd - checks the status of the DHCP service


