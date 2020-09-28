## Install Ubuntu 16.04
* Download Ubuntu 16.04 image file from https://releases.ubuntu.com/16.04.7/?_ga=2.238424069.425071587.1601274071-1332149478.1601274071. For local testing, the server install image without GUI is enough.
* Install Ubuntu 16.04 using VMware Workstation (Windows), VMware Fusion (Mac), or Virtualbox with the downloaded image.

## Enable SSH root login
Reference: https://www.addictivetips.com/ubuntu-linux-tips/enable-root-ssh-login-linux/.

Enter Ubuntu 16.04 just installed. First install `ssh` service:
```shell
sudo apt update
sudo apt install openssh-server
```
Change to `root` user with `sudo -s`. Customize a root password with `passwd`.

Edit the `ssh` config file,
```shell
vim /etc/ssh/sshd_config
```
Find `PermitRootLogin`, change its configuration to `yes`. In order to activate your change, run
```shell
service ssh restart
```

Type `ifconfig` to check your VM's IP address, typically `192.168.***.***`. You can now `ssh` to your Ubuntu 16.04 server with root identity:
```shell
ssh root@${ip_address}
```
Follow the instructions in `README.md` file to set up a local Scienterprise server.