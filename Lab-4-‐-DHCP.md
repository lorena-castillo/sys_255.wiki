Module 04: DHCP

***SSH from AD01 -> DHCP01

* Disable IE Enhanced Security Configuration
* **config PuTTY**
*  In order to pull down PuTTY from the internet, you will want to disable IE Enhanced Security Configuration on Server Manager as shown below

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/9eddc371-b464-4386-9fd8-7d52af02833a)

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/f8c3c653-a981-4f09-943d-e10847653c73)

### PuTTY: 
1. File Explorer > This PC > Disk :C > Program Files > Internet explorer > “iexplore”  
After that you can search “Putty download” > then you should be good by then .

**Connect via PuTTY**

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/3e78f66d-9839-4d17-9851-afa035396bd0)

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/75debe7e-e1ab-41f6-89e0-50cea22b21dd)


**Install DHCP Services**

`going to use the yum update manager to install DHCP on this server with your elevated user. 
`

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/617e2d50-dea2-4eba-b626-9e2dab214289)

**Config DHCP Services**
Become the system user for a brief period of time using the sudo -i command, and then open the dhcp configuration file using the vi or nano text editor (nano may be easier, but at some point you will need to learn vim so we will use it).


