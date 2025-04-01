This page should contain all the documentation on setting up our management systems
# Configurations
## mgmt1
- Ip: 172.16.1.14/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12
- Hostname: mgmt1
## mgmt2

# Setup
### Ip Setup
Just like w1 and w2, Network > Internet settings > Change Adapter Options > IPV4 > edit the settings to the respective machine  

### Domain Setup
First, Join w1, w2, and mgmt1 to the domain and set the hostname by going to: this PC > properties> change PC name and domain > sign in with domain admin account  
next, go to Server Manager> Install Roles and Features > and install the following roles: 
![image](https://github.com/user-attachments/assets/e93405f0-eaf6-4a1c-82a0-731edf77b2c1)   
then, add dc1 as a server using server manager. Right click All Servers > add server   
![image](https://github.com/user-attachments/assets/26a0735e-cd0e-4509-b8a1-dd6f5737b0ef)   
Using the Active Directory Users and Computers server manager tool, create a user and an admin. 
make sure to add them to the admin and domain admins groups using the properties of the user. 
Example: 
![image](https://github.com/user-attachments/assets/4596834f-b53b-41e2-b978-658d31c5ae01)   
now, Setup DNS on dc1 via mgmt. Server Manager > Tools > DNS > set Forward and Reverse lookup zones for your systems  






