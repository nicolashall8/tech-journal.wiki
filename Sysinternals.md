
* 70+ Windows-based tools that fall under the following categories:
* File and Disk Utilities
* Networking Utilities
* Process Utilities
* Security Utilities
* System Information
* Miscellaneous
* Used both by blue team and red team
 

Download individual Sysinternal tools here: https://docs.microsoft.com/en-us/sysinternals/downloads/ 
	https://live.sysinternals.com/ 
	You can also download the entire Sysinternals suite
	PowerShell download: Download-SysInternalsTools C:\Tools\Sysint
 

### Sysdm.cpl 
Can call this in CMD
Shows system properties and can show environment variables
In Environment Variables > System Variables > Path 
You can change path to sysinternals suite folder location
This allows sysinternals to be executed from any location


Sysinternals Live - allows you to execute sysinternals tools directly from the Web
* First install the WebDAV client. This must be running for sysinternals live to work.
* In PowerShell
* Get-service webclient
* Start-service webclient
* Network Discovery also needs to be enabled
* Control.exe /name Microsoft.NetworkAndSharingCenter
* Enable Network Discovery on network(s) by going into advanced options
* Install WebDAV
* Install-WindowsFeature WebDAV-Redirector -Restart
* Verify Installation: Get-WindowsFeature WebDAV-Redirector | Format-Table -Autosize
* In CMD, live.sysinternals.com/<toolname> or  \\live.sysinternals.com\tools\<toolname>
* Or you can run using mapped drive
* Net use * \\live.sysinternals.com\tools\
* Website will now be browsable on local machine


"Sigcheck is a command-line utility that shows file version number, timestamp information, and digital signature details, including certificate chains. It also includes an option to check a file’s status on VirusTotal, a site that performs automated file scanning against over 40 antivirus engines, and an option to upload a file for scanning." (official definition)


Location for all process executables is in C:\Windows\System32 except for explorer.exe which is in C:\Windows
Check for unsigned files in C:\Windows\System32 using sigcheck 
Sigcheck -u -e C:\Windows\System32
-u VirtusTotal check
Scan executable images


### Streams
"The NTFS file system provides applications the ability to create alternate data streams of information. By default, all data is stored in a file's main unnamed data stream, but by using the syntax 'file:stream', you are able to read and write to alternates." (official definition)


* Malware writers have used ADS to hide data in a target machine
* Not all uses of ADS are malicious


When you download a file from the internet, there are identifiers written to ADS to identify that the file was downloaded from the internet
Check if SysinternalsSuite.zip was downloaded from internet
Streams C:\Users\Administrator\Desktop\SysinternalsSuite.zip -accepteula
Results show zone identifier = $DATA


**SDelete** - delete one or more files and/or directories, cleanse free space from logical disk
**SDelete** has been used by adversaries and is associated with MITRE techniques [T1485](https://attack.mitre.org/techniques/T1485/) (Data Destruction) and [T1070.004](https://attack.mitre.org/techniques/T1070/004/) (Indicator Removal on Host: File Deletion). It's MITRE ID [S0195](https://attack.mitre.org/software/S0195/).


## TCPView

"TCPView is a Windows program that will show you detailed listings of all TCP and UDP endpoints on your system, including the local and remote addresses and state of TCP connections. On Windows Server 2008, Vista, and XP, TCPView also reports the name of the process that owns the endpoint. TCPView provides a more informative and conveniently presented subset of the Netstat program that ships with Windows. The TCPView download includes Tcpvcon, a command-line version with the same functionality." (official definition)


Windows has a built-in tool that has same functions called Resource Monitor
Call in CMD: resmon
Open TCP View in CMD: tcpview -accepteula


Using WHOIS tools, what is the ISP/Organization for the remote address in the screenshots above?

* Looked up IP on Google and saw it was from Microsoft Corporation
* This technique can be used to verify that outbound TCP connections / remote addresses are legit


## Process Utilities

**Autoruns** - shows you which programs are configured to run on boot up
Detects malicious processes trying to maintain persistence on the system

**Procdump** - CMD line utility that creates crash dump log files whenever there is a CPU usage spike
Helps security analyst or sysadmin determine if there is a malicious program or process causing a spike in CPU util

**Process Explorer** - Lets you see and analyze all running processes. You can click on processes to see details such as outbound connections that are made and file paths


### Process Monitor

* This would be cool to play around with
* Shows real time file, registry, and process/thread activity on the system


### PSExec

* Telnet alternative that lets you execute processes on other systems
* Don't need to install software or agent on the client machine


### Sysmon
* Windows system service and device driver
* Remains even when system reboots
* Logs activity to Windows Event logs
* Logs process creation, network connections, file modification
* Generates Windows Event Collection or SIEM agents



Sysmon has its own TryHackMe room to learn more:
https://tryhackme.com/room/sysmon 




Other Windows security tools: 
https://docs.microsoft.com/en-us/sysinternals/downloads/security-utilities 



## WinObj

* 32 bit
* Uses Windows NT API
* Provided by NTDLL.DLL
* View info based on sessions
* Session 0 is the OS session
* Session 1 is the User session
* Winobj -accepteula in CMD prompt
* Can view things like KnownDLLs, Drivers, KernelObjects, ObjectTypes
* Winobj can be used with tools like Process Explorer to verify which Windows sessions are launching NT processes for example




## BgInfo
* Displays useful info about the Windows PC on the desktop background
* Things such as IP address, boot time, OS version, username, MAC Address, network speed, hostname, dns server, etc.
* This process is typically launched when someone RDPs into a Windows PC or server. Giving them info about the machine. 


## RegJump
* Allows you to quickly jump to the path you desire in Registry Editor
* Example: regjump HKLM\System\CurrentControlSet\Services\WebClient
* This will launch Registry Editor with that path already pulled up
* Saves a lot of time by not having to click through each and every folder


## Strings
* Scans files for UNICODE or ASCII strings
* Useful if you have a malicious file sample and want to find human readable text within it. Finding human readable text in a malware file can lead you to bitcoin wallet IDs or IP address of the outbound connection for example
* Syntax Example: strings .\ZoomIt.exe | findstr /i zoom*



**Real-world scenario using Sysinternals:**
* As a security engineer, I had to work with vendors to troubleshoot why an agent wasn't responding on an endpoint—the tools used were ProcExp, ProcMon, and ProcDump.
* ProcExp = to inspect the agent process, its properties, and associated threads and handles.
* ProcMon = to investigate if there were any indicators on why the agent was not operating as it should.
* ProcDump = to create a dump of the agent process to send to the vendor for further analysis.