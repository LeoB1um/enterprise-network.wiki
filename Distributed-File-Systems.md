This page should contain all the documentation on setting up Distributed File System

## dfs1   
IP/Subnet: 172.16.1.21/24   
Gateway; 172.16.1.2   
DNS: 172.16.1.12   
Backup DNS: 172.16.1.13   
Hostname: dfs1    

## dfs2
IP/Subnet: 172.16.1.22/24   
Gateway; 172.16.1.2   
DNS: 172.16.1.12   
Backup DNS: 172.16.1.13   
Hostname: dfs1   

# Setup Process   
* To Start, change the administrator password.   
* on each VM, start off by typing sconfig > 2 > and entering their respective hostname.   
* when it prompts you to restart, click yes.    
* after restart go back into sconfig and select 8. select the desired network adapter, in this case  1  
* then select 1 > select S for static > enter in the IP and subnet mask for the respective machine.     
* next, select 2 and enter in the two DNS servers     
* after this exit back to the main sconfig menu  
* now, select 1) Domain/Workgroup > D for domain  
* enter in the domain lll.local > enter > lll-adm and enter in the password, and restart  
you are now domain joined!  


# Promoting to a DFS Server
In some cases servers will not get recognised by server manager. If that is the case, all you need to do is add them manually.  \
To do this go into server manager, find `manage` in the top right corner and select `add server`.  

![image](https://github.com/user-attachments/assets/815a330f-67ed-4621-87de-ce76c59906be)

Once here we can import our servers via DNS. Put in the ip address or domain name (if the record is set up correctly) of the server that you want to add and if everything is cabled correctly it will show up in the menu below. Double click it and it will move to the menu on the right indicating that it is ready to be added. Once you have finished adding all missing systems press `ok` and they will be added to your server manager.  

![image](https://github.com/user-attachments/assets/9e684619-2e73-42f5-9437-ef4b1d1e8c28)

## Adding Features
### DFS management
For this we are going to be adding features through the `Add Roles and Features Wizard` found in the `tools` menu. 

First we need to make sure that our management system can control our DFS servers remotely. For this we need to install the feature `DFS Management Tools`. In the Wizard, select your management system, then navigate to:  \
`Features -> Remote Server Administration Tools -> Role Administration tools -> File Service Tools _> DFS Management Tools`

Then install

![image](https://github.com/user-attachments/assets/21651210-65f8-46ce-b96b-5cfabba76662)


### DFS promotion
To promote a server to a DFS server is really simple. 

Open the `Add Roles and Features Wizard`, select your DFS server, then give it the roles `DFS Namespaces` and `DFS Replication`. Also accept any features that the system tells you it needs. \
The roles can be found in:  \
`Server Roles -> File and Storage Services File and iSCSI Services -> (DFS Namespaces / DFS Replication)`

![image](https://github.com/user-attachments/assets/0f6929c0-fbeb-4c92-8780-6d695993c29a)


You will know if it has installed correctly when if you right click a newly promoted DFS server `DFS Management` is an option.

![image](https://github.com/user-attachments/assets/51c272ce-e55d-4fae-a75c-439517ba8e7a)

Rinse and Repeat these steps for all DFS severs on your LAN. 
