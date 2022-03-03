### How to Make Changes in VyOS
1. Enter Configuration Mode: `configure`
2. Make changes 
3. Commit Any Changes done in Config mode: `commit`
4. Save Changes: `save`
***

* Set System Hostname: `set system host-name fw01-nicolas`
* Show Current Interfaces: `show interfaces`
* Delete an Interface (Example): `delete interfaces ethernet eth0 address dhcp`
* Set a Description for an Interface (Example): `set interfaces ethernet eth0 description SEC350-WAN`
* Set an Interface: `set interfaces ethernet ethX address IPADDRESS/MASK`
* Set a Default Gateway: `set protocols static route 0.0.0.0/0 next-hop DEFAULTGATEWAY`
* Set DNS: `set system name-server NAMESERVERIPADDRESS`
***

### Configure NAT (Example Steps)
1. Set the Description: `set nat source rule 10 description "NAT FROM DMZ to WAN"`
2. Set the Interface: `set nat source rule 10 outbound-interface eth0`
3. Set the Network Address: `set nat source rule 10 source address 172.16.50.0/29`
4. Set the NAT Translation: `set nat source rule 10 translation address masquerade`
5. `commit` & `save`
***

### Configure DNS Forwarding (Example Steps)
1. Set the DNS Listen Address: `set service dns forwarding listen-address 172.16.50.2`
2. Allow DMZ IP Range to Use DNS Forwarding: `set service dns forwarding allow-from 172.16.50.0/29`
3. Enable DNS Forwarding: `set service dns forwarding system`
4. `commit` & `save`
***

### User Management
* Change Password of a User: `set system login user [username] authentication plaintext-password [password]`
* Create New User: `set system login user nicolas authentication plaintext-password password123` & `set system login user nicolas level admin`
* Note: There are two user privilege levels in VyOS; operator and admin
***

### Setup SSH Between rw01 and fw01
On fw01-nicolas:
* Enable SSH: `set service ssh` 


On rw01-nicolas:
* Create a hidden directory and modify privileges: `mkdir –p $HOME/.ssh` & `chmod 0700 $HOME/.ssh`
* Generate the Keypair: `ssh-keygen`
* Don't need a passphrase in this case and name can be sec350key
* Copy the SSH Key to fw01: `cat ~/.ssh/id_rsa.pub | ssh nicolas@10.0.17.133 "mkdir -p ~/.ssh && touch ~/.ssh/authorized_keys && chmod -R go= ~/.ssh && cat >> ~/.ssh/authorized_keys"`
* SSH into fw01: `ssh nicolas@10.0.17.133`
***

### RIP Configuration
* Enable RIP: `set protocols rip interface [interface name]`
* Example: `set protocols rip interface eth2` eth2 is LAN
* Share routes to other network: `set protocols rip network [network address]`
* Example: `set protocols rip network 172.16.50.0/29` this is sharing routes with the DMZ (172.16.50.0/29)
***

### How to Update VyOS
* Add the VyOS iso that you want to use: `add system image [link to iso download]`
* Go through default steps
* Reboot VyOS: `reboot`
***

## Network Firewall Creation
* Associate firewall zones with interfaces: `set zone-policy zone [network] interface [interface]` Example: `set zone-policy zone LAN interface eth0`
* Create a basic firewall: `set firewall name [firewall name] default-action drop` & `set firewall name [firewall name] enable-default-log` 
* Some examples of firewall names are: `LAN-to-MGMT`, `WAN-to-DMZ`, `DMZ-to-WAN`
* `default-action drop` makes it so any connection is immediately dropped. This can be changed later when specific firewall rules are made. 
* `enable-default-log` enables logging of any connections being made on that network
* Assign the created firewall to a zone: `set zone-policy zone [network] from [network] firewall name [firewall name]` Example: `set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ`
* Create a firewall rule: `set firewall name [firewall name] rule [rule number]` 
* Firewall rule that accepts connections: `set firewall name [firewall name] rule [rule number] action accept`
* Specify if connections can be made only to/from a specific IP: `set firewall name [firewall name] rule [rule number] destination address [IP address]`
* Specify only allow connections from a certain port: `set firewall name [firewall name] rule [rule number] destination port [port number]`
* Specify a certain protocol: `set firewall name [firewall name] rule [rule number] protocol [protocol name]`

Firewall rule example:
 
1. `set firewall name LAN-to-MGMT rule 15 action accept`
2. `set firewall name LAN-to-MGMT rule 15 destination address 172.16.200.10`
3. `set firewall name LAN-to-MGMT rule 15 protocol icmp`

* This firewall rule allows ICMP connections to the log01 server (172.16.200.10) on MGMT from LAN
* **Note:** Creating a firewall rule like this one doesn't ensure that the connection will be accepted. The connection returning back through the firewall will be blocked so that means an additional rule needs to be setup. 

Create a firewall rule that allows established traffic back through the firewall:

1. `set firewall name [firewall name] rule [rule number] action accept`
2. `set firewall name [firewall name] rule [rule number] state established enable`

Useful commands to check firewall and zone configuration

* Check a firewall configuration: `show firewall name [firewall name]`
* Check specific rule on a firewall: `show firewall name [firewall name] rule [rule number]`
* Show all the zones: `show zone`
* Show firewall info: `show firewall`

[Network Firewalls 1 Reflection](https://github.com/nicolashall8/tech-journal/wiki/Lab-4.2-Network-Firewalls-1) 

See [fw01](https://github.com/nicolashall8/tech-journal/blob/master/SEC350/fw01configurationweek4.txt) and [fw-mgmt](https://github.com/nicolashall8/tech-journal/blob/master/SEC350/fw-mgmtconfigurationweek4.txt) VyOS configurations to see all the commands in action
***

### Debugging Firewall Blocks
* The following commands will be an example of how to debug a firewall blocking a connection from WAN to DMZ
1. On fw01, view logs: `tail -f /var/log/messages | grep WAN`
2. On the WAN machine, attempt to connect to a web server on DMZ: `curl http://172.16.50.3`
3. The log should appear in fw01 containing something similar to `[WAN-to-DMZ-default-D]` as a name
4. Some important things to note in this log are the destination address `DST` and the destination port `DPT`
5. In this case, the destination address is the web server on DMZ trying to be reached from WAN and the port is 80
6. This information helps me understand that a firewall rule needs to be created to allow HTTP traffic from WAN to DMZ. Refer to the guide above on how to create a Firewall Rule that allows the web server's IP, port 80, and TCP protocol. 

### New Firewall Rules for Week 5

Allow mgmt01 to SSH into web01

* `set firewall name MGMT-to-LAN rule 10 action 'accept'`
* `set firewall name MGMT-to-LAN rule 10 destination address '172.16.50.3'`
* `set firewall name MGMT-to-LAN rule 10 destination port '22'`
* `set firewall name MGMT-to-LAN rule 10 protocol 'tcp'`
* `set firewall name MGMT-to-LAN rule 10 source address '172.16.200.11'`

Allow fw01 to SSH into web01

* `set firewall name LAN-to-DMZ rule 15 action 'accept'`
* `set firewall name LAN-to-DMZ rule 15 destination address '172.16.50.3'`
* `set firewall name LAN-to-DMZ rule 15 destination port '22'`
* `set firewall name LAN-to-DMZ rule 15 protocol 'tcp'`

Allow port 123/UDP (Network Time Protocol) for web01

* `set firewall name DMZ-to-WAN rule 10 action 'accept'`
* `set firewall name DMZ-to-WAN rule 10 destination port '123'`
* `set firewall name DMZ-to-WAN rule 10 protocol 'udp'`
* `set firewall name DMZ-to-WAN rule 10 source address '172.16.50.3'`

On Web01, ensure this rule works by testing chrony

* `sudo chronyc sources`
* The numbers shouldn't be 0
* If the numbers are 0, try restarting the service: `sudo systemctl restart chronyd`

Ensure established traffic gets through on WAN-to-DMZ

* `set firewall name WAN-to-DMZ rule 1 action 'accept'`
* `set firewall name WAN-to-DMZ rule 1 state established 'enable'`

### Port Forwarding

Allow SSH to jumpbox using NAT translation address of fw01 interface IP to jumpbox IP

* `set nat destination rule 15 description "SSH->JUMP"`
* `set nat destination rule 15 destination port 22`
* `set nat destination rule 15 inbound-interface eth0`
* `set nat destination rule 15 translation address 172.16.50.4`
* `set nat destination rule 15 translation port 22`


