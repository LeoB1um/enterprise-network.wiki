This page should contain all the documentation on setting up Windows User machines
#Configurations
## Workstation 1  
- Temp IP: 172.16.1.100/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12
Hostname: w1

## Workstation 2
- Temp IP: 172.16.1.101/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12
Hostname: w2

# Setup
Network > Internet settings > Change Adapter Options > IPV4 > edit the settings to the respective machine   
w1 example: 
![image](https://github.com/user-attachments/assets/f2541387-9ee0-4910-99bf-74b607e7aee9)   

Repeat these steps for w2, then move on   
### Finishing FW setup
Next, go to w1 and finish setting up the fw using a web browser.   
go to https://fwWANip and use the setup wizard to set DNS.  
*use 8.8.8.8 for DNS 
* uncheck block private networks from entering via WAN
* Login is admin,pfsense
Done!

Once your domain is set up join the domain and set the hostname via this pc, properties, change pc name and domain, and sign in using the domain user which at this point should be administrator.

