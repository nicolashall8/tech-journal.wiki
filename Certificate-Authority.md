* Rocky 8.5 (close to CentOS)
* Used `nmtui` to do network and hostname config
### Local Firewall Commands
* `firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="172.16.200.11" service name="ssh" accept'`
* `firewall-cmd --zone=public --permanent --remove-service=ssh`
* Reload Firewall: `firewall-cmd --reload`
* Check firewall: `firewall-cmd --list-all`

### CA Configuration, Cert Request, and Cert Signing
* This guide has everything that was needed (Followed everything up until the last part about revoking certs): https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8
* Cert requests & signing is around half way down the page in the documentation linked above

### Adding trusted CA to Windows
* Followed this guide for adding trusted CA cert: https://docs.druva.com/Knowledge_Base/inSync/How_To/How_to_add_the_CA_certificate_as_a_trusted_root_authority_on_a_Windows_device
* On the CA server, use the command in this documentation to export the CA pub cert to put into Windows: https://manage.accuwebhosting.com/knowledgebase/1240/How-to-export-an-SSL-certificate-from-Apache-server.html
* Transfer the CA pub cert to Windows

### SSL/TLS Configuration for Nginx
* Followed this documentation straight from nginx site: https://nginx.org/en/docs/http/configuring_https_servers.html
* Edited the `sec350assessment` file on nginx-nicolas to include new listening port 443 and gave the locations of the ssl cert and key

