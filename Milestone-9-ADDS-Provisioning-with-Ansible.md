# Objectives:
* Change Administrator password
* Set hostname to `dc-blue1`
* Install ADDS
* Create `BLUE1` domain
* Add Deployer to privileged domain groups
* Create basic OU structure


# Playbook
* Prompt the user to enter a new Administrator password and safe mode password for the domain. These are stored as variables for the upcoming tasks. 

![image](https://user-images.githubusercontent.com/71106483/234116177-623d1ade-7ae1-48aa-a391-3cdc53bb5e9b.png)


* Reset the Administrator password, change hostname, and reboot the machine.

![image](https://user-images.githubusercontent.com/71106483/234116456-2ddb95f0-229a-4456-8bfd-5a6305d4e996.png)


* Install ADDS, create the BLUE1 domain, and reboot the machine. 

![image](https://user-images.githubusercontent.com/71106483/234116583-4ad37e33-60cf-4c9a-9252-13c3c5b04d21.png)

* Add Deployer account to privileged domain groups, copy over the OU creation script, and run the OU creation script.

![image](https://user-images.githubusercontent.com/71106483/234116754-64d89e00-8894-4a26-aee5-7a3e1af74792.png)

* Here is the basic OU creation script

![image](https://user-images.githubusercontent.com/71106483/234116868-2438ab1b-4488-4f41-920c-95fe7d4ec2b6.png)

# Running the playbook

* Command: `ansible-playbook -i ansible/inventories/windows-vars.yaml --ask-pass ansible/adds-deploy.yml`

* Inventory file:

![image](https://user-images.githubusercontent.com/71106483/234117102-436f608b-b5f0-4533-a1da-adfe20dcf9aa.png)










