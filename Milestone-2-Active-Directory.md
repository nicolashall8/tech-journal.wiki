# Chronological Journal


## 2/1/23


* Downloaded Windows Enterprise & Windows Server 2019 ISOs from local file server (http://192.168.3.120:8000)
* Uploaded ISOs to my ESXi datastore


### Windows Server Base Image Setup
* Created new virtual machine in ESXi using the Windows Server 2019 ISO and default specs
* OS: `Windows Server 2019 GUI`
* After installation screen, `CTRL SHIFT F3` to enter Audit Mode (bypasses setting administrator password requirement and eliminates some OS pollution for the base image)
* Audit mode comes with the sysprep tool
* Used `sconfig` to modify important settings
* Changed windows updates to Manual
* Updated time zone in date & time settings
* Installed Windows updates
* Mounted the VMWare tools installer through the ESXi interface and installed it on the OS
* Windows prep PowerShell script: `https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1` 
* Downloaded script to the server: `wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -OutFile windows-prep.ps1`
* You may need to uncomment certain lines in the script before running it
* Unblock the script: `Unblock-file windows-prep.ps1`
* Modify execution policy: `Set-executionpolicy unrestricted`
* Run the script: `.\windows-prep.ps1`
* Sysprep error will pop up, this is solved by rebooting the server
* Run sysprep using unattend file: `C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml`
* Make sure to set a strong password for the `deployer` account that will be embedded in the base image
* From the ESXi interface, take a snapshot of the sysprep'd Windows Server called `Base`


### 

