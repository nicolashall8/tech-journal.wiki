### Initial Setup on Ubuntu

Change Hostname: `vi /etc/hostname`

Add a New User: `useradd (username)` 

Give User Sudo Privileges: `usermod -aG sudo (username)`

Disable Root SSH Login: `vi /etc/ssh/sshd_config`
* Change to: `PermitRootLogin No`
* Apply Changes: `service ssh restart`

### Network Setup on Ubuntu





