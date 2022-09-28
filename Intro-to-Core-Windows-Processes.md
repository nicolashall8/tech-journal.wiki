## Task Manager
* Shows running Windows processes, will need to select More Details

* Type - Each process falls into 1 of 3 categories (Apps, Background process, or Windows process).
* Publisher - Think of this column as the name of the author of the program/file.
* PID - This is known as the process identifier number. Windows assigns a unique process identifier each time a program starts. If the same program has multiple processes running, each will have its own unique process identifier (PID).
* Process name - This is the file name of the process. In the above image, the file name for Task Manager is Taskmrg.exe. 
* Command line - The full command used to launch the process. 
* CPU - The amount of CPU (processing power) used by the process.
* Memory - The amount of physical working memory utilized by the process. 


* Looking at processes in Task Manager
* Task Manager > Details
* Right click on a column header and click Select Column
* Image path name and Command line are both good columns to add



* Task Manager doesn’t show Parent-Child process view
* Doesn’t show which processes come before or after certain processes
* Also a parent process can be responsible for spawning one or multiple other processes
* PID = Process ID
* Assigns a value to a specific running process
* Processes aren’t assigned in numerical order. For example, services.exe has a PID of 744 and the processes the spawn from it are svchost.exe and they have PID’s of 868 and 544
* PID’s are assigned at random with the exception of System processes
* Tools like Process Hacker visualizes parent and child processes


## Command-line methods of showing running processes:
* Tasklist
* Get-process
* Ps
* Wmic


## System
The PID for System process is always 4

"The System process (process ID 4) is the home for a special kind of thread that runs only in kernel mode a kernel-mode system thread. System threads have all the attributes and contexts of regular user-mode threads (such as a hardware context, priority, and so on) but are different in that they run only in kernel-mode executing code loaded in system space, whether that is in Ntoskrnl.exe or in any other loaded device driver. In addition, system threads don't have a user process address space and hence must allocate any dynamic storage from operating system memory heaps, such as a paged or nonpaged pool."


What is user mode and kernel mode? https://docs.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/user-mode-and-kernel-mode 


Process Hacker will confirm if processes are legit


### System > smss.exe
Smss.exe - Session Manager Subsystem aka Windows Session Manager
The first user-mode process that is started by the kernel


Smss.exe starts csrss.exe (Windows subsystem) and wininit.exe in Session 0, an isolated Windows session for the operating system, and csrss.exe and winlogon.exe for Session 1, which is the user session. The first child instance creates child instances in new sessions. This is done by smss.exe copying itself into the new session and self-terminating. You can read more about this process here.


What is normal for smss.exe
* Image Path: C:\Windows\System32\
* Parent Process: System (4) 
* Number of instances: one master instance and child instance per session. The child instance exits after session is created
* User Account: Local System
* Start Time: Close to the initial boot time

What would be suspicious
* A different parent process other than System(4)
* Image path is different from C:\Windows\System32
* More than 1 running process. (children self-terminate and exit after each new session)
* User is not SYSTEM
* Unexpected registry entries for Subsystem


What processes does smss.exe start in Session 1?
* Csrss.exe and winlogon.exe


### Csrss.exe
* Responsible for making Windows API available to other processes
* Mapping drive letters
* Windows shutdown process
* PID of the parent process should come before the child process
* Csrss.exe spawns from smss.exe which terminates itself once it’s finished


What is suspicious when looking at a process?
* Image file path other than C:\Windows\System32
* Subtle misspellings in process name to masquerade csrss.exe in plain sight
* User is not SYSTEM


## Windows Initialization Process
* Wininit.exe - responsible for launching  services.exe which is Service Control Manager
* Launches lsass.exe which is Local Security Authority
* Launches lsaiso.exe within Session 0 - critical Windows process that runs in the background with child processes
* Associated with Credential Guard and Key Guard
* Process only appears if Credential Guard is enabled


### Services.exe (Service Control Manage) SCM
* Handle system services by loading, interacting, starting/ending them
* Has a database that can be queried using sc.exe in cmd
* Info stored in Windows Registry in path: HKLM\System\CurrentControlSet\Services


Services.exe is the parent process for:
* Svchost.exe, spoolsv.exe, msmpeng.exe, dllhost.exe


What is normal for services.exe?
* Image path is C:\Windows\System32\services.exe
* Parent process is wininit.exe
* One instance
* User account is local system
* Start time is within seconds of boot time aka Session 0



## Windows Registry
* Database that contains configuration settings for Windows OS
* Can be used by the kernel, device drivers, services, user interfaces, security account manager, etc.
* This can be altered using Windows Registry Editor
* Think of registry as a library database where processes can share and pull info from
* Svchost.exe or Service Host is responsible for hosting and managing Windows services
* Parent process is services.exe
* DLL services are hosted from the svchost.exe process
* DLLs explained below
* DLL paths can be checked using Registry Editor and checking the binary path
* In Process Hacker, right-click the service and select properties to view the DLL service
* In the binary path for rpcss.dll (spawns from svchost) there is a -k parameter which is used to group similar services to the same process. Implemented by Windows OS design to reduce resource consumption.

Since svchost.exe always has multiple running processes on Windows, this process is a target for malicious use
Look out for slight misspellings of this process
Installing and calling a malicious DLL under svchost.exe is also an option
Absence of the -k parameter is also something to look for since this indicates other services are not grouped with it



## DLL - Dynamic Link Library
* Library of code and data that can be used by more than one program at a time
* Code reuse promotes efficient memory usage
* Comdlg32 DLL performs common dialog box functions. Multiple programs can use this DLL for opening up dialog boxes
* Local Security Authority Subsystem Service (LSASS)
* Enforces security policy on the system
* Verifies users logging in, password changes, access tokens, writes windows security log
* Creates security tokens for security account manager (SAM), AD, NETLOGON
* Registry path = HKLM\System\CurrentControlSet\Control\Lsa

* LSASS is another process that is commonly targeted
* Mimikatz is a tool used to dump credentials using a malicious version of LSASS process
* Parent process for LSASS should be wininit.exe


Process Orders
Wininit.exe > services.exe > svchost.exe


## Winlogon.exe 
* is a Windows logon process responsible for the CTL ALT DELETE key combo which prompts users for username and password info
* Handles Secure Attention Sequence (SAS)
* Also loads user profile by loading the user’s NTUSER.DAT into HKCU (Windows Registry)
* Also responsible for lock screen and screensaver
* Spawns from smss.exe which is an important process right after startup / power on
* Winlogon.exe is session 1



## Windows Explorer - explorer.exe
* Gives user access to files and folders, start menu, taskbar
* Registry location: HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\Shell
* Many child processes spawn from explorer.exe
* You can look for outbound TCP/IP connections from this process. Very important when trying to look for malicious activity.
* Parent process is userinit.exe


Other processes to look into are RuntimeBroker.exe and taskhostw.exe
