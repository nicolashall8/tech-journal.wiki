## DNS + ADDS Role

The goal for this lab was to setup a DNS so that I can use hostnames instead of IP addresses. 
This DNS was setup on a Windows Server 2019 VM. 

### How to change IP address, subnet mask, gateway and DNS : 
1. Go to 'change adapter settings'
2. Click on the adapter being used
3. Click on 'properties' 
4. Click on IPv4

### Important Apps Used: 
_Server Manager_ - can manage local and remote Windows servers 
* adding roles and features
* adding hosts to the DNS
* creating domain users

_Active Directory Users and Computers_ - can manage users and computers on the server

### New Commands Used: 
* nslookup - query's the DNS in order to get the domain name or IP address mapping (name server lookup) 
