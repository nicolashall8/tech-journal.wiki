# Linux Configuration

The goal for this lab was to become more familiar with using Linux. Specifically, the distribution CentOS. One of the main parts to the lab was doing network configuration for dhcp01. 

### What is DHCP?
DHCP stands for Dynamic Host Configuration Protocol

DHCP operates on UDP ports 68 (for client) and 67 (for server)

**It's job is to:**
* Assign unique IP addresses to hosts
* Provides other network addresses like the DNS address, default gateway and subnet mask

DHCP comes as a **client** and a **server**

**There are four DHCP types:**
1. _DHCPDiscover_ - Looks for a DHCP server
2. _DHCPOffer_ - The DHCP server offers an address
3. _DHCPRequest_ - The host requests to least the address
4. _DHCPACK_ - DHCP server sends the IP addresses to the host

### Linux Commands Used: 
* _ifconfig_ - shows network interface configuration
* _pwd_ - shows the present working directory
* _cd_ - change directory

     _cd .._ - move around directories

     _cd ~_ - moves to home directory

* _ls_ - lists files in a directory 

     _ls -l_ - shows a long list

     _ls -la_ - shows hidden files in a directory

* _man hier_ - manual page that shows each directory in the file hierarchy
* _mkdir_ - create a directory
* _sudo_- grants temporary root privilege 
     sudo -i - root privilege for an extended period of time
* _groups_ - shows the groups the user is assigned to
* _history | head -n 10_ - shows last 10 commands used
* _cat_ - opens a file in a directory
* _whoami_ - shows user logged in
* _nmtui_ - application that allows you to configure dhcp01 network settings
* _ssh_ - allows for remote access into linux systems

     ssh nicolas@dhcp01-nicolas

### How to add a DNS record
1. Go to Server Manager
2. Navigate to DNS Manager 
3. Navigate through the folders to Forward Lookup Zones\nicolas.local
4. Right click and select New Host(A or AAAA)
6. Once name and IP address is filled out make sure to check off "create PTR record" 

### How to setup a static IP address in Cent OS: 
1. nmtui - brings up the GUI for configuring network addresses
2. Hit enter on "Edit a connection"
3. Choose the connection, in this case it's "ens192"
4. Change IPv4 configuration from "Automatic" to "Manual"
5. Next, click "show" on IPv4 configuration
6. Enter in the static IP address


