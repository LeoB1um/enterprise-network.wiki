This page should contain all the documentation on setting up Util

## Util
Use nmtui to set
- Ip: 172.16.1.15/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12
- DNS: 172.16.1.13
- Hostname: util

## Joining Domain
yum update

yum install realmd oddjob oddjob-mkhomedir sssd adcli samba-common-tools

realm join -v --membership-software=adcli -U username domain name
the -v checks if domain was connected to, even if you fail to join

## Create user for ansible
adduser name

passwd name

sudo usermod -aG wheel name

Make sure the name and password are the same as the user you set up for ansible on mgmt2.

Create new directory in /etc/sudoers.d , make sure the name is the same across all ansible systems. The contents should look like below. 
```
username       ALL=(ALL)       NOPASSWD: ALL
```