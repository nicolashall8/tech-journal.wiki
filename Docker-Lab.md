### Initial Setup on Ubuntu

Change Hostname: `vi /etc/hostname`

Add a New User: `useradd (username)` 

Give User Sudo Privileges: `usermod -aG sudo (username)`

Disable Root SSH Login: `vi /etc/ssh/sshd_config`
* Change to: `PermitRootLogin No`
* Apply Changes: `service ssh restart`

Check Ubuntu Version: `cat /etc/lsb-release`

### Network Setup on Ubuntu

Configure IP and Subnet Mask: `ifconfig eth0 0.0.0.0 netmask 255.255.255.0`

Set Default Gateway: `route add default gw 0.0.0.0 eth0`

### Docker Commands

Check Docker Status: `systemctl status docker`

Check Docker Version: `docker version`

Check if Docker Installation is Working Properly: `docker run hello-world`

Check Docker-Compose Version: `docker-compose --version`

Docker Container Image Test: `docker run --rm archlinux:latest /bin/echo "HELLO"`
* This command pulls down an archlinux based docker image, invokes it in a container, and runs /bin/echo "HELLO" before deleting the container.

List of Downloaded Images on Docker Host: `docker images`

Create a Container of Ubuntu Image: `echo "Current Kernel is:$(uname -a)"`

Print Out Kernel Version Used by Ubuntu Container: `docker run -it archlinux /bin/uname -a`















