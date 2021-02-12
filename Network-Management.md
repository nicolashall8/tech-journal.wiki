# SNMP

* Enable SNMP on pfsense: services -> SNMP -> configure settings -> restart
* Install SNMP client: `sudo yum install net-snmp-utils`
* Show SNMP values from fw01: `snmpwalk -Os -c SYS265 -v2c fw01-nicolas system`
* Install SNMP server: `sudo yum install net-snmp-utils net-snmp`
* SNMP config file is in /etc/snmp/snmp.conf
**Enable, start, restart and status of SNMPD service:**
* systemctl enable/start/restart/status snmpd
* Allow port 161: `firewall-cmd --zone=public --permanent --add-port=161/udp`

***

**Install SNMP on AD01**
* Server Manager -> Add features -> SNMP

***
**Enable Remote Computer Management**
* `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`
* Remote Computer Management - allows you to change the SNMP Service Security Properties

**Capture SNMP Packets**
* `tcpdump -i ens192 port 161 -c10 -AAA`