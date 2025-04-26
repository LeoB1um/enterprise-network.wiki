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

### Creating a Namespace.

A namespace is a logical location on your network that allows you to organize information on a network. It maps human-readable names to actual resources. 

To set one up on our network start by opening DFS manager. Then select `New Namespace` in the menu on the right or by right clicking on DFS management. 

Once in the Wizard:
- Select one of the DFS servers for the new namespace. Hit next
- Set a name for the Namespace. I named ours `Systems`. Hit next
- Select `Domain-Based` if not already. Hit next
- Review and finish

If you click on the namespaces tab it should look like this:

![image](https://github.com/user-attachments/assets/755b0305-0231-46b5-b923-642067318462)

Now lets add some folders. Start by right clicking on the new namespace that we just made and select `new folder`. This will open a new window which will let you set the name of the new Folder and where you want have it be stored. 

First folder config:

- Name: Profiles
- Folder Targets:
  - \\DFS1\Profiles$
  - \\DFS2\Profiles$

To add a folder target press the `Add` button to make a new shared folder. If it doesn't already exist on the system you will be prompted to add it. You will also be prompted to set a location for it on the system you are targeting. 


The `$` makes it a hidden folder. 

Prompt for new folder  \
![Warning about adding a new shared folder](https://github.com/user-attachments/assets/8cf56fef-8071-4d24-b449-25ecc867dffc)

Config for new folder  \
![Creating a new share and specifying the location its to be stored in](https://github.com/user-attachments/assets/c49ed748-ae72-4fa8-8776-88153daf41cb)

Once you have both folder targets, press `OK` to continue. DFS managment will prompt you to make a replication group. Press `Yes`.

![image](https://github.com/user-attachments/assets/f8028dc5-15ac-4588-b3f0-fb58286f12ab)


This will open the Replication Wizard.

![image](https://github.com/user-attachments/assets/386889bc-3f8a-45a5-95ac-2884d051aaea)


What we are going to be configuring are: 
- Primary member: DFS1 (If a system has data on it, select that one but since these are new it doesn't really matter) 
- Setting the Topology to: `Full Mesh`
- And setting the bandwidth as needed
  - For now we can leave it as full
- Then Create

> Anything not mentioned can be just left as default.
> Also create a 2nd folder for the GPO in the next step named Homes$

![image](https://github.com/user-attachments/assets/1014325e-867b-4701-b31e-1e1ea81068c9)


### Using our DFS servers

Now that we have our Shared Drives we can use them to move data off machines and onto a remote server using a GPO. 

On our management system, search for `Group Policy Management`. 
> Use the Domain manager, not the local manager.

In the GP Manager link a new GPO to the OU(Organizational Unit) you want it to control. This is done with a `right click` in the location you want it to be in and then selecting `Link new GPO...`.

Once the GPO is linked, right click and select `Edit`. 



Press Windows + R, type services.msc, press Enter.
Make sure these are running and set to Automatic:
-    Function Discovery Resource Publication
-    SSDP Discovery
-    UPnP Device Host
-    DNS Client


![image](https://github.com/user-attachments/assets/20f9ee10-2ddf-4682-815a-4e7aac09c420)



