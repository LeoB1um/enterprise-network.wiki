This page should contain all the documentation on setting up domain controllers
#Configurations
## DC1
- Ip: 172.16.1.12/24   
- Gateway; 172.16.1.2   
- DNS: 127.0.0.1   
- Backup DNS: 172.16.1.13   
- Hostname: dc1  

## DC2
- Ip: [not set yet]   
- Gateway; 172.16.1.2   
- DNS: 127.0.0.1   
- Backup DNS: 172.16.1.13   
- Hostname: dc1  

## Setup  
### Ip setup 
Using Sconfig, setup each box with their respective configurations  
### Domain Installation   
Run the following commands: 
```
Install WindowsFeature AD-Domain-Services -IncludeManagementTools  
Install ADDS-Forest -DomainName domainexample  
```   
After setting up DNS, set DNS on w1, w2, and mgmt to 17.16.1.12   



