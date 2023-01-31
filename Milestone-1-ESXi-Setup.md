# Chronological Journal

### 1/18/23

* Obtained Supermicro Server
* Installed 64 GB of RAM
* Used a hub with many VGA & USB ports to connect multiple servers to one monitor and keyboard 
* Used IPMI USB to connect to the server temporarily using a DHCP address from the Foster network
* Temporary DHCP address: `https://192.168.3.170`


How to remotely access server interface


* Remote Control tab
* In the drop down menu, IKVM HTML5


Installed `ESXi 8.0`


* Formatted USB plugged into the server with ESXi 8.0 ISO
* Rebooted the server and went to Boot Menu (F11)
* Selected the USB 
* Selected the ESXi 8.0 installer
* Selected the main 500GB hard drive
* Installed ESXi, set root password


### 1/25/23

Server Configuration Info


* Hostname: `super20`
* Static IP Address: `192.168.7.30`
* ESXi Interface: `https://192.168.7.30/`
* Physical Network Adapter: `vmnic1`
* Only using datastore1
* Installed super20 into the server rack located in Joyce


ESXi Networking


* Created 480-WAN vSwitch
* Created 480-WAN Port Group


Obtained virtual images
* Got ISOs from: `X:\ISOs\S23`
* Uploaded ISOs to dedicated folder in datastore1-super20


VyOS Firewall Setup


* Created new VyOS VM using ISO in datastore
* Removed physical addresses from VyOS network config
* Powered off VM and took snapshot called “Base” 
* Changed password for VyOS
* Firewall configuration commands below
* `Delete interfaces ethernet eth0 address dhcp`
* `Set interfaces ethernet eth0 address 192.168.7.60/24`
* `Ping 192.168.7.250`
* `Set protocols static route 0.0.0.0/0 next-hop 192.168.7.250`
* `Set interfaces ethernet eth0 description CYBERLAB`
* `Set interfaces ethernet eth1 description 480-WAN`
* `Set interfaces ethernet eth1 address 10.0.17.2/24`
* `Set system name-server 192.168.4.4`
* `Set system name-server 192.168.4.5`
* `Set service dns forwarding listen-address 10.0.17.2`
* `Set service dns forwarding forwarding allow-from 10.0.17.0/24`
* `Set service dns forwarding system`
* `Set nat source rule 10 source address 10.0.17.0/24`
* `Set nat source rule 10 outbound-interface eth0`
* `Set nat source rule 10 translation address masquerade`
* `Set system host-name super20-480-fw`
* `Ping google.com`


Xubuntu-WAN Setup


* Installation
* Go through default installation wizard
* Make sure to select minimal installation
* Remove ISO after OS is installed
* Prepare xubuntu VM for base image snapshot
* Download Devin’s script from here: `https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh` 
* `Chmod +x ubuntu-desktop.sh`
* `./ubuntu-desktop.sh -y`
* Remove the script and other files that are left in the main directory
* Poweroff the VM 
* Switch from VM Network to 480-WAN network
* Take a snapshot called Base
* Delete champuser and their home directory: `Userdel -r champuser`
* Do this if there is a process running under user account: `killall -u champuser`
* Create privileged named user: `adduser nicolas` & `usermod -aG sudo nicolas`


Network Info
* Hostname: `super20-xubuntu-wan`
* IP: `10.0.17.100/24`
* Gateway: `10.0.17.2`
* DNS: `10.0.17.2`
* DNS search domain: `480.local`
