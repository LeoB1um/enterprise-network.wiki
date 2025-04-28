# Systems
|System|IP|Description|
|------|-------|-------|
|[dc1](wiki/Domain-Controllers)|172.16.1.12|Windows Server 2019 Core|
|[dc2](wiki/Domain-Controllers)|172.16.1.13|Windows Server 2019 Core|
|[dfs1](wiki/Distributed-File-Systems)|172.16.1.21|Windows Sever 2016 Core|
|[dfs2](wiki/Distributed-File-Systems)|172.16.1.22|Windows Sever 2016 Core|
|[dhcp1](wiki/DHCP)|172.16.1.10|Rocky Linux 8|
|[dhcp2](wiki/DHCP)|172.16.1.11|Rocky Linux 8|
|[docker](wiki/Docker)|172.16.1.5|Ubuntu|
|[fw](wiki/Firewall)|172.16.1.2|pFsense Firewall|
|[mgmt1](wiki/mgmt1-config)|172.16.1.14|Windows Server 2019|
|[mgmt2](wiki/mgmt2-config)|172.16.1.20|Ubuntu|
|[util](wiki/Utility-machine-(the-nuke-box))|172.16.1.15|Rocky Linux 8|
|[w1](wiki/User-Machines)|172.16.1.100|Windows 10|
|[w2](wiki/User-Machines)|172.16.1.101|Windows 10|

# Requirements Verification Traceability Matrix
|Requirement|Description|Tests|
|-|-|-|
|1|Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.|[test](https://drive.google.com/file/d/17yWq4EmUAVMJIxt45tJv5pkkMyYiwpHE/view?usp=drive_link)|
|2|DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.|[test](https://github.com/user-attachments/assets/169367d1-5e9e-4188-86aa-2f28fa48b4b4)|
|3|MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.|[test](https://github.com/user-attachments/assets/f12bf6ba-8477-47a6-b9ba-5c3a12143c77)|
|4|Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util using an Ansible playbook|[test](https://github.com/user-attachments/assets/4724fa26-2bc5-4958-81d9-9bd15d23db59)|
|5|MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all windows systems to the domain and at least one of your Linux systems.|[test](https://github.com/user-attachments/assets/39726490-2590-49db-b4f9-d84fe7e37e38)|
|6|Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).|[test](https://github.com/user-attachments/assets/e6502d5a-4913-436e-b3a3-9e5356d8cb88)|
|7|Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)|[test](https://github.com/user-attachments/assets/64a2f09b-8fa2-47b2-b4dc-f127160eb7c2)|
|8|Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.|[test](https://drive.google.com/file/d/1dN_lwBuf5i6iav08_EWy673LcqxxSGHF/view?usp=sharing)|
|9|Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.|[test](https://drive.google.com/file/d/1a5zN2xQYw_K4Xqg7LoWm2ZykOqW_BhTp/view?usp=sharing)|
|10|Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.|[test](https://drive.google.com/file/d/1agxiA65DI5b4swo03AjUwVXtIT_9zHUU/view?usp=sharing)|
|11|Use Ansible to install an apt-package.|[test](https://github.com/user-attachments/assets/2864c67c-98cf-427c-b132-144c83dd9a33)|
|12|Use Ansible to install a yum package.|[test](https://github.com/user-attachments/assets/1c1ce42a-b0c1-4257-8e88-6cb2fb85521e)|
|13|Use Ansible to add a new Linux local user can be an SSH user or one with a password.|[test](https://github.com/user-attachments/assets/76422001-2c02-44dc-99d9-8512207ae4aa)|
|14|Use Ansible to add a new Windows domain user.|[test](https://github.com/user-attachments/assets/e940113b-c90a-4e04-8eb3-4d3f3c71232b)|   




# Network Diagram
## Milestone 1
![Enterprise Network Diagram Leo C  Triple LLL (2)](https://github.com/user-attachments/assets/a55e6ce0-872d-4d89-aed0-2c9220a49f1f)

## Milestone 2
![Network diagram sys265 final(1)](https://github.com/user-attachments/assets/3c98c271-caa9-4d5c-b7d7-83b666799a18)

## Milestone 3
![Network diagram sys265 final(2)](https://github.com/user-attachments/assets/3417ef65-f19a-4adb-aaeb-40435277e4a8)



