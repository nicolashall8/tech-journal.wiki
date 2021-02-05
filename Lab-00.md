### Lab 00: Routing and Windows

The objective for this lab is to do the initial setup and configuration for this virtual server environment. 

**Pfsense Firewall Setup(FW01)**
* VM settings should have WAN and LAN on network adapter 1 and 2 respectively
* Must setup both WAN and LAN network configurations 
* Go through network configuration settings (option 8 at the main menu)

**Windows Workstation Setup (WKS01)**
* Uses LAN for network adapter in VM settings
* Setup local user admin account: Search bar -> lusrmgr.msc -> New User -> Add to admin group
* Static network configuration: Adapter settings -> choose adapter -> properties -> IPv4 
* IMPORTANT: Change DNS servers after ad01 is setup so that wks can join domain
* Join wks01 to domain: system information -> about -> change domain

**Server Core Setup (AD01)**
* sconfig - command that brings up configuration menu
* Basic network configuration
* Install AD: Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
* Install Forest: Install-ADDSForest -DomainName (domain name)

**3 Topics I want to Learn More About**
1. Being able to use AD only from Server Core (learning more AD commands)
2. From the lecture, learn more about unique linux distros
3. How to automate certain configuration processes to save time











