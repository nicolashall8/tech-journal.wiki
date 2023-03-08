# Milestone 6.1: Get-IP and New-Network PowerShell Modules

* I referenced the [PowerCLI official documentation](https://developer.vmware.com/powercli) when creating some of these custom PowerShell modules
* The code for each PowerShell module demonstrated below can be found in the [code section of this repository](https://github.com/nicolashall8/tech-journal/blob/master/480-DevOps/modules/480-utils/480-utils.psm1)

## Get-IP
* [This community forum](https://communities.vmware.com/t5/VMware-PowerCLI-Discussions/How-do-i-get-MAC-address-and-IP-in-a-format-i-can-use-in-a/td-p/1300060) helped me extract the IP address and MAC address correctly from the VM elements
* Successful Get-IP of xubuntu-wan showing hostname, IP, and MAC address
![image](https://user-images.githubusercontent.com/71106483/223617299-f4cd7de5-ca41-4508-952a-9bd9cf1a9591.png)

## New-VirtualSwitch 
* Creates new vSwitch and new Port Group
* Successful New-VirtualSwitch

![image](https://user-images.githubusercontent.com/71106483/223617664-3518789d-b6c4-4132-8819-dc7682a71ffc.png)


## Start-VM
* Successful Start-VM of vyos.base

![image](https://user-images.githubusercontent.com/71106483/223618030-8828553f-27fd-49e3-92f9-886acdeab0c7.png)

## Stop-VM
* Successful Stop-VM of vyos.base

![image](https://user-images.githubusercontent.com/71106483/223618042-500577c2-5a30-4f1e-aabc-c2479798adf5.png)

## Set-Network
* Show network adapters for vyos.base

![image](https://user-images.githubusercontent.com/71106483/223618284-ba9641d1-6e35-4174-871d-d4fdd09c6571.png)

* Set network adapter 1 to BLUE1-LAN network

![image](https://user-images.githubusercontent.com/71106483/223618442-99c68118-8a3c-42d2-90ef-7501a14a0c3a.png)

## Ansible Ping
* Successful ansible ping before running the vyos config playbook

![ansible-ping](https://user-images.githubusercontent.com/71106483/223616175-cd526776-ffea-49c6-acce-c64af1fc6984.PNG)

## Run Ansible Playbook for VyOS Config

* `ansible-playbook -i inventories/blue1-fw-vars.txt --user vyos --ask-pass vyos-config.yml`

