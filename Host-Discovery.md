### Bash Oneliners 
* Ping a range of IPs and output the results of up IPs into a file:

`for ip_part in $(seq 2 50); do ping -c 1 -W 1 "10.0.5.$ip_part" | grep "bytes from" | awk '{print $4}' | sed 's/://' | tee -a sweep.txt; done`

* Use fping to ping a range of IPs and output the results of up IPs into a file:

`sudo fping -s -q -g -a 10.0.5.2 10.0.5.50 | awk '{print $1}' > sweep2.txt`

* Do an nmap ping only scan that outputs a list of up IPs to a file

`sudo nmap -n -vv -sn 10.0.5.2-50 | awk '/Up$.{print $2}' > sweep3.txt`

### NMAP

* **-sn** does a ping only scan, disables the port scan
* `sudo nmap -sn IPADDRESS` 
* Remember to run nmap as sudo to make sure results are accurate

### Reflection
* Make sure to refer to journal entries from Scripting and Automation to get a refresh of bash and linux commands
