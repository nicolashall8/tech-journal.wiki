# Cracking Hashes

First you need to have root access which can be done using ssh account bruteforce using hydra

* See the last 3 lines (users) in /etc/passwd: `cat /etc/passwd | tail -n 3`
* See the last 3 lines (users) in /etc/shadow: `cat /etc/shadow | tail -n 3`
* `/etc/shadow` contains the users' salted+hashed passwords
* Hashes are in the format of `$id$salt$encryption` The `$id` will tell you what hashing algorithm is being used
* ID to Hash Example:

$1 = MD5

$5 = SHA256

$6 = SHA512

* Note: A username will come before this format so, `username:$id$salt$encryption`

Prepare to use the John the Ripper (JtR) tool

* Use unshadow to properly combine the etcpasswd and etcshadow files so JtR can use it: `unshadow etc_passwd.txt etc_shadow.txt > /home/nicolas/unshadowed.txt`
* Gather smaller wordlists to potentially crack the hash: `grep -i gandalf /usr/share/wordlists/rockyou.txt > ~/small-rockyou.txt`
* You can use `>>` to append new potential passwords to this same small-rockyou.txt file. Make sure to switch the username that is being grep'd too. 
* Use JtR: `john –wordlist=~/small-rockyou.txt unshadowed.txt`
* Show results (cracked hashes): `john --show unshadowed.txt`

Reverse engineer the hash cracking process

* Start python CLI: `python3`
* Import crypt library: `import crypt`
* `print(crypt.crypt(‘plaintext_password’,’id+salt’))`
* The results should show a hash matching the original

Use alternative hash cracking tool Hashcat

* `hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt small-rockyou.txt`
* Pressing `s` can bring up the status of the running command
* Open results: `cat cracked.txt`
