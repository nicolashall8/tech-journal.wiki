How to create pools

Working with serverPool

Assigning ip helper addresses
* Go on the switch/router CLI
* `enable` -> `config terminal` -> `interface vlan 100` -> `ip helper-address 10.34.1.1`
* This points the router to the DHCP server and must be done for _every_ vlan

Any issues you encountered