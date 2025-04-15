The setup page for mgmt2
#Configurations
## mgmt2  
- Ip: 172.16.1.5/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12
- DNS: 172.16.1.13
- Hostname: docker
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
        - 172.16.1.5/24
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
Change hostname via
```
sudo hostnamectl set-hostname docker
```
## Docker setup

Run the following commands
```
sudo apt update
```
 
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```
```
apt-cache policy docker-ce
```
```
sudo apt install docker-ce

```
Next install docker-compose via the following commands
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
```
sudo chmod +x /usr/local/bin/docker-compose
```
## Make a nginx website in docker
Make a new directory called compose-demo, with the 2 files, docker-compose.yml, and index.html. 
```
mkdir ~/compose-demo
```
docker-compose.yml
```
version: '3.7'
services:
  web:
    image: nginx:alpine
    ports:
      - "8000:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html
```
index.html
```
<!DOCTYPE html>
<html>
  <head><title>Docker</title></head>
  <body><h1>lll docker</h1></body>
</html>
```
The run the file using the following command
```
docker-compose up -d
```