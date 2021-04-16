### AD & Powershell

* Create Organizational Unit (OU): `New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=nicolas,DC=local"`
* Move Objects to OU: `Move-ADObject -Identity "CN=Nicolas Hall,CN=Users,DC=nicolas,DC=local" -TargetPath "OU=Software Deploy,DC=nicolas,DC=local"`
* Delete an OU: `Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=nicolas,DC=local"`

### Group Policy

* In Software Deploy OU -> Right click and create new GP called Deploy SW -> Right click and go to group policy editor -> Under Software Settings click on Software Installation -> add installer file
* On the client machine, update group policy changes: `gpupdate /force`
* If there are issues with time settings not being synced to the domain controller run: 
1. `w32tm /resync`
2. `net time \\DC /set`
* Access Event Viewer GUI in Server Manager to verify the installation succeeded. 
* Or pull up the logs in powershell: `Get-EventLog (event type) (event ID)`



