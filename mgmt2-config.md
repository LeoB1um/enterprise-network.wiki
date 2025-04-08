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