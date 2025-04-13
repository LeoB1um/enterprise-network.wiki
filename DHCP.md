This page should contain all the documentation on setting up DHCP

## dhcp1
Start by setting hostname and IP    
nmtui > set system hostname > dhcp2 > back   
nmtui > edit a connection > set it to the following  
![image](https://github.com/user-attachments/assets/d843fa1d-b176-4a18-ae31-1ce26647bcab)  

## dhcp2
Setup  
Start by setting hostname and IP    
nmtui > set system hostname > dhcp2 > back   
nmtui > edit a connection > set it to the following  
![image](https://github.com/user-attachments/assets/f816acba-6ff3-4609-9076-aa080373fae5)  
After this you can exit and begin to set up dhcp

# DHCP Setup for 1 & 2
begin by installing dhcp on both boxes   
```sudo yum install dhcp -y```   
next nano to /etc/dhcp/dhcpd.conf and enter in the following configuration:    
```
 # Global settings
authoritative;
ddns-update-style none;  

# Failover configuration
failover peer "dhcp-failover" {
  primary;
  address 172.16.1.10;
  port 647;
  peer address 172.16.1.11;
  peer port 647;
  max-response-delay 60;
  max-unacked-updates 10;
  mclt 3600;
  split 128;
  load balance max seconds 3;
}

# Subnet configuration
subnet 172.16.1.0 netmask 255.255.255.0 {
  option routers 172.16.1.2;         
  option domain-name-servers 172.16.1.12, 172.16.1.13;
  option domain-name "lll.local";

  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
    default-lease-time 600;
    max-lease-time 7200;
  }
}
```   
once this is done, move on to dhcp2 and enter in a similar configuration: 
```
# Global settings
authoritative;  
ddns-update-style none;

# Failover configuration
failover peer "dhcp-failover" {
  secondary;   
  address 172.16.1.11;   
  port 647;
  peer address 172.16.1.10;  
  peer port 647;
  max-response-delay 60;
  max-unacked-updates 10;
}

# Subnet configuration (same as dhcp1)
subnet 172.16.1.0 netmask 255.255.255.0 {
  option routers 172.16.1.2;       
  option domain-name-servers 172.16.1.12, 172.16.1.13; 
  option domain-name "lll.local";

  pool {
    failover peer "dhcp-failover";  
    range 172.16.1.100 172.16.1.150; 
    default-lease-time 600;
    max-lease-time 7200;
  }
}

```
once both are configured, create firewall rules on both 1 & 2 
```
sudo firewall-cmd --permanent --add-service=dhcp   
sudo firewall-cmd --permanent --add-port=647/tcp   
sudo firewall-cmd --reload   
```
next, enable and start dhcp. if there are any issues starting, check your syntax and use journalctl -xe to find errors   
```sudo systemctl enable dhcpd
sudo systemctl start dhcpd
 ```   
if all is well, check to make sure the DHCP failover is working with the command: 
```
sudo journalctl -u dhcpd -f
```
if you see failover peer dhcp failover in the logs, it is working!