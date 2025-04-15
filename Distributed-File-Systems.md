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

