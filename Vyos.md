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
