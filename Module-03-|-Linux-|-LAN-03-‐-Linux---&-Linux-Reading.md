#  Lab 03 - Linux



Prior to the lab, however, we need to get some things done including, config the Network adapter from WAN to LAN. 
1. when turning it on > Follow up by config the IP + Give it a hostname. "DHCP01-Lorena" W/ IP address of 10.0.5.3 
Use the _nmtui_ --> edit connection to IPv4 and Manually 

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/d4992233-783b-4f21-b8ee-c5e380216d41)


>  In the dhcp01-Lorena 

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/56827234-4c5e-4caa-937a-299c94fdb021)



* Config the following: 

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/e9352f6e-4e2e-4a8f-baf6-26c746eadc08)


![image](https://github.com/lorena-castillo/sys_255/assets/90153977/1ef868a5-6b75-4506-97f2-f3d5c1a5d0dd)

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/40d0582c-c6a8-4796-b726-91d0deb123a1)

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/473bb70a-37bf-4685-a3ac-23cdada193d4)
 


> Adding a privileged user


![image](https://github.com/lorena-castillo/sys_255/assets/90153977/733dcf61-ccad-4d1f-94c9-3c186861cd6f)
1. in order to add user privilege 
> root (Domain user)

> usermod lorena

> password {add your password}

> usermod -aG wheel lorena



***



## Networking Test
If you did everything right, then you should be able to ping systems inside 10.0.5.0/24 and outside (SYS255-WAN) of your network.

- add A & PTR records by using server manager in AD01-lorena 

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/ef5f884f-2015-42bd-96ac-46974ba2c058)

***


###  Deliverable 1.  Login as the named user (not root!) and attempt to ping google.com, ad01 and fw01.  Provide a screenshot similar to the one below that shows the three successful pings.

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/d3805c4a-d471-4258-866e-ee45bba69215)

Something that I had trouble was that when pinging the Ip address would work however when pinging the fw01-lorena  & ad01 in order to pingin them I need to use 
DNS Name : fw01-Lorena.lorena.local


### DNS : Deliverable 2.  Using WKS01, Provide a screenshot showing the successful ping using dhcp01's hostname only (leave off yourname.local)

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/535c0c22-dcf6-49a4-abeb-a5ff3354b8e7)


### Deliverable 3.  Provide a screenshot that shows a successful ssh session as your named Linux user from wks01:
![image](https://github.com/lorena-castillo/sys_255/assets/90153977/5e3dcde9-c020-40cd-aaab-de026c2a237a)

### Deliverable 4:  Provide the first 10 commands recorded in your history file:

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/c96fa7d4-55e4-404e-b3bf-5a3d13eae98d)




`Getting around and sudo`

> When you login via SSH or locally, you land in the logged-in users home directory (~).  The pwd command shows you this.
* pwd = Show the present working directory
* cd/home =change to the home directory
* ls = Lis the the content 
* cd .. = parent directory using "cd" to see the directory structure .
* ls -l =  long listing of files and directories with ls 
* man hier =  manual page indicating what each directory in the file hierarchy is used for
* cd (~)/"Tilde" =    shortcut to go to the home directory ~
* mkdir = Create a directory   [in this case we will make one called "sys255"], cd sys255/ = to change and head from current dir to sys255/ 

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/40424c13-f33f-4cc5-82d1-1ff0d85af6ae)

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/edffbac6-b6b5-4d83-aaac-efbd992c3c7b)


### History 

* Hidden Files:  Go to your home directory and do a normal ls.  Follow that by the ls -la command.  This command lists those hidden files (those that start with a period.)
* View .bash_history (if it is missing, logout of ssh and log back in again).

![image](https://github.com/lorena-castillo/sys_255/assets/90153977/9fb70958-1fcd-490b-8a0f-f59f2d6235c1)


### Deliverable 5.  This is a two part question:

1. What security implications does this file represent?  List at least one pro and one con.  
“.bash_history” - stores a record of the commands users have run in the Bash shell. A tool for remembering and reusing commands, but you need to be cautious about what it stores and how it's managed, especially for security and privacy reasons, Theres benefits are that it helps users remember and reuse commands, which saves time and prevents mistakes.However the bad about it is that it can only store a certain number of commands, so older ones can be deleted.
What command is used to clear bash history?
- In order to clear your history what can be done is 
“history -c && history -w” would clear your history completely 

I tried it on my machine and it worked well. 




