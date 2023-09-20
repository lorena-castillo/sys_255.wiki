Today we will be taking a look at the ad01-{Name} VM machines as well as the DNS as we begin to configure it : 

1. Host and Network Configuration- Using " Local Server Manager" to configure changes as the following 
-> IP address , Netmask , Gateway , DNS 


Deliverable :*On AD01, find the Active Directory Users and Computers App, and provide a screenshot showing that WKS01 has been successfully added to the domain.*

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/5c183593-647e-432f-82a5-abc8a8451166)

Deliverable 02 : On AD01, select the two new users you have added and provide a screenshot.

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/b776ee32-f675-4747-9d50-1b3c0a477fb7)


Deliverable 03 : Using powershell on wks01 will nslookup , whoami , hostname 
* nslookup 10.0.5.2 (this will perform a reverse dns query)
* nslookup fw01-yourname (this will query by host name)
* nslookup yourname.local (this will find the domain's DNS server)
* whoami (this will show that you are logged in as DOMAIN/User
* Hostname (this will show the name of your workstations

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/98cf508b-1475-4d8b-a36d-9344273e435a)

