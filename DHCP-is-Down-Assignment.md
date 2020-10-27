## DHCP is Down!

* The objective for this assignment was to respond to a ticket regarding the main DHCP server no longer working. I needed to transfer DHCP responsibilities to FS01 in order to get DHCP working again. 

***
## How to configure Windows DHCP server

1. Open up Server Manager -> click on "Add roles and features"
2. Click next through the first two steps of the wizard
3. Select the server to install DHCP on (in this case it's the FS01 server), then click next
4. Check off the box for "DHCP server roles" and click "Add Features"
5. Check off the box for "DHCP server", then click next through the rest of wizard
6. Install at the end of the wizard
7. Restart the server so that DHCP role is added
8. Go to Windows Administrative Tools -> DHCP - to configure DHCP
9. Add a new scope and put in proper IP ranges and other important network configurations
10. Double check the workstation to make sure it's using DHCP and not static configurations
11. If working properly, the workstation will be able to connect and show up in the DHCP tools folder

