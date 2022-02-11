### Custom Scripts
* Improve the port scanning script from lab 2.1, this time you need to be able to pass through a network prefix, and port. The goal is for it to scan for DNS through .1 to .254 of the network [portscanner2.sh](https://github.com/nicolashall8/tech-journal/blob/master/SEC335/Week%203/portscanner2.sh)
* A script that takes a network prefix and a specific DNS server to perform a DNS lookup. [dns-resolver.sh](https://github.com/nicolashall8/tech-journal/blob/master/SEC335/Week%203/dns-resolver.sh)
### NMAP Commands
* NMAP command that finds DNS servers. The requirements for this script are: skip host discovery, skip host discovery, use a grepable output to send results to dns-servers2.txt, only scan for a single tcp port across 10.0.5.0/24, only report "open" ports, see if you can use a bash 1 or 2 liner to list the unique IP addresses that respond to DNS lookups. `sudo nmap -Pn -R 10.0.5.0-255 -p 53 --open -oG dns-servers2.txt`
* Bash one liner that lists the unique IP address of the DNS file: `cat dns-servers2.txt | grep -B1 'host' | egrep -o "([0-9]{1,3}\.){3}[0-9]{1,3}"`
* NMAP command that lists target DNS servers with the IP next to it: `sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep "local | awk {'print $5","$6'}`
### Zone Transfer
* Find the name servers: `dig @8.8.8.8 +short NS zonetransfer.me`
* Attempt the zone transfer: `dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt` & `dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt`
* Parse the zone transfer file by having the name of the DNS server with the IP next to it: `cat zt.txt | grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' | awk {'print $1","$5'} | grep -v ";"`
