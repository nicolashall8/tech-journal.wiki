# Milestone 7.1: Create Rocky 9.1 Base VM
Downloaded rocky ISO from local web server: http://192.168.3.120:8000


Uploaded the rocky ISO to my datastore on vCenter

![image](https://user-images.githubusercontent.com/71106483/227110535-0faa39f6-c2c5-4f34-b149-83e118812e71.png)


* Created new Rocky 9.1 VM with default specs
  * I changed storage configuration to thin provision
* Set a root password
* Created a base user called `rock`
* Set a base password for `rock`
* Minimal installation

![image](https://user-images.githubusercontent.com/71106483/227110945-1f3b4e7b-dd78-4de6-a0f3-035076d5e59a.png)

![image](https://user-images.githubusercontent.com/71106483/227111046-82edc3a4-66c1-4468-b158-862f82bfdb69.png)

## Prepare Rocky 9.1 VM for Base Snapshot Capture
* Updated packages: `sudo yum update`
* Downloaded a sysprep script: `Curl https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh -o rhel-sealer.sh`
* `chmod +x rhel-sealer.sh`
* `sudo ./rhel-sealer.sh`
* VM will poweroff when the script is successfully ran
* Disconnect the ISO before base snapshot
* In vCenter web interface, take a snapshot called "Base"
* Create linked clone called `rocky9.1.base`

![image](https://user-images.githubusercontent.com/71106483/227111656-fea5ce4e-346d-4364-91e0-d4c78b374487.png)

# Milestone 7.2: DHCP Services on Blue1-FW using Ansible and Static Route on 480-FW

Created a new static route: `set protocols static route 10.0.5.0/24 next-hop 10.0.17.200`


Now there are two static routes in the current configuration for 480-fw

![static-route](https://user-images.githubusercontent.com/71106483/227111826-77ae4f7b-762b-4743-9f1f-a7ae3ae0ead9.PNG)


Documentation for deploying VyOS configurations to blue1-fw can be found here: https://cyber-hall.gitbook.io/tech-journal/labs-and-projects/advanced-systems-administration-and-it-infrastructure/automation-with-ansible


## Create Three Rocky Linked Clones, Change Network, and Show DHCP Proof


Used my CreateLinkedClone module to create three new rocky VMs: `rocky-1`, `rocky-2`, `rocky-3`

![CreateThreeRockyLinkedClones](https://user-images.githubusercontent.com/71106483/227112468-37cf4f02-5d11-44cb-aa72-c278074c2966.PNG)


Added the StartVM and Set-Network modules to my driver script to change the network for rocky-1, 2, and 3. 

![480driver-file-setnetworkadapters-and-poweron-vms](https://user-images.githubusercontent.com/71106483/227112607-c9349b08-53a7-46c7-9baa-567b9d25fd26.PNG)

![SetNetworkAdaptersRocky1-3](https://user-images.githubusercontent.com/71106483/227112844-ead5afaa-0860-4e9d-b46d-913ddeb87da5.PNG)

![rocky1-powered-on](https://user-images.githubusercontent.com/71106483/227112866-adcd53a4-7f01-4f60-908a-a421dee0f86f.PNG)

![rocky2-powered-on](https://user-images.githubusercontent.com/71106483/227112877-5ca0fa0c-cb9b-450a-9931-bffd01f5d45f.PNG)

![rocky3-powered-on](https://user-images.githubusercontent.com/71106483/227112886-feab2363-3f13-4c06-a7e2-97e5f4eaab0d.PNG)


Used the Get-IP module to verify the IP address of each rocky VM after powering them on

![480driver-file-GetIP-rocky-vms](https://user-images.githubusercontent.com/71106483/227112906-f72e7b79-a302-4b03-a6fd-477a113c6cf2.PNG)


You can see that each rocky VM has an IP address within the DHCP pool that was configured on blue1-fw

![rocky-vms-getIP](https://user-images.githubusercontent.com/71106483/227112919-139f5a9e-2ab9-4715-938f-5558c0b40dfc.PNG)

# Milestone 7.3: Post Provisioning Rocky 1-3 with Ansible

## Playbook Tasks:
* Add a new .ssh directory if not there already
* Create an authorized_keys file if not there already
* Copy over the public key of the deployer machine to the authorized_keys file
* Create sudoers dropin file
* Create drop in entry in /etc/sudoers.d/480
* Set the hostname
* Add host to /etc/hosts file
* Change network configuration using nmcli
* Power cycle the machines


Run the playbook: `ansible-playbook -i inventories/rocky-linux.yaml --ask-pass rocky-playbook.yml -K`


Playbook: https://github.com/nicolashall8/tech-journal/blob/master/480-DevOps/ansible/rocky-playbook.yml


Inventory File: https://github.com/nicolashall8/tech-journal/blob/master/480-DevOps/ansible/inventories/rocky-linux.yaml


# Milestone 7.4: Post Provisioning Ubuntu 1-2 with Ansible

## Playbook Tasks: `ansible-playbook -i inventories/ubuntu-linux.yaml --ask-pass ubuntu-playbook.yml -K`
* * Add a new .ssh directory if not there already
* Create an authorized_keys file if not there already
* Copy over the public key of the deployer machine to the authorized_keys file
* Create sudoers dropin file
* Create drop in entry in /etc/sudoers.d/480
* Set the hostname
* Add host to /etc/hosts file
* Change network configuration using a premade netplan template
* Power cycle the machines


Run the playbook: `ansible-playbook -i inventories/ubuntu-linux.yaml --ask-pass ubuntu-playbook.yml -K`


Playbook: https://github.com/nicolashall8/tech-journal/blob/master/480-DevOps/ansible/ubuntu-playbook.yml


Inventory file: https://github.com/nicolashall8/tech-journal/blob/master/480-DevOps/ansible/inventories/ubuntu-linux.yaml


Netplan template: https://github.com/nicolashall8/tech-journal/blob/master/480-DevOps/ansible/files/ubuntu/ubuntu-netplan.j2
