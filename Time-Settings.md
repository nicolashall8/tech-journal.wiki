### Linux

Check the time between machine and log server

* Check the date: `date`
* Log the time: `logger -t test whattimeisit`
* Check the newly created log: `sudo cat /var/log/syslog | grep whattimeisit`

How to sync the time on machine and log server

* Edit the rsyslog config file: `sudo vi /etc/rsyslog.conf`
* Comment out this line: `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
* Verify it works: `sudo cat /var/log/syslog | grep whattimeisit`
* Results should show both times in UTC 

Send time logs to Graylog

* Make sure the configuration file `sec350.conf` is pointing to the log server using port 1514
* Check date: `echo $(date)`
* Log the message: `logger -t datecheck msg: $(date)`
* View the log: `sudo cat /var/log/messages | grep datecheck`
* View the log on Graylog: Go to syslog-udp input > Go to Show Received Messages > Search for `datecheck`
* The log should show the time converted to UTC

### Windows Server

How to synchronize time:

* In an admin PowerShell...
* `w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org`
* `net stop w32time`
* `net start w32time`
* `w32tm /resync`
* `w32tm /query /source`