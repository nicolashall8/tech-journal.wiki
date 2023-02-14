# Chronological Documentation

## Setting up Enterprise root CA in AD using PowerShell
* `Install-WindowsFeature ADCS-Cert-Authority`
* `Install-AdcsCertificationAuthority -CAType EnterpriseRootCA -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 5 -CACommonName nicolas-DC1-CA`
  * Referenced [this resource](https://www.onkelx.nl/2017/07/28/install-and-configure-active-directory-certificate-authority-using-powershell/)
* Setup LDAPS on port 636
  * LDAPS should be running by default after setting up the certificate authority services
  * `netstat -ano | findstr 636`

    ![ldap_listening](https://user-images.githubusercontent.com/71106483/218875407-90c4b94f-0f6e-48a5-a017-eaf0b6a38bef.PNG)
  * You can also use ldp.exe and connect to dc1.nicolashall.local to test

## vCenter AD Integration
* Join domain
  * On vCenter web interface: Administration > Single Sign On > Configuration > Identity Provider > Join Active Directory Domain
  * Put in domain name and domain admin credentials to join
  * Gracefully reboot the vcenter node to finish domain joining changes
    
    ![shutdown-or-reboot-vcenter](https://user-images.githubusercontent.com/71106483/218876110-56773840-eead-4c41-a4ed-2cf487e45bc0.PNG)

  * After vCenter reboots, you can check back in the same location to see if the domain join was successful

    ![vcenter-domain-joined](https://user-images.githubusercontent.com/71106483/218876145-62e844d4-efb1-4cfb-a97c-50dfedb548a9.PNG)

* In AD, create three new Organizational Units (OUs)
    
  ![3-new-OUs](https://user-images.githubusercontent.com/71106483/218876430-d8ed5cfd-f63d-4a04-9979-9ce330c4e7a5.PNG)

* Create vcenterldap service account in AD

  ![vcenterldap-service-account](https://user-images.githubusercontent.com/71106483/218876585-1253005b-68e4-4b13-a57f-91eab3212073.PNG)

* Create vcenter-admins security group within the Accounts OU
  
![vcenter-admins-group](https://user-images.githubusercontent.com/71106483/218876751-f97c148a-25d8-4928-84d3-989a98dcc7f5.PNG)

  * Add domain user (nicolas-adm) into the vcenter-admins group
    
* Configure vCenter + AD Single Sign On (SSO) 
  * Obtain certificate from DC1 from Xubuntu-WAN
  * `openssl s_client -connect dc1.nicolashall.local:636 -showcerts`
  * Copy the contents of the cert to a .crt file

  * On vCenter web interface: Administration > Single Sign On > Configuration > Add Identity Source
    
    ![configure-domain-sso-vcenter](https://user-images.githubusercontent.com/71106483/218877334-a3e708e9-3f41-4560-9e02-bf59f7aee04f.PNG)

  * On vCenter web interface: Users and Groups > Groups > Check the box for Administrators > Select Edit > Add vcenter-admins group from nicolashall.local domain 

    ![add-vcenter-admins-group-sso](https://user-images.githubusercontent.com/71106483/218877511-443e331b-3317-464f-94ea-5afb19bc3616.PNG)

  * Logout of vCenter and log back in with domain user credentials to test SSO

    ![sso-complete](https://user-images.githubusercontent.com/71106483/218877623-820a1291-d6ac-41f7-ab44-ceca83102969.PNG)

## Milestone 4.2: PowerShell, PowerCLI, and Linked Clones

* On Xubuntu-WAN, install dependencies for Ansible and PowerCLI
  * Used [this source](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies)
* Connect to vCenter using powerCLI
  * `$vcenter = “vcenter.nicolashall.local”`
  * `Connect-VIServer -Server $vcenter`
  * Test if connected: `Get-VM`
* Create linked clone with PowerCLI 
  * `$vm = Get-VM -Name super20-dc1`
  * `$snapshot = Get-Snapshot -VM $vm -Name "Base"`
  * `Get-VMHost`
  * `$vmhost = Get-VMHost -Name "192.168.7.30"`  
  * `Get-DataStore`
  * `$ds = Get-DataStore -Name "datastore1-super20"`
  * `$linkedClone = "{0}.linked" -f $vm.name`
  * `$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -DataStore $ds`
  * `$newvm = New-VM -Name "server.2019.gui.base" -VM $linkedvm -VMHost $vmhost -DataStore $ds`
  * `$linkedvm | Remove-VM`
  * This removes the super20-dc1.linked VM that was running in Get-VM. Be careful when removing VMs!

* Create a script that automates the PowerCLI commands shown above
  * [cloner.ps1](https://github.com/nicolashall8/tech-journal/blob/master/SYS480/cloner.ps1)

* In vCenter, I created two folders to organize production and base VMs
  * PROD
  * BASEVM
    
* Prepared an Ubuntu Server for a base snapshot capture
  * Used this resource: https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/


