This page should contain all the documentation on setting up our management systems
# Configurations
### mgmt1
- Ip: 172.16.1.14/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12,13
- Hostname: mgmt1

### mgmt2
- Ip: 172.16.1.20/24
- Gateway: 172.16.1.2
- DNS: 172.16.1.12,13
- Hostname: mgmt2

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


# Group Policies
What are Group Policy Objects(GPO)? GPOs are a set of rules that allow admins on a network to control just about anything on a windows infrastructure at varying levels depending on where GPOs are linked. 

To start configuring GPOs, open the Group Policy Manager in your management system.  \
![{771FEB2B-9F10-4125-9568-A03BBBDFF789}](https://github.com/user-attachments/assets/1b85d275-0e41-45fa-80cb-ec2ec40cb24e)  \
It is important to note that there are two different types of GPO managers, a local and domain manager. For this we want to be working in the domain manager. (left part of image below)  \
![{AEDE1CEE-1C58-4DED-A234-485E588E1C1A}](https://github.com/user-attachments/assets/bf7f0188-0bbb-48a9-89e9-213b56f5efb7)  \



To start making a new GPO, right click in the location you want to link a new GPO and select "Create new GPO in this domain, and link it here"  \
![{C95C5FDC-F61F-4AB5-AD60-D8FBD1894731}](https://github.com/user-attachments/assets/c465de75-1e9e-4dc1-8683-b4096c31f2f7)

## Setting Organization default background
Using GPOs we can set the default background of systems in our domain. Start by right clicking the new GPO that you just made and selecting edit.  \
Then navigate to `User Configuration > Policies > Administrative Templates > Desktop > Desktop` and double click on `Desktop Wallpaper`.

![{81465284-3D56-490E-9453-DD99D0579053}](https://github.com/user-attachments/assets/4db81034-fc29-4456-8ac2-f0832e1ca9d1)

If you are configuring multiple systems, you will need to create a network shared folder but other than that all that needs to be done is to enable the policy and set the filepath to the image you want for your new background.

![{C2E72686-E480-4721-820A-D194517A2C04}](https://github.com/user-attachments/assets/e5d0e13f-e948-406b-a272-3d13a22b50bd)



## RDP between W1 and W2




