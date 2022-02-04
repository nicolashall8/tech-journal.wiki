* Improved portscanner script: https://github.com/nicolashall8/tech-journal/blob/master/SEC335/portscanner.sh
* You need to specify the two files (target IPs and target TCP ports) when running the script
* `bash portscanner.sh targetips.txt tcpports.txt`

## NMAP Flags and Syntax
* -p :  specifies port
* -sV : gives version information about open ports
* --traceroute : gives traffic route information about the host being scanned
* -n : ping scan, disables the port scan
* -Pn : treats every hose as if its online
* -O : OS detection
* -A : OS detection, version detection, script scanning, traceroute
* To scan specific ports do: `-p 80, 443, 3389`
* To scan a range of ports do: `-p 1-6000`

## NMAP Commands
* Note: port flag is optional
* Single port NMAP scan: `sudo nmap IPHERE -p PORTNUMBER`
* NMAP scan for every online host: `sudo nmap -Pn IPHERE -p PORTNUMBER`
* NMAP scan a range of ports: `sudo nmap IPHERE -p FIRSTPORT-LASTPORT`
* NMAP scan with version info: `sudo nmap -sV IPHERE -p PORTNUMBER`
* OS, version, traceroute NMAP scan: `sudo nmap -A IPHERE -p PORTNUMBER`

