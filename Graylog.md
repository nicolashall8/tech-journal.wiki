# Installing Graylog
* Install java: `sudo yum install java-<version_number>-openjdk-headless.x86_64`
* Install pwgen (for later use): `sudo yum install epel-release` & `sudo yum install pwgen`

### MongoDB
* Create the repository file: `sudo vi /etc/yum.repos.d/mongodb-org.repo`
* MongoDB Repository file: https://github.com/nicolashall8/tech-journal/blob/master/SEC350/mongodb-org.repo
* Install MongoDB: `sudo yum install mongodb-org`
* Configure MongoDB: 
1. `sudo systemctl daemon-reload`
2. `sudo systemctl enable mongod.service`
3. `sudo systemctl start mongod.service`
4. `sudo systemctl --type=service --state=active | grep mongod`

### Elasticsearch 
* Install Elastic GPG key: `rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch`
* Create the repository file: `sudo vi /etc/yum.repos.d/elasticsearch.repo`
* Elasticsearch repo file: https://github.com/nicolashall8/tech-journal/blob/master/SEC350/elasticsearch.repo
* Install Elasticsearch: `sudo yum install elasticsearch-oss`
* Modify the Elasticsearch config file: `sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT`

`cluster.name: graylog`

`action.auto_create_index: false`

`EOT`

* Configure Elasticsearch: 
1. `sudo systemctl daemon-reload`
2. `sudo systemctl enable elasticsearch.service`
3. `sudo systemctl restart elasticsearch.service`
4. `sudo systemctl --type=service --state=active | grep elasticsearch`

### Graylog
* Install Graylog repository: `sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm`
* Install Graylog: `sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins`
* Create a secret password: `sudo pwgen -N 1 -s 96`
* Create a sha256 password: `echo -n "passwordhere" | sha256sum | cut -d" " -f1`
* Go to Graylog server configuration file: `sudo vi /etc/graylog/server/server.conf`
* Put the secret password in the **password_secret** field and the sha256 password in the **root_password_sha2** field
* Change the http_bind_address field to: `http_bind_address=172.16.50.5:9000`
* Configure Graylog: 
1. `sudo systemctl daemon-reload`
2. `sudo systemctl enable graylog-server.service`
3. `sudo systemctl start graylog-server.service`
4. `sudo systemctl --type=service --state=active | grep graylog`

### SELinux Commands
* SELinux is used by default on redhat (CentOS)
* Allow the web server to access the network: `sudo setsebool -P httpd_can_network_connect 1`
* If the previous command doesn't work try: `sudo semanage port -a -t http_port_t -p tcp 9000` & `sudo semanage port -a -t http_port_t -p tcp 9200`
* Allow using MongoDB’s default port (27017/tcp): `sudo semanage port -a -t mongod_port_t -p tcp 27017`

### Allow Firewall Rules
* Add permanent port for TCP 9000: `sudo firewall-cmd --add-port=9000/tcp --permanent`
* Reload Firewall: `sudo firewall-cmd --reload` 

# Configure Web01 Logsource
* On rw01, use the web browser to navigate to Graylog web interface: `172.16.50.5:9000`
* Setup syslog UDP: Go to Settings, System, and Inputs
* In the Select Inputs field, find `Syslog UDP`
* Include the following configuration setup:
* `allow_override_date: true`
* `bind_address: 0.0.0.0`
* `expand_structured_data: false`
* `force_rdns: false`
* `number_worker_threads: 2`
* `override_source: empty`
* `port: 1514`
* `recv_buffer_size: 262144`
* `store_full_message: true`
* On web01, change the config file to point to new ports: `sudo vi /etc/rsyslog.d/sec350.conf`
* Add `:1514` to the end of the current IP addresses
* Logger Test: logout and login to web01
* Go to Graylog web interface, go to the syslog-udp input, scroll down and view all messages. There should be logs showing the login and logout of the user on web01.

# Setup Windows Logging
* Create a new `Beats` input and call it `winlogbeat`
* Use the following configuration steps:
* `bind_address: 0.0.0.0`
* `no_beats_prefix: false`
* `number_worker_threads: 2`
* `override_source: <empty>`
* `port: 5044`
* `recv_buffer_size: 1048576`
* `tcp_keepalive: false`
* `tls_cert_file: <empty>`
* `tls_client_auth: disabled`
* `tls_client_auth_cert_file: <empty>`
* `tls_enable: false`
* `tls_key_file: <empty>`
* `tls_key_password:********`

### Create a Sidecar
* Go to `System` tab at the top and select `Sidecars`
* Select `Create or reuse a token for the graylog-sidecar user`
* Generate a new API token. Make sure to copy and paste it to a safe place!

### Configure sidecar on mgmt01
* Download sidecar: `wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe`
* Install sidecar using mgmt01 information and API token: `./sidecar.exe /S -SERVERURL=http://log01-nicolas:9000/api -APITOKEN= PUT API TOKEN HERE`
* Register and Start the service:
* `cd 'C:\Program Files\Graylog\sidecar\'`
* `./graylog-sidecar.exe -service install`
* `./graylog-sidecar.exe -service start`
* Confirm mgmt01 has a running sidecar by going to the **Sidecars Overview** tab in Graylog. It should show the name of the sidecar and its status as **Running**. 

### Create and Configure New Collector
* In the Collectors tab go to Configuration > Create Configuration
* Make sure to specify in the Collector drop down menu: `winlogbeat on Windows`
* Edit the config code to use the log01-nicolas host and only include Security event logs
* To apply this collector with the sidecar, go to Collectors Administration, check winlogbeat, click on Configure tab on the right side, and select the created collector
* Confirm security event logs are working by going to Graylog and searching: `gl2_source_collector:node ID here`
