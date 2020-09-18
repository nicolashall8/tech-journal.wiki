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

### How to add host:
1. Go on server manager
2. Scroll down to DNS on the left side
3. Right click on the AD01 workstation
4. Click DNS Manager
5. Go to 'Forward Lookup Zones' folder
6. Find name.local and right click on it
7. Choose New Host (A or AAAA)

### Adding users: 
1. Active Directory Users and Computers app
2. Find 'Users' folder
3. Right click inside that folder and choose 'New' -> 'User'
4. Set parameters & privilege's (by adding to admin group or not)

### How to change computer's hostname / add to domain: 
1. Control Panel
2. System Properties 
3. Computer Name / Domain Changes

 

