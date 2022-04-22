## Important Metasploit Commands

* Start Metasploit: `sudo msfconsole`
* Search for exploits on Metasploit database: `search (namehere)` Example: `search apache`
* Use exploit found on Metasploit database: `use (exploitpathhere)` or `use (exploitIDNumber)` 
* See all available payloads: `show payloads`
* Select a specific payload: `set payload (payload name or ID num)`

Note: Using the default payload is a valid option as well

* Start a session using the exploit and parameters: `exploit`
* See syntax for adding parameters: `options`
* Go out of the session while leaving it running: `background`
* Show active sessions: `sessions -i`
* Return to active session: `sessions -i (session ID Number)`

Setting Parameters

* `set RHOSTS (target IP)`
* `set TARGETURI (target directory on the web server)`
* `set LHOST (local listening IP or interface)`
* `set LPORT (local listening port number)`
* `set USERNAME (username)`
* `set PASSWORD (password)`

## Gain a foothold on Nancurunir using Metasploit (Example Steps)

1. Start Metasploit

![sudomsfconsole](https://user-images.githubusercontent.com/71106483/164750679-f33f4414-f671-4137-84c5-432112d9d258.PNG)

2. Search for phpmyadmin exploits in the Metasploit database

![metasploitsearch](https://user-images.githubusercontent.com/71106483/164750695-e86880b9-eef5-443d-8999-3cec90a9c13a.PNG)

3. The exploit I used was #6, which is also found here: https://www.exploit-db.com/exploits/50457 

![metasploituseexploit](https://user-images.githubusercontent.com/71106483/164750856-619434f8-6733-46ec-88d4-cc623404fac3.PNG)

4. Setting parameters for the exploit

![setparametersmetasploit](https://user-images.githubusercontent.com/71106483/164750875-85a0ca3a-72c7-4876-8bcd-3649a6f77dec.PNG)


![metasploitsetusernameandpassword](https://user-images.githubusercontent.com/71106483/164750896-6e6b74dd-6aa6-40be-86d3-bf7ae56d0607.PNG)

5. Activate the exploit

![metasploitexploit](https://user-images.githubusercontent.com/71106483/164750936-1ff59937-ff29-48e6-a23b-77ba97b680fe.PNG)

6. Verify active session

![metasploitsession](https://user-images.githubusercontent.com/71106483/164751066-0cef7bef-459d-45f5-bed9-50ddc04b2afa.PNG)

7. Start a shell and enter some commands on the target system

![metasploitinteractionshell](https://user-images.githubusercontent.com/71106483/164751097-ca8be2ed-8a5e-4ad0-b067-4734f2a64e08.PNG)

Note: more interactive shells can be found online and imported by typing it into the basic shell

## Reflection

This activity was my first introduction to Metasploit and I enjoyed it. The video tutorial from Mohammed helped me understand the basic and essential commands to run an exploit on an old target using Metasploit. I like how the syntax for Metasploit commands are easy to understand and remember. It's also much faster looking for exploits by searching for them in the Metasploit database compared to manually looking for them and researching online. The only part I struggled on for gaining a foothold on Nancurunir was that I forgot to add parameters for `USERNAME` and `PASSWORD`. I was getting an error but then I realized Metasploit needs `gandalf` credentials in order to get into `phpmyadmin` and use the exploit. Overall, the process of finding, implementing, and using exploits using Metasploit is much faster and easier compared to doing this all manually. 
