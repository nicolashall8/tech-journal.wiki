## Linux Permissions Concepts
* SUID: `Set owner User ID up on execution`
* Apply SUID to a file: `sudo chmod u+s filename`
* SUID allows any normal user to run a file (executable for example) as root
* Linux Permissions on Files Example:
![linuxpermspic](https://user-images.githubusercontent.com/71106483/164378883-2f11ecf3-c002-44a5-bf3b-7e58cbde15e9.PNG)

* Remember: r=4, w=2, x=1, and "-" is a 0

## Linux Permissions Commands
* Change owner of a file: `sudo chown username file.txt`
* Change group of a file: `sudo chgrp groupname file.txt`
* Search Linux system for accessible SUID files: `find / -perm /4000 -maxdepth 5 2>/dev/null`
* Search Linux system for accessible files with world writable permissions: `find /etc/ -perm -o+w -type f 2>/dev/null`
* Commands ran in `/dev/null` leave no trace