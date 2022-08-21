## Securing SSH 

It's very important to remove remote access from admin / root user accounts because it improves the security of the CentOS system. It prevents attackers from brute forcing into the root account with dictionaries of passwords. This assignment allows you to disable remote access as root. 

***

**Step 1:** In root, type the following command: _vi /etc/ssh/sshd_config_

This opens up a config file using the text editor vi. 

**Step 2:** Change this line: _#PermitRootLogin yes_ to _PermitRootLogin no_

Removing the # sign is important because it removes it being a comment. 

**Step 3:** Save the file and exit

***

id -u root - this command checks the user id of root. the value represents the power that root has. 


## Linux File Permissions

***
chmod - changes permissions of a user / group / others

>  chmod _options permissions file name_

> chmod -u(user) , chmod -g(group) , chmod -o(others)  

permissions - r (read) , w (write) , x (execute)
* 4 stands for "read",
* 2 stands for "write",
* 1 stands for "execute", and
* 0 stands for "no permission."

groupadd - creates a group

> groupadd (groupname)

> usermod -a -G (groupname) (username) - adds a user to a group

> members (groupname) - shows members of a group

> chgrp (groupname) (location) - assigns group to a directory

useradd - creates user 

> useradd (username) 

> su (username) - switches between users

passwd - creates password

> passwd (user) - sets the password for specific user




