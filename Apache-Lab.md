## Apache Lab Objectives

* Manually configure IP address for web01
* Install and configure httpd
* Join web01 to domain

***

### Joining Linux to Domain

1. **Install realmd:** sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
2. **Join domain:** realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
3. **Make sure everything worked:** realm list
4. Web01 automatically shows up in AD -> computers
5. Now able to login to web01 as a domain user

***

### How to install Apache and configure the firewall

1. **Install httpd:** sudo yum install httpd
2. **Add firewall http services:** firewall-cmd --permanent --add-service=http
3. **Add firewall https services:** firewall-cmd --permanent --add-service=https
4. **Reload the firewall to put rules into effect:** firewall-cmd --reload
5. **Enable httpd:** systemctl enable httpd
6. **Start httpd:** systemctl start httpd
7. **Restart httpd:** systemctl restart httpd
8. **Check httpd status:** systemctl status httpd
9. **Double check firewall configuration:** firewall-cmd --list-all

