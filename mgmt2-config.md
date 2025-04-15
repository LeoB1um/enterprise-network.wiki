The setup page for mgmt2
#Configurations
## mgmt2  
- Ip: 172.16.1.20/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12
- DNS: 172.16.1.13
- Hostname: mgmt2
## network connection
Edit the /etc/netplan/00-installer-config.yaml file and put the following

```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
      addresses:
        - 172.16.1.20/24
      routes:
        - to: default
          via: 172.16.1.2
      nameservers:
        search: [lll.local]
        addresses:
          - 172.16.1.12
          - 172.16.1.13
```
Reload the netplan via
```
netplan apply
```
Set hostname via
```
sudo hostnamectl set-hostname mgmt2
```
## Create user with the same name and password on mgmt2 and ansible controlled systems

add user on ubuntu
sudo adduser --home /home/username username
sudo usermod -aG sudo username



## Ansible setup
Install ansible
```
sudo apt install ansible sshpass python3-paramiko
```
Create new directory in /etc/sudoers.d , make sure the name is the same across all ansible systems. The contents should look like below. 
```
username       ALL=(ALL)       NOPASSWD: ALL
```

## Passwordless ssh
On user of same name make private and public key 
ssh-keygen -t rsa -C “text”

Then transfer the public key to the system you want to ssh into
ssh-copy-id -i ~/.ssh/publickeyname name@ip

Increase time for ssh
eval $(ssh-agent)
ssh-add -t 14400 

## Testing ansible
mkdir -p ansible/roles

in ansible directory create file inventory.txt and add hostnames for ansible controlled systems
 
test via the command 'ansible all -m ping -i inventory.txt'