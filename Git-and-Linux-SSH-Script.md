### Assignment Overview

GIT is an extremely helpful tool that allows me to easily store and upload configuration files and code to my repository. 

### Installing GIT

* On Ubuntu: `apt install git-all` 
* On CentOS: `yum install git-all`
* Check Version: `git --version`

### GIT Commands

* Clone repository: `git clone https://github.com/nicolashall8/tech-journal`
* Important: Make sure to create directories so that information is organized. 

Example: ~/tech-journal/SYS265/docker01

* Add a file to repository: `git add .`
* Check modification status: `git status`
* Git Account Email: `git config user.email nicolas.hall@mymail.champlain.edu`
* Git Account Username: `git config user.name nicolashall8`
* Commit Changes: `git commit -m "write whatever change here"`
* Push Changes to Repository: `git push`
* Pull Information From Repository: `git pull`

### Hardening SSH

* Create Directories For Key and Script: `mkdir -p linux/{public-keys,centos7}`
* Change Permissions to Script File: `chmod +x centos7/secure-ssh.sh`
* Create RSA keypair: `ssh-keygen -t rsa -C "sys265"` 

### Secure-ssh.sh Script

* This script allows the user to input the name of a desired username and allow them to ssh passwordless into docker01. 

![git_script](https://user-images.githubusercontent.com/71106483/110877445-6de7f700-82a7-11eb-9f13-6f4f19ba331e.PNG)





