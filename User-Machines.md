This page should contain all the documentation on setting up Windows User machines
# Configurations
### Workstation 1
- Hostname: w1  
- Temp IP: 172.16.1.100/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12, 172.16.1.13
- Temp DNS: 8.8.8.8



### Workstation 2
- Hostname: w2
- Temp IP: 172.16.1.101/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12, 172.16.1.13
- Temp DNS: 8.8.8.8

# Initial Setup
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


# Post DNS Setup

Once your DNS servers are configured you can go back and replace the temporary DNS server that was put in place to test internet connection. Just follow the instructions from earlier to find the menu. 

Once we have a our DNS servers in place we can join our systems to our domain. 

To domain join a system, in control panel go to `System and Security > System`

Under `Computer Name, Domain, and Workgroup Settings` click the `Change settings` button.

![{7C51D577-C9EB-475B-A7E1-64AF931F465F}](https://github.com/user-attachments/assets/9d4db8aa-fa9f-4d49-80be-ffb6f388c5f4)

Once there click the `Change` button 

![{A01DE8CF-0972-4E55-BC90-C08B122EEB92}](https://github.com/user-attachments/assets/4fed5c54-bfcd-4b8c-8f1a-154e5ae6bcbe)

Then Add your domain and continue through the following windows prompts.

![{F771030F-9699-401E-9985-85957FB966B0}](https://github.com/user-attachments/assets/fa28ced5-5df5-4bec-8c20-14d6a4727de1)

Do this for w1 and w2.
 