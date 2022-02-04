* Improved portscanner script: https://github.com/nicolashall8/tech-journal/blob/master/SEC335/portscanner.sh
* You need to specify the two files (target IPs and target TCP ports) when running the script
* `bash portscanner.sh targetips.txt tcpports.txt`
* Single port NMAP scan: `sudo nmap IPHERE -p PORTNUMBER`
* NMAP scan with limited discovery: `sudo nmap -Pn IPHERE -p PORTNUMBER`

