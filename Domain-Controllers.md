This page should contain all the documentation on setting up domain controllers
#Configurations
## DC1
- Ip: 172.16.1.12/24   
- Gateway; 172.16.1.2   
- DNS: 127.0.0.1   
- Backup DNS: 172.16.1.13   
- Hostname: dc1  

### Ip setup 
On DC1, Sconfig, setup each box with their respective configurations  
### Domain Installation   
Run the following commands: 

```
Install WindowsFeature AD-Domain-Services -IncludeManagementTools  
Install ADDS-Forest -DomainName domainexample  
```   
After setting up DNS, set DNS on w1, w2, and mgmt to 17.16.1.12   



## DC2
- Ip: 172.16.1.13 /24 
- Gateway; 172.16.1.2   
- DNS: 127.0.0.1   
- Backup DNS: 172.16.1.12   
- Hostname: dc2  

In mgmt1 set up ADDS for dc2, in server manager, manage, add roles and features, select dc2 as the server to add to, then select active directory domain services and install.

Next add dc2 as a domain controller. Go to the notifications after install and select promote this server to a domain controller.
Select the options from the following screenshots, replacing the domain name and users with the ones you set up. Anything not shows leave as defaults.

![image](https://github.com/user-attachments/assets/757957b6-1ead-426f-b572-dea8709d267a)
![image](https://github.com/user-attachments/assets/661c6b34-270f-4a49-9551-7ef610b5a5da)  \
To check if install was successful look in AD users and computers. Then in the DNS manager, add a forwarding address for the other ADDS system using its ip address. This makes it so systems using dc2 as a backup will be able to switch to it if dc1 goes down.

 



