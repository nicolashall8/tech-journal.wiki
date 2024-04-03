* Edit the config file: /etc/netplan/00-installer-config.yaml
* The configuration file should look like this:

* Make sure the `Network:` header below is included in the config file

 Network:

	Ethernets:

		Ens160:

			Dhcp4: false

			Addresses:

				- 172.16.50.4/29

			Routes: 
                            - to: default
                              via: 172.16.50.2

			Nameservers:

				Addresses: [172.16.50.2]

	Version: 2

* Sudo netplan try
* Sudo netplan apply
