## Information Sharing and Analysis Centers


## Indicators of Compromise (IOC)


## Advanced Persistent Threat (APT)


* Long-term oriented attacks that tend to use common tactics (phishing, social engineering) to gain a foothold on the target system and/or network
* Can be one or multiple group of threat actors
* Can be a nation state sponsored group

## Tactics, Techniques, and Procedures (TTP)

## Threat Intelligence (TI)

## Cyber Threat Intelligence (CTI)

* Data needs context for it to turn into information. This can then be threat intelligence.


APT Sources


* https://docs.google.com/spreadsheets/u/1/d/1H9_xaxQHpWaa4O_Son4Gx0YOIzlcBWMsdvePFX68EKU/pubhtml 

* https://www.mandiant.com/resources/insights/apt-groups 


Three Types of TI
1. Strategic
2. Tactical
3. Operational


## ISACs
* Delivers threat and mitigation information to asset owners and operators
* Community driven or vendor specific
* Member ISACs: https://www.nationalisacs.org/member-isacs-3 
* Blue Team ISACs
* [US-CERT](https://us-cert.cisa.gov/)
* [AlienVault OTX](https://otx.alienvault.com/)
* [ThreatConnect](https://threatconnect.com/)
* [MISP](https://www.misp-project.org/)
 


## Threat Connect (an ISAC)
* Info and new developments within cybersecurity
* Tactical TI
* Has a TI dashboard
* Dashboard contains:
* Top sources by observation
* Latest TI
* Latest TI
* Top sources by false positives
* Top tags
* Indicator breakdown
* Type of threat (email, URL, File)
* You can create custom dashboards to provide info that you’re interested in
*  
* Important to use multiple ISACs to diversify the sources
* 	Ex: using both Threat Connect and IOCs from Alien Vault OTX
 
 
## Created an Alien Vault OTX Account:
https://otx.alienvault.com/pulse/62f1e467a68ae0c7b58093fc/related 

 
* Dashboard provides “pulses” which are provided by community sources that contain possible threats. Pulses are not always legit.
* You can scan endpoints for specific pulses
* Pulses can consist of description, tags, indicator types (file hash, yara, IP, domain) and threat infrastructure (country of origin)
* Pulse Example
* Xanthe Docker aware miner
* Caught by Cisco’s honeypot which was detecting docker-related threats
* Crypto mining botnet
* Chinese origin
* You can click on the details of the malicious indicator files
* You can see callbacks from a malicious IP from Hong Kong
* ATT&CK IDs:
* T1574 - Hijack Execution Flow, T1562 - Impair Defenses, T1547 - Boot or Logon Autostart Execution, T1059 - Command and Scripting Interpreter, T1083 - File and Directory Discovery, T1105 - Ingress Tool Transfer, T1102 - Web Service, T1057 - Process Discovery, T1018 - Remote System Discovery, T1525 - Implant Internal Image, T1014 - Rootkit, T1053 - Scheduled Task/Job, T1089 - Disabling Security Tools, T1133 - External Remote Services, T1139 - Bash History, T1184 - SSH Hijacking, T1190 - Exploit Public-Facing Application, T1496 - Resource Hijacking
* Find pulses based on malware
* There is a malware process visualizer
* Find pulses based on specific adversaries
* Malware from specific APT groups
* Find pulses based on industry
* Malware that will target specific industries
 
 
## Creating IOCs Manually
* Tools that help create IOCs
* Strings
* Winmd5free
* Mandiant IOC Editor
* Tools like Mandiant Redline automate this process as well
*  
* Open WinMD5 to gather the MD5 file hash of the malware sample
* Using Cerber sample in C:\Users\Jon\Documents\Practice\Practice 1\
* Right-click and view properties of the sample to get info such as name, size, date created
*  
*  
* Gathering Indicators from Cerber Sample
* Application .exe
* Description: cerber
* Size: 604 KB
* Size on disk: 608 KB
* Created: 11/12/20 10:50 AM
* Modified: 5/23/17
* Accessed: 11/12/20 10:50 AM

* Run strings on the sample to identify if there are unique strings we can use in the IOC. Put output into a text file.

* Looking for human-readable strings like IPs, BTC addresses, function names, etc.

* Strings.exe C:\Users\Jon\Documents\Practice\Practice 1\cerber.exe -accepteula > output.txt


## When analyzing a malicious file sample:
* Name of the file
* Size of the file in bytes
* Size of the file on disk in bytes
* What is the difference between size and size on disk?
* Hash of the file (MD5 for example)
* Use tool like WinMD5
* Then create an IOC using Mandiant’s IOCe tool


## Zero Logon Vulnerability

* Proof of concept educational walkthrough
* On September 14, Secura released a whitepaper for CVE-2020-1472, that allowed an attacker to go from Zero to Domain Admin in approximately one minute.
* Abuses MS-NRPC (Microsoft NetLogon Remote Protocol)
* Important component of Active Directory that handles authentication between domain users and machines
* Microsoft used poor implementation of cryptography
* used AES-CFB8 for computenetlogoncredential function
* Hard coded string instead of randomized
* Allowed attackers to take advantage of hard coded string
* Machine accounts work differently than user accounts
* Machine accounts use 64+ character passwords and are harder to break into
* Theyre not supposed to be accessed by end users normally
* Password dumping tools like mimikatz or secretsdump.py are used
* Mimikatz exists on the host machine and secretsdump.py exists on network
* Kill Chain:
* Use zero logon to bypass auth on domain controllers machine account -> run mimikatz or secretdump.py to dump credentials -> Crack / Pass domain admin hashes



* _**Zerologon manipulates the message’s string so that the machine account password is set to empty**_


## Proof of Concept (PoC)

Install Impacket

Information required to change a password over RDP
 NTSTATUS NetrServerPasswordSet2(
   [in, unique, string] LOGONSRV_HANDLE PrimaryName,
   [in, string] wchar_t* AccountName,
   [in] NETLOGON_SECURE_CHANNEL_TYPE SecureChannelType,
   [in, string] wchar_t* ComputerName,
   [in] PNETLOGON_AUTHENTICATOR Authenticator,
   [in] PNL_TRUST_PASSWORD ClearNewPassword
 );


“The Netlogon Password consists of 512 bytes of random padding (minus the length of the password, so junk+password) with the last four bytes indicting the length of the password, totaling 516 bytes. 
For the simplicity of this room, we can simply supply 516 bytes of all 00 to make a null password. Eventually, we can work towards creating our own custom password, but once again, for simplicity, we're setting it to a null value now.”



Understanding NetrPasswordSet2: https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-nrpc/14b020a8-0bcf-4af5-ab72-cc92bc6b1d81 


Lab

* NetBIOS name of the DC: DC01

* NetBIOS domain name of the network: hololive

* Domain that you are attacking: hololive.local0

## OpenVAS

* App that scans endpoints and web apps to detect security vulnerabilities 
* Network Vulnerability Tests (NVTs)
* GreenBone Vulnerability Management (GVM)

* The Vulnerability/Information Feed is made up of NVT, SCAP CERT, User Data, and Community Feed
* The Back-End is made up of OSP, OpenVAS, and Targets
* This is what is conducting the vulnerability scanning and processes data
* Greenbone Vulnerability Manager is the middle man between scanners and front-end user interface
* The Front-End is made up of GSA and Web user interfaces
* Web interfaces built off of the Greenbone Security Assistant 
* https://community.greenbone.net/t/about-gvm-10-architecture/1231

## Setup OpenVAS
1. apt install docker.io
2. docker run -d -p 443:443 --name openvas mikesplain/openvas
3. Docker container ls 
4. Docker start openvas
5. Docker stop openvas



## Start a new Scan: 

* Scans > Tasks > Task Wizard

* Put in the IP to scan, in this case use loopback 127.0.0.1

* In the Scans tab, there are also tabs for Results and Reports. This shows the vulnerabilities that the scan found. You can view this as the scan is in progress. 

* Create new task for the target machine

* Click the star in the top left > New Task > Fill in details like name and target IP/port > click the star to create a new target 

* DVWA target machine: 10.10.123.5
* This was generated from TryHackMe and I connected my Kali Lab VM to the openvpn server it was on to scan it.


## Report Analysis

Downloaded OpenVAS reports from TryHackMe and analyzed the results

More info on OpenVAS: https://docs.greenbone.net/