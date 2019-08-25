This is some general reference for setting up a Ubuntu Linux machine for remote access for working on Docker containers.

## Update
```console
$ sudo apt-get update
```

## VMWare Tools
```console
$ sudo apt-get install open-vm-tools
$ sudo apt-get install open-vm-tools-desktop
```

## Configure SSH

```console
$ sudo apt-get install openssh-server
$ sudo systemctl enable ssh
$ sudo systemctl start ssh
```

## Install Docker
```console
$ sudo apt-get install docker.io
$ sudo systemctl enable docker
$ sudo systemctl start docker
```

```console
$ docker --version
```

## Docker without sudo
This command will allow you to run docker without `sudo`.
```
sudo gpasswd -a $USER docker
```

## Web References
- Ubuntu Linux install OpenSSH server - https://www.cyberciti.biz/faq/ubuntu-linux-install-openssh-server/
- How to Install Docker On Ubuntu  - https://linuxconfig.org/how-to-install-docker-on-ubuntu-18-04-bionic-beaver