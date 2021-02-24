## Creating a VM in EC2

1. AWS Console
2. EC2 (Launch a Virtual Machine)
3. Pick a free tier instance
4. Use default settings (Changing settings could result in more money charged)
5. Create a new key pair, download .pem file, and keep in a safe place 

## Connecting to VM via SSH w/ private key

* Strengthen permissions for the key file on linux: `chmod 600 (key location)`
* `ssh ec2-user@(ip address) -i (key location)`

## Setting up a Test Firewall with Python HTTP server

* Install python: `yum install python3`
1. `mkdir test-firewall`
2. `cd test-firewall/`
3. `echo "Testing EC2 Firewall" > index.html`
4. `python3 -m http.server 9000` (listening on port 9000)

## Creating Security Group Inbound Rule

1. Click on intstance and go to details
2. Click on the security group (ex: launch-wizard1)
3. Edit inbound rules
4. Add port and source information

## How to decrypt creds for Windows Server 2019 Instance

1. Click on the Windows Server 2019 instance
2. Go to Actions -> Security -> Get Windows password
3. Browse and pick file path of the private key (.pem file downloaded during VM creation) or copy & paste key details into text box
4. Click Decrypt Password
5. RDP into Windows instance and use the proper creds


