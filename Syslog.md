### Setup Syslog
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