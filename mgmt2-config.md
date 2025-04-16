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

## Ansible Application
For this project geerlingguy apache will be used to get an apache web server running on util.

To do this install the program in ansible/roles using the command below.
```
ansible-galaxy install geerlingguy.apache
```
You also need to make a .yml file in roles for ansible to run similar to the one below.

apache.yml
```
---
- name: Install and configure apache
  hosts: apache
  become: true
  vars:
    ansible_os_family: RedHat
  roles:
    - geerlingguy.apache
```
You will also need to ad dutil to the apache role in inventory.txt, which can be done by putting [apache] above it.

Then you can run the playbook using the command below in the ansible directory, which will install and configure apache on util.
```
ansible-playbook -i inventory.txt roles/apache.yml
```

## Using ansible with apt and yum to install packages
For apt, the only ansible system we have is mgmt2, so we will be running commands in ansible to localhost. For apt we will be installing the htop package.

In the roles firectory create a .yml file with the following content

install_package.yml
```
---
- name: Install package via apt
  hosts: all
  become: true
  tasks:
    - name: Install htop
      apt:
        name: htop
        state: present
```

Then run this command in the ansible directory
```
ansible-playbook roles/install_package.yml -i localhost --conection=local
```
You can then test if htop was installed by running the command
```
dpkg -l | grep htop
```

#
#
#
#
For yum we will be installing nginx on dhcp2, so add it to the nginx group in inventory.txt in the same was as the apache role earlier.

Then create the .yml file in the roles directory.

install_yum.yml
```
---
- name: Install nginx via yum
  hosts: nginx
  become: yes
  tasks:
    - name:
      yum:
        name: nginx
        state: latest
    - name: ensure nginx is enabled
      service:
        name: nginx
        enabled: yes
```
```
ansible-playbook -i inventory.txt roles/install_yum.yml
```

To test if the install was successful, on dhcp2 run the following command 
```
systemctl status nginx
```
This should show that nginx is enabled but not active.



## Adding users using ansible

### new linux user
First we will add a new linux user to util using ansible. To do this create a .yml file in roles like the one below, but wit hthe username and password changed to what you want them to be.
create_user.yml
```
---
- name: Create a new user
  hosts: util
  become: yes
  tasks:
    - name: add new user
      user:
        name: "username"
        password: "{{ 'password' | password_hash('sha512') }}"
        createhome: yes
        state: present
        shell: /bin/bash
```

Then run the file with
```
ansible-playbook -i inventory.txt roles/create_user.yml
```

### new windows user
To install a new windows domain user using ansible, some preparations need to be made on the windows system. For this documentation we will be using mgmt1.
#### Windows setup
On mgmt1

Install openssh via the github https://github.com/PowerShell/Win32-OpenSSH/releases 

Install OpenSSH-Win64.zip

Move it to C:\Program Files\OpenSSH

In powershell administrator navigate to the openssh folder using
```
cd ‘C:\Program Files\OpenSSH-win64
```
Install sshd
```
.\install-sshd.ps1
```
Start the service
```
Start-Service sshd
```
```
Set-Service -Name sshd -StartupType ‘Automatic’
```
Open the firewall
```
netsh advfirewall firewall add rule name="OpenSSH Server" `
   dir=in action=allow protocol=TCP localport=22
```
Set the ssh default to powershell
```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
```
```
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

####New windows user using ansible
Back on mgmt2 change inventory.txt to include the following lines on the bottom.
```
[windows]
mgmt1
[windows:vars]
ansible_shell_type=powershell
```
Then create the yml file in roles.

new_windows.yml
```
---
- name: Windows domain user
  hosts: windows
  tasks:
    - name: Create domain user
      win_domain_user:
        name: username
        password: "password"
        user_cannot_change_password: yes
        password_never_expires: yes
        path: "CN=Users,DC=lll,DC=local"
        state: present
```
Run the command
```
ansible-playbook -i inventory.txt roles/new_windows.yml -u lll-adm@lll.local --ask-pass
```