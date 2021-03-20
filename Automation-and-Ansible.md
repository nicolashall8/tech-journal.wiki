### Ansible

* Download Ansible: `sudo apt install ansible sshpass python3-paramiko`
* Check Ansible Version: `ansible --version`
* Directory Structure: ~/ansible/roles
* Inventory.txt: contains group names associated with host machines
* .yml files: located in the /roles directory
* Ping Hosts with Group Tags: `ansible webmin -m ping -i inventory.txt`
* Install Ansible Tools: `ansible-galaxy install` 
* Run Ansible Script: `ansible-playbook -i inventory.txt roles/webmin.yml`

### No Password SSH

* File Content on all systems: `deployer     ALL=(ALL)    NOPASSWD: ALL`
* Copy Key to Other Systems: `ssh-copy-id`
* Decrypt Private Key: `eval $(ssh-agent)`
* Add Time Limit: `ssh-add -t 14400`

### Open SSH on Windows

Installtion:
* `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
* `Start-Service sshd`
* `Set-Service -Name sshd -StartupType 'Automatic'`

Set PowerShell to be Default:
* `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
* `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`


