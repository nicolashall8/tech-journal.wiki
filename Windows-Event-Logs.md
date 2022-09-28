
Event logs leave a trail of clues that help system administrators or anyone investigating, determine an issue


## SIEM - Security Information and Event Management
* Threat detection
* Security monitoring
* Incident response
* Log collection
* Alerts
* Security incident detection
* Threat response workflow
* Example: creating cases that multiple users can work on and contribute to. Also documents investigation processes.


A SIEM allows you to see event logs from all endpoints into one centralized location. SIEMs like Elastic have a built in query language to look for specific logs on multiple endpoints at once. 


Linux uses syslog


MacOS uses Console to view event logs
System reports and user reports


Windows Event Logs are typically stored in .XML instead of .TXT. 


They Are translated into XML files by Windows API


XML : Extensible Markup Language
	Files that are both human-readable and machine-readable


.evt and .evtx extensions are for windows event log files 
	Stored in proprietary binary format


Default location: C:\Windows\System32\winevt\Logs

Access logs using:
Event viewer
Wevutil.exe
Get-winevent (Powershell cmdlet)


5 event types (from microsoft website)

4 Event logs





Important Questions to think about

* How long is it appropriate to keep logs?

* How often is it safe to overwrite logs?



Like Process IDs, Event IDs are not unique


You can view event logs of another computer from the Actions panel on the Event Viewer (Local) menu screen


## Wevtutil.exe 
the wevtutil.exe tool "enables you to retrieve information about event logs and publishers

Wevtutil.exe /? 
This is a help menu that gives info about each command option


Example: 
wevtutil qe Application /c:3 /rd:true /f:text 
c=count
rd=reverse direction
f=format 
Application is the event log category


Find out how many log names are on this machine
Wintutil el | Measure-Object
el = list all log names
Measure-Object = powershell cmdlet that counts results

What option do you use to provide a path to a logfile?
/lf:true
lf=logfile
true=full path to logfile


## Get-WinEvent PowerShell CMDLet

Filter event logs example:
* Get-WinEvent -LogName Application | Where-Object { $_.ProviderName -Match 'WLMS' }
* Using -filterhashtable cmdlet is more efficient than Where-object


* Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-PowerShell/Operational'; ID=4104} | Select-Object -Property Message | Select-String -Pattern 'SecureString'

Good example of fetching a log without sifting through event viewer GUI ^^^

## More Examples!

* Get-WinEvent -Listlog *
* Lists all event log names 

* Get-WinEvent -ListProvider *PowerShell*
* Lists all logs with the provider name PowerShell

* (Get-WinEvent -ListProvider Microsoft-Windows-PowerShell).Events | Format-Table Id, Description
* Lists Microsoft-Windows-PowerShell event logs, sorts the output into a table format only showing ID and Description
* You can pipe the Measure-Object cmdlet to the end of this to find out how many event IDs there are


## XPath Queries

* Below is an example XPath query along with its explanation:


* XPath queries start with * or Event

* In event viewer (GUI), you can view event logs using the middle panel and the XML View button in the Details tab



* Get-WinEvent -LogName Application -FilterXPath '*/System/Provider[@Name="WLMS]'
* Filters application event logs based on the Provider Name WLMS

* Example of two queries, one command
* Get-WinEvent -LogName Application -FilterXPath '*/System/EventID=101 and */System/Provider[@Name="WLMS"]'
* Filters application event logs based on event ID and provider name


* XPath query commands can be built out with the help of the XML details view in Event Viewer (GUI)

* For example, in the next command we will query for TargetUserName

* Using Get-WinEvent and XPath, what is the query to find WLMS events with a System Time of 2020-12-15T01:09:08.940277500Z?
* Get-WinEvent -LogName Application -FilterXPath '*/System/Provider[@Name=”WLMS”] and */System/TimeCreated[@SystemTime="2020–12–15T01:09:08.940277500Z"]'

* Using Get-WinEvent and XPath, what is the query to find a user named Sam with an Logon Event ID of 4720?
* Get-WinEvent -LogName Security -FilterXPath '*/EventData/Data[@Name="TargetUserName"]="Sam" and */System/EventID=4720'

 
## Event IDs


* **Windows Logging Cheat Sheet:**


https://static1.squarespace.com/static/552092d5e4b0661088167e5c/t/580595db9f745688bc7477f6/1476761074992/Windows+Logging+Cheat+Sheet_ver_Oct_2016.pdf 


* How to spot the adversary with Windows Event Logging
* Resource from the NSA


https://apps.nsa.gov/iaarchive/library/reports/spotting-the-adversary-with-windows-event-log-monitoring.cfm 


* Event logs are collected when local firewall is turned from on to off
* Event logs are also collected when local firewall rules are changed

Each of these resources gives specific Event IDs with what they mean


For example, when firewall rules are deleted, that = event ID 2006 and/or 2033


* Use the MITRE ATT&CK framework to decide what attacks to monitor and hunt for


https://attack.mitre.org/ 


* Securing Active Directory. Based on Event IDs to look for!


https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor 


* Some events are not enabled to log by default. For example, you need to enable PowerShell logging using group policy or registry editor
* You can also enabled Audit Process Creation - event ID 4688
* Executing commands via command line will generate event logs



## Putting Theory into Practice (Event Log Lab)


Using merged.evtx to analyze and answer questions


Scenario 1 (Questions 1 & 2): The server admins have made numerous complaints to Management regarding PowerShell being blocked in the environment. Management finally approved the usage of PowerShell within the environment. Visibility is now needed to ensure there are no gaps in coverage. You researched this topic: what logs to look at, what event IDs to monitor, etc. You enabled PowerShell logging on a test machine and had a colleague execute various commands. 

Pictures with answers are stored in C:\Users\nicoh\Documents\TryHackMe\Windows Event Logs\ for every question!



Scenario 2 (Questions 3 & 4): The Security Team is using Event Logs more. They want to ensure they can monitor if event logs are cleared. You assigned a colleague to execute this action.





* Cool walkthrough for detecting malicious powershell malware Emotet using Event Log Viewer


https://miriamxyra.com/2018/09/07/detecting-emotet-using-windows-event-logs/ 


## XPath query command using a saved Event Log file:

* Get-WinEvent -Path C:\Users\Administrator\Desktop\merged.evtx -FilterXPath ‘*/System/EventID=4104’


Scenario 3 (Questions 5, 6 & 7): The threat intel team shared its research on Emotet. They advised searching for event ID 4104 and the text "ScriptBlockText" within the EventData element. Find the encoded PowerShell payload. 
Scenario 4 (Questions 8 & 9): A report came in that an intern was suspected of running unusual commands on her machine, such as enumerating members of the Administrators group. A senior analyst suggested searching for "C:\Windows\System32\net1.exe". Confirm the suspicion.   


* Great PowerShell x Blue Team resource from Microsoft


https://devblogs.microsoft.com/powershell/powershell-the-blue-team/ 



Final Thoughts and Tips for XPath Queries
* Use the XML View in Event Viewer to create your XPath queries!
* This will tell you what categories and variable names that you need to search for!