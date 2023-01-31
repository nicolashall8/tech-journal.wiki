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


![serverrack](https://user-images.githubusercontent.com/71106483/215865604-bba4ddf4-68a3-4c0e-8266-ed4f40dea79f.PNG)


ESXi Networking


* Created 480-WAN vSwitch

![vswitch1](https://user-images.githubusercontent.com/71106483/215865684-6586a00d-6776-41ee-a21f-60028eb78a0d.PNG)


![vswitch2](https://user-images.githubusercontent.com/71106483/215865695-7b70c79f-6535-48d9-9bc6-ef4f18c9b94a.PNG)


![vswitch3](https://user-images.githubusercontent.com/71106483/215865715-6a1fb3e1-ca57-4601-a9c4-6169976b61da.PNG)


* Created 480-WAN Port Group

![portgroup1](https://user-images.githubusercontent.com/71106483/215865743-370d301d-cda5-429f-903c-cb3b83a8173d.PNG)


![portgroup2](https://user-images.githubusercontent.com/71106483/215865760-9d29a831-a08f-45ed-b9e4-0116bf81496b.PNG)


![portgroup3](https://user-images.githubusercontent.com/71106483/215865770-b7641915-0bd7-4569-85cf-f56684f19ffc.PNG)



Obtained virtual images
* Got ISOs from: `X:\ISOs\S23`
* Uploaded ISOs to dedicated folder in datastore1-super20

![uploadisos](https://user-images.githubusercontent.com/71106483/215865847-6bb6e5ea-f4cc-4a28-83b0-58d86ebc8a9c.PNG)


![uploadisos2](https://user-images.githubusercontent.com/71106483/215865860-d828b3e4-b903-43f5-a03a-04bad7f58650.PNG)



VyOS Firewall Setup


* Created new VyOS VM using ISO in datastore

![vyosvm1](https://user-images.githubusercontent.com/71106483/215866314-3642edba-698e-4b06-873a-9b99b7c28bb9.PNG)


![vyosvm2](https://user-images.githubusercontent.com/71106483/215866332-d3f21529-65b7-4c42-bb24-7aa2f2410841.PNG)


![vyosvm3](https://user-images.githubusercontent.com/71106483/215866348-dba6aa67-6474-4861-a033-e4103ee050d1.PNG)


![vyosvm4](https://user-images.githubusercontent.com/71106483/215866366-e68519af-9896-4964-a82a-d4c2bb0d52a4.PNG)


![vyosvm5](https://user-images.githubusercontent.com/71106483/215866377-c67690db-6577-460e-88e7-0297bee23c95.PNG)


* Removed physical addresses from VyOS network config

![vyosgetridof_mac_addresses](https://user-images.githubusercontent.com/71106483/215866181-95cb22a9-1120-4db5-b456-569d0ea7dd68.PNG)


![delete_mac_addresses_vyos_config](https://user-images.githubusercontent.com/71106483/215866003-a5424b52-2ccd-4515-846f-ce590e51146f.PNG)


* Powered off VM and took snapshot called “Base” 

![snapshot_vyos_base](https://user-images.githubusercontent.com/71106483/215866436-9473d43d-cf28-437c-a2e6-f1699b119fda.PNG)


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


* Created Xubuntu VM

![xubuntu1](https://user-images.githubusercontent.com/71106483/215866613-df53af9c-7851-422f-90b6-9a44916056b1.PNG)


![xubuntu2](https://user-images.githubusercontent.com/71106483/215866619-d2df9502-94d6-4131-a6b7-4236c79a1bd1.PNG)


![xubuntu3](https://user-images.githubusercontent.com/71106483/215866691-f9bda7f9-7ea7-412c-a0be-a288f330b5dd.PNG)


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
