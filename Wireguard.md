Install Wireguard: https://www.wireguard.com/install/ 

### Configuration for wg0 on Edge01
* `set interfaces wireguard wg0 address '10.0.99.1/24'`
* `set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32'`
* `set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here`
* `set interfaces wireguard wg0 port '51820'`
* `run generate pki wireguard key-pair install interface wg0`

### Tunnel Configuration on Traveler

[Interface]

PrivateKey = private key from traveler

Address = 10.0.99.100/32

[Peer]

PublicKey = public key from edge01

AllowedIPs = 10.0.99.1/32, 172.16.200.0/28

Endpoint = 10.0.17.133:51820

* This configuration will allow you to `Activate` the tunnel

### Configuration Commands on Edge01

* `set firewall name VPN-to-LAN default-action 'drop'`
* `set firewall name VPN-to-LAN enable-default-log`

* `set interfaces wireguard wg0 address '10.0.99.1/24'`
* `set interfaces wireguard wg0 peer traveler-nicolas allowed-ips '10.0.99.100/32'`
* `set interfaces wireguard wg0 peer traveler-nicolas public-key 'publickeygoeshere'`
* `set interfaces wireguard wg0 port '51820'`
* `set interfaces wireguard wg0 private-key 'privatekeygoeshere'`


* `set firewall name LAN-to-VPN rule 1 action 'accept'`
* `set firewall name LAN-to-VPN rule 1 state established 'enable'`


* `set firewall name VPN-to-LAN rule 10 action 'accept'`
* `set firewall name VPN-to-LAN rule 10 destination address '172.16.200.11'`
* `set firewall name VPN-to-LAN rule 10 destination port '3389'`
* `set firewall name VPN-to-LAN rule 10 protocol 'tcp'`
* `set firewall name VPN-to-LAN rule 10 source address '10.0.99.100'`


* `set zone-policy zone LAN from wg0 firewall name 'LAN-to-VPN'`
* `set zone-policy zone wg0 from LAN firewall name 'VPN-to-LAN'`
* `set zone-policy zone wg0 interface 'wg0'`

### Firewall Configuration Commands for fw-mgmt

* `set firewall name VPN-to-MGMT default-action 'drop'`
* `set firewall name VPN-to-MGMT enable-default-log`
* `set firewall name LAN-to-MGMT rule 25 action 'accept'`
* `set firewall name LAN-to-MGMT rule 25 destination address '172.16.200.11'`
* `set firewall name LAN-to-MGMT rule 25 destination port '3389'`
* `set firewall name LAN-to-MGMT rule 25 protocol 'tcp'`
* `set firewall name LAN-to-MGMT rule 25 source address '10.0.99.100'`

### Enable RDP on MGMT
* Enable RDP in Windows Settings


