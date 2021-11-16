* NOTE: Anything in `()` must be substituted with a value
 
### Creating and Managing Access Lists
* Standard Access Lists: `ip access-list standard (name)`
* Extended Access Lists: `ip access-list extended (name)`
* Delete Standard Access List: `no ip access-list standard (name)`
* Delete Extended Access List: `no ip access-list extended (name)`

### Setting Permit/Deny Rules for Standard ACLs
* Make sure you're in the ACL config mode. Example: `Router(config-std-nacl)#` Get here just by typing the same command to create the list. 
* `permit (IP address) (Wildcard Mask)`
* `deny (IP address) (Wildcard Mask)`
* By default there is a deny all rule set. You can use `permit any` (for standard ACL) 

### Setting Permit/Deny Rules for Extended ACLs
* `permit (protocol) (source IP) (wildcard mask) (destination IP) (wildcard mask) [port]`
* `deny (protocol) (source IP) (wildcard mask) (destination IP) (wildcard mask) [port]`
* The following commands are used when there are specified hosts
* `permit (protocol) host (source IP) host (destination IP) [port]`
* `deny (protocol) host (source IP) (destination IP) (wildcard mask) [port]`
* By default there is a deny all rule set. You can use `permit any any` (for extended ACL) 


### Apply ACLs to an interface
* `int (interface name)` > `ip access-group (name of ACL) (in or out)`
* In or out is important and should be determined based on the way packets are moving, think about if they are moving in or out of the interface. 


