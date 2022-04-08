### Week 1
* Setup Chrome Remote Desktop for the Kali VM
* Completed a [[Passive Recon and Tool Usage]] group activity

### Week 2
* Did a writing assignment about hacking laws and researched an FBI most wanted hacker
* Improved upon a portscanner bash script (https://github.com/nicolashall8/tech-journal/blob/master/SEC335/portscanner.sh) 
* Used various versions of NMAP commands to find information about hosts and their open ports ([[Port Scanning]])
* Lab 2.1 and Lab 2.2 Reflection: 

`man nmap` is a good command for quickly viewing what the flags for nmap commands do

Make sure to run nmap scans with sudo

### Week 3
* Assignment 3.1 helped me understand how to use PowerShell to gather DNS information about a specific target (or range of targets)
* Assignment 3.2 gave me better understanding on how NMAP can be used with TCP and UDP ports. Also learned how to do zone transfers. 
* **Class Activity 3.1 Reflection:** 
* I improved my bash skills by working on/improving the scripts [portscanner2.sh](https://github.com/nicolashall8/tech-journal/blob/master/SEC335/Week%203/portscanner2.sh) and [dns-resolver.sh](https://github.com/nicolashall8/tech-journal/blob/master/SEC335/Week%203/dns-resolver.sh)
* The nmap commands were pretty easy since there is a lot of documentation online that tells you exactly what each flag does. 
* First time doing a zone transfer which was cool
* I realized how important commands like `grep` and `awk` are. Even after executing an nmap command for example, you still need to parse the results using these commands so that it's actually organized and readable. I need more practice with using `grep` and `awk` since it took me a while to implement them correctly. Also need to use `sed` and `cut` more when applicable. 

### Week 4
* The Exploiting Cupcake activity was a good introduction into what it's like to go after a target machine.
* This was good hands-on experience that helped reinforce some of the major concepts we've been learning in class. For example, we learn about the process of a penetration test and how the beginning requires a lot of reconnaissance before attacking a target. Then you move on to the fun stuff which is executing more nmap scans, commands to access the machine, and hopefully take advantage of vulnerabilities that arise. 
* **[Exploiting Cupcake](https://github.com/nicolashall8/tech-journal/wiki/Exploiting-Cupcake) Reflection:**
* I need to get better at using all the resources that I have available to me to my advantage. For example, after I did my first nmap scan of the target, I didn't really think of googling the versions of SSH and Apache. This is crucial because researching versions of services are key to finding vulnerabilities to access the target.
* I struggled a little bit with the placement of some bash commands when using the nmap + shellshock script. There were also some syntax errors that I had to troubleshoot and figure out.
* This activity taught me more about linux and some of the important directories that I should know. For example, the `/bin` directory is what contains the commands like `uname -a` (which shows the OS kernel version). And `/sbin` contains commands like `ifconfig`.
* Using hydra and searchsploit were cool tools to use when gaining access to the target
* I also learned how useful it is to setup a quick python HTTP server so that you can transfer files over from the personal to target machine (using wget). 

### Week 5
* Lab 5.1 focused on password guessing. It showed me how to pull all words from a website (using `cewl`) and insert them into a wordlist text file. Using `rmangler` to turn those wordlists into potential passwords of the users. Then using `Hydra` once again to crack the passwords using the mangled wordlists. A new command `dirb` was used to figure out all hidden directories on the web server. 
* **Lab 5.1 Password Guessing Reflection:**
* When comparing what I learned to my personal passwords I would say that one of my passwords can be guessable by an attacker. It wouldn't be easy since I don't put information about myself online but it's possible to find. The good thing is that I tend to use unique passwords for each system/service/application I use. I can definitely improve the complexity of my passwords by adding more unique and random characters.
* An important skill that I noticed is important is having a good feel for what may or may not be a potential password. When all the words were pulled out of each biography using the `cewl` command, I still had to narrow down those words into a smaller list of potential passwords. This exercise gave me more insight into what words (based on the target users' context) are capable of being or being a part of a password.

### Week 6
* Lab 6.1 was about cracking linux password hashes using `John the Ripper (JtR)` and `Hashcat`. 
* I liked learning about how password hashes for each user can be found in `/etc/shadow`. And it was good to learn about the format of that file (username$id$salt$encryption). Also, I liked that we utilized the ID to find out what hashing algorithm was being used. 
* I thought JtR and Hashcat were both pretty easy to use. They both require a wordlist and an unshadow file which was just combing /etc/passwd and /etc/shadow files
* I enjoyed learning how to "reengineer" this hashing process by using the method in python. 
* The only challenge I faced in this lab is that I thought we had to get the passwords from the /seclists/Passwords/Common-Credentials directory. So I had a few unsuccessful JtR attempts before realizing I had to use a condensed version of rockyou.txt password list
* This lab helped give me a new perspective on how passwords are converted into hashes and how those hashes can be cracked using tools like JtR and hashcat

### Week 7
* This week I exploited multiple services and used a password cracking method to gain access to the Pippin system and its account(s)
* The main services that were exploited were FTP and the Web Server. MySQL was also exploited to get the username and password hash. 
* It was a good learning experience to work with FTP because I haven't used it very much. I initially didn't know you could login to the FTP server as anonymous and with no password, so that took me a little bit to figure out. Navigating through the FTP server was just like a Linux box so that wasn't too bad.
* I liked getting practice with using reverse shells to remotely execute commands on a server. 
* It was good to review how to navigate within a mysql database as well since I haven't done that in a while. I had to google some of the commands like `use` and forgot I needed the `;` after each command
* Cracking the password hash with hashcat took me a while to figure out. I think I was overthinking what parts of the hash needed to be changed before running it through the command. At first I was changing actual parts of the hash because the hint website had a shorter hash so I wasn't sure if I needed to shorten mine. I ended up removing the parts like the username and other unnecessary parts before the hash and that worked. 
* Overall, this lab took a lot of problem solving like figuring out to upload a PHP reverse shell to the FTP server. And what parts to edit on the hash. 

### Week 9
* After break I worked on a "floating" lab that I had several weeks to complete. I created a personal home pen testing lab on my host machine using VMWare workstation. 
* I liked this lab because I learned some new things regarding VMWare workstation. I've never created different vmnets to separate a network on VMWare so it was cool to learn that. 
* As far as VM creation, cloning, and snapshots, I already knew how to do most of that so it was good practice to do it again. 
* The concept of creating Base VMs and copying them when needed was good to know and seems helpful down the line if things go wrong on lab VMs
* It was good to get more practice with interface commands on VyOS and I learned how to setup DHCP services for the first time on VyOS
* I liked learning how wireguard is setup and how it works between the endpoint and peers. 
* Overall, I didn't struggle with anything because the commands and video walkthrough was pretty clear on this lab. I enjoyed creating a lab environment on my personal machine because I can test things for my classes or just on my free time

### Lab 8.1 Weevely Reflection
* This week I used the kali tool called Weevely, which allows an attacker to create a php agent to upload to a target server. The attacker can then connect to the php agent and create a reverse shell on the target server. 
* Something I learned is that other php reverse shells like simplebackdoor.php doesn't encrypt the data going from the server back to the attacker. This means the target can potentially monitor and see everything the attacker is doing.
* Weevely encrypts traffic that goes from the target back to the attacker. The example used in the lab was to connect to the target via weevely and show the output of /etc/passwd during a wireshark capture. The contents of the TCP stream was encrypted where as with simplebackdoor.php, it was unencrypted. 
* Overall, this was a pretty straight forward lab and I didn't run into any major issues. it was good to learn about how different reverse shells and tools can offer more or less secure services. 

### Lab 8.2 Reverse Shells Reflection
* This lab went more in depth about reverse shells. I used different types of reverse shells like PHP, Python, and PowerShell. 
* It was interesting to learn about how annoying `Windows Defender` can be for an attacker. It does a good job at picking up and blocking malicious code. I also learned how to turn Windows Defender off with a single PowerShell command. 
* I liked getting more practice with using `netcat` and realized how good and easy it is to use when setting up a reverse shell. 
* One thing I'll explore further on my own time is PowerShell reverse shells on Windows and more testing with what Windows Defender can do
* Overall, I liked how PowerShell & Windows was incorporated into this lab. A lot of labs so far had to do with Linux targets so it was a good change of pace. I don't have any questions or concerns and didn't run into any issues during this lab. 
