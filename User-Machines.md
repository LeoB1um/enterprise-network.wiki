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
The setup for both of these machines is much the same and follows the same steps.\
To start open control panel and go to:

`Network and Internet > Network and Sharing settings > Change Adapter Options`



Once here you can do two things to continue.

A) Double click on the network adapter that you are configuring and select the properties button in the status menu that should open \
B) Right click on the network adapter that you want to configure and select properties.  
>Both routes get you to the same place, there's just a couple of ways to do it. 

Once you get to the properties menu fill out the config as needed (IP, Subnet, Default gateway, and a temp public DNS server). 

![image](https://github.com/user-attachments/assets/f2541387-9ee0-4910-99bf-74b607e7aee9)   

Repeat these steps for both machines.

