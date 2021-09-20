How to create pools
* Rename the pool
* Change the default gateway to the router address of the desired VLAN
* DNS can stay at 0.0.0.0 (for this lab)
* Change the starting IP address (this is the DHCP IP range)
* Choose the correct subnet mask for the VLAN
* Look at the subnet mask and determine the maximum amount of users that are available (it can do this automatically)
* TFTP can stay at 0.0.0.0
* Select 'Add' and it will create the new pool

Working with serverPool
* **Enable & Access serverPool:** Server -> Services tab -> enable DHCP
* serverPool is the default pool and can't be removed. It can be used for a VLAN (in this case it was used for VLAN 1 Management)


Assigning ip helper addresses
* Go on the switch/router CLI
* `enable` -> `config terminal` -> `interface vlan 100` -> `ip helper-address 10.34.1.1`
* This points the router to the DHCP server and must be done for _every_ vlan

Any issues you encountered
* When creating new serverPools, make sure to select 'Add' instead of 'Save' because if not, it will overwrite the pool that is selected. 