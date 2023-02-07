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


### Domain Controller Setup
* Hostname: `dc1`
* IP Address: `10.0.17.4`
* Subnet Mask: `255.255.255.0`
* Default Gateway: `10.0.17.2`
* DNS: `127.0.0.1`


* **The following commands were used to setup AD services using PowerShell**
* `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`
* `Install-ADDSForest -DomainName “nicolashall.local”`
* `Get-WindowsFeature | where {($_.name -like “DNS”)}`
* `Install-WindowsFeature DNS -IncludeManagementTools`
* `Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “10.0.17.4.in-addr.arpa.dns”`
* `Install-WindowsFeature DHCP -IncludeManagementTools`
* `Netsh dhcp add securitygroups`
* `Restart-service dhcpserver`
* `Add-DHCPServerv4Scope -Name “Workstations” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active`
* `Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain nicolashall.local -DnsServer 10.0.17.4 -Router 10.0.17.2`
* `Add-DhcpServerInDC -DnsName nicolashall.local -IpAddress 10.0.17.4`
* `Add-DnsServerResourceRecordA -Name “vcenter” -ZoneName “nicolashall.local” -AllowUpdateAny -IPv4Address “10.0.17.3”`
* `Add-DnsServerResourceRecordA -Name “super20-480-fw” -ZoneName “nicolashall.local” -AllowUpdateAny -IPv4Address “10.0.17.2”`
* `Add-DnsServerResourceRecordA -Name “super20-xubuntu-wan” -ZoneName “nicolashall.local” -AllowUpdateAny -IPv4Address “10.0.17.3”`
* `Add-DnsServerResourceRecordPtr -Name “3” -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -PtrDomainName “vcenter.nicolashall.local”`
* `Add-DnsServerResourceRecordPtr -Name “100” -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -PtrDomainName “super20-xubuntu-wan.nicolashall.local”`
* `Add-DnsServerResourceRecordPtr -Name “4” -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -PtrDomainName “dc1.nicolashall.local”`
* `Add-DnsServerResourceRecordPtr -Name “2” -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -PtrDomainName “super20-480-fw.nicolashall.local”`


* **Adding a named privileged domain user**
* `New-ADUser -Name Nicolas -SamAccountName “nicolas-adm” -AccountPassword(Read-Host -AsSecureString “Input Password”) -Enabled $true`
* `Add-ADGroupMember -Identity “Domain Admins” -Members nicolas-adm`


* **Enable Remote Desktop**
* `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`
* `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`


