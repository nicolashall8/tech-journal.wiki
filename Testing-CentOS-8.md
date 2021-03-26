### Setting Static IP Using nmcli

* `nmcli connection modify ens192 IPv4.address 10.0.5.234/24`

* Restart Network Manager: `systemctl restart NetworkManager.service`

### Cockpit

* Install Cockpit (Needed for CentOS 7): `yum install cockpit`

* Add Ports (Needed for CentOS 7): `firewall-cmd --add-port 9090/tcp --permanent`

* Enable Cockpit: `systemctl enable --now cockpit.socket`

* Start Cockpit: `systemctl start cockpit.socket`

* Restart Cockpit Service: `systemctl restart cockpit.socket`

* Install Cockpit Dashboard: `yum install cockpit dashboard`

### Adding Windows Domain Group to Sudoers

* Open Sudoers Config File: `visudo /etc/sudoers`

* Add Entry at the Bottom: `%nicolas.local\\Domain\ Admins     ALL=(ALL) ALL`

* Give Sudo Privilege to Domain Account: `usermod -aG wheel nicolas.hall-adm`