This page should contain all the documentation on setting up the Firewall

# Firewall Config
- WAN: 10.0.17.125  
- IP: 172.16.1.2  
- Hostname: fw   
## Firewall Setup    
select 1) Assign Interfaces > Set WAN and LAN > Select 2) Set interface > set Ip addr > subnet /24 > leave IPV6 > No DHCP and HTTP  
Done!  
Make sure it looks like this:  
![Screenshot 2025-04-01 115543](https://github.com/user-attachments/assets/8df53360-e350-4355-b067-ea7d17dd61eb)
Then use a web browser on w1 to finish setting up fw using a web browser. On w1 go to https://fwWANip and use the setup wizard to set DNS on fw to 8.8.8.8 and uncheck block private networks from entering via WAN. The login for pfsense by default is admin, pfsense. 

