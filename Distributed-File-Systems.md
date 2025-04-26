# Config
### dfs1   
IP/Subnet: 172.16.1.21/24   
Gateway; 172.16.1.2   
DNS: 172.16.1.12   
Backup DNS: 172.16.1.13   
Hostname: dfs1    

### dfs2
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

In GPO there are 3 things that need to be set.  \
The first 2 are in the same location.

In `Computer Configuration -> Policies -> Administrative Templates -> System -> User Profiles`:

1. Find: `Set roaming profile path for all users logging onto this computer` 
- Set to Enable 
- Give a roaming path as follows
  - `\\domain.local\path\to\share\%USERNAME%` \
Example: `\\lll.local\Systems\Profiles\Users\%USERNAME%`

> Replace `path\to\share` with the path to your share 

![image](https://github.com/user-attachments/assets/c668e712-105e-42c3-9499-c8aafe75fb84)


2. Find: `Set User Home Folder`
- Set to Enable
- Set location to `On the network`
- Set a path to your share
  - `\\lll.local\Systems\Homes\%USERNAME%`
- Set an Unused Drive letter.

![image](https://github.com/user-attachments/assets/fb842433-f99a-417d-9b47-aa95ae2e1b05)

***

The Second location we are going to go to is `User Configuration -> Policies -> Windows Settings -> Folder Redirection`

In here select one or two not too critical folders, like Documents and/or Desktop and select properties. 

What we need to set in properties is as follows:

1. Set Settings: to `Basic - Redirect....`
2. Select: `Create a folder for each user...`
3. Set a root path: `\\lll.local\Systems\Folders`
   - It will auto fill additional information automatically when a user logs in. 

![image](https://github.com/user-attachments/assets/1384f54f-d881-455e-8605-457a3456313c)

Now that this config is done remember to run `gpupdate /force` on your systems. It may need to be done only on one system in domain or on all systems (not sure on this part). Running it multiple times won't hurt, but the larger the GPO the longer it takes. 

![image](https://github.com/user-attachments/assets/20f9ee10-2ddf-4682-815a-4e7aac09c420)



## Permissions and other Config
### Network and Computer Sharing 
While the GPO is now setup properly permissions and other configs still need to be set to make sure that everything runs smoothly.

Firstly, Network and Computer sharing needs to be enabled on **W1**, **W2**, and **MGMT1**. Windows 10 machines tend to be easier so start with MGMT1. 

To configure this on windows you need to navigate to `Control Panel -> Network and Internet -> Network and Sharing Center -> Advanced sharing settings`. Here it is possible to set whether you want network discovery on or off. We need it to be `ON` for our purposes. 

This can sometimes be a stubborn process and not work with you so make sure to check and see if when setting something, it actually stays set. If it doesn't stay in the `ON` position you can try the following:

Press Windows + R, type services.msc, press Enter.  \
Make sure the following services are running and set to Automatic:
-    Function Discovery Resource Publication
-    SSDP Discovery
-    UPnP Device Host
-    DNS Client

The same process applies for our Windows 10 boxes.

***
### Windows folder permissions

Open the file share in file explorer, right-click desired folder and check `Properties -> Security`. In here ensure that the correct Groups or Usernames have the correct permissions to access the folder. 

***
### Local DFS permissions

Here we go:

To start we want to go back to DFS1 & DFS2. On them we will need to run the following commands to add firewall rules which will enable important ports and remote configuration for another important step. 

The list of commands are as follows:
> Running on DFS1 and 2

```
# Enables File and Printer sharing, Important for box-box communication, like ICMPv4 (ping)
Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"

# Enables the suite of remote access tools that we need to control folder permissions on DFS1 & DFS2
Enable-NetFirewallRule -DisplayGroup "Windows Remote Management"
Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"
Enable-NetFirewallRule -DisplayGroup "Remote Scheduled Tasks Management"
Enable-NetFirewallRule -DisplayGroup "Remote Service Management"
Enable-NetFirewallRule -DisplayGroup "Remote Volume Management"
```
<p>



</p>

THEN, on `MGMT1` search for `Computer Management`.

![image](https://github.com/user-attachments/assets/54008e2d-7a00-4676-924c-c295ec6de899)


In computer management, Right click on `Computer Managment (local computer)` and select `Connect to another computer`

![image](https://github.com/user-attachments/assets/e7ee85d5-96ea-48fb-8a9c-63a61487c366)

Select Either DFS1 or 2. You can use the **Browse** button and Domain Names that we setup before to select. 

Then for each of the shares that you are using, `Right click -> Properties -> Share Permissions`. Here you can add other groups for more accurate control over who gets what access to our shares but for our purpose we are just going to give everyone all the permissions. Repeat this for all shares/folders you are using to do DFS replication with. 

![image](https://github.com/user-attachments/assets/c9e16923-2c94-4cd7-a956-2308193a87d2)



