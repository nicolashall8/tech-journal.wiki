## Setup Syslog
For Syslog Server
* Syslog traffic uses port 514 UDP and TCP
* Enable Ports for Syslog Traffic: `firewall-cmd --permanent --add-port=514/tcp` & `firewall-cmd --permanent --add-port=514/udp`
* /etc/rsyslog.conf is the syslog configuration file
* Uncomment lines in /etc/rsyslog.conf to allow syslog message reception on port 514 for both UDP and TCP
* Check if rsyslog is listening: `netstat -tupan | grep 514`


For Syslog Client
* Create a configuration file in /etc/rsyslog.d (Example): `vi /etc/rsyslog.d/sec350.conf`
* In the new configuration file, add this line: `user.notice @172.16.50.5`
* This line allows only UDP (@ = UDP, @@ = TCP) to be sent to the remote syslog server, which is 172.16.50.5
* Save the file and restart rsyslog: `systemctl restart rsyslog`


Test Rsyslog Messaging Between Client and Server
* On the Server: `tail -f /var/log/messages`
* On the Client: `logger -t test TESTFROMCLIENTTOSERVER`
* The message should appear on the server logs 

***

### Forward Authentication Events
On log01-nicolas:
* Modify the syslog config file: `sudo vi /etc/rsyslog.conf` & Comment out all lines for UDP and TCP syslog reception
* Download the new syslog config file: `cd /etc/rsyslog.d/` & `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec250.conf`
* This new configuration file will dynamically create files based on hostname, data and process name. Uses UDP port 514 and dynamic template configuration called DynFile. 
On client (example web01-nicolas): 
* Modify the syslog configuration file: `sudo vi /etc/rsyslog.d/sec350.conf`
* Add the line: `authpriv.* @172.16.50.5` This will forward all authorization events to the log server
* Test: Try SSHing from rw01-nicolas to web01-nicolas. Make sure there is at least one failed attempt. On log01-nicolas, the failed attempt(s) should be recorded in a log under the following directory path: **/var/log/remote-syslog/web01-nicolas**. The log file will include the date and then the log type. Example: **2022.02.01.sshd.log**

***

### Log Authpriv Messages
On fw01-nicolas:
* Modify configuration to send authentication messages to log01-nicolas: `set system syslog host 172.16.50.5 facility authpriv level info`
* Test: Logout of VyOS and do at least one failed login attempt. This failed login attempt will be recorded in a log that is sent to log01-nicolas. This log will be located in the following directory path: **/var/log/remote-syslog/fw01-nicolas/**. The log itself will be named something like: **2022.02.01.login.log**

## Adjust Syslog on fw01 and fw-mgmt
* Show syslog info: `Show system syslog host`

Delete old syslog info:

* `Delete system syslog host 172.16.50.5`
* `Delete system syslog host 172.16.50.5 facility authpriv`
* `Delete system syslog host 172.16.50.5 facility authpriv level info`

Update syslog info:

* `Set system syslog host 172.16.200.10 facility kern level debug`
* `Set system syslog host 172.16.200.10 format octet-counted`
* `Set system syslog host 172.16.200.10 port 1514`

* Restart syslog: `Sudo systemctl restart rsyslog`

## Send Authentication Events to GrayLog & Enable High Precision Timestamps
* On jump-nicolas, add the file: sudo vi /etc/rsyslog.d/sec350.conf
* The file contains: `auth,authpriv.* @172.16.200.10:1514;RSYSLOG_SyslogProtocol23Format`
* There will be a comment in `/etc/rsyslog.conf` that says if you comment out a line it enables high precision timestamps
* `sudo systemctl restart rsyslog.service`

## Enable Authentication Logging for edge01 and fw-mgmt
* `set system syslog host 172.16.200.10 facility auth level all`
* `set system syslog host 172.16.200.10 facility authpriv level all`
