### AD & Powershell

* Create Organizational Unit (OU): `New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=nicolas,DC=local"`
* Move Objects to OU: `Move-ADObject -Identity "CN=Nicolas Hall,CN=Users,DC=nicolas,DC=local" -TargetPath "OU=Software Deploy,DC=nicolas,DC=local"`
