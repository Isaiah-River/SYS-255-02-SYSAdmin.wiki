To start this lab we began by confirming our ping to champlain.edu still works on our workstation VM.
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3fbd722f-ca8d-4b15-825b-58dd603746a2)

I then configured the AD01 computer to have an ethernet cable.
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/8431e442-3dd5-4548-b807-4d9e2d4ebade)

After this I renamed the computer to the naming convention used, in this case ad01-isaiah.
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/cfa57764-0daa-48d8-af95-ffd890a0a7a8)

I then created a new local administrator account using a similar process as Lab 01, and then added it to the ad01-isaiah\Administrators group

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/c77172a0-5744-40f5-bf56-c87aa6b6e611)

After this I configured my IPV4 for my ethernet connection. Initially I ran into an issue where I had two ethernets showing up. The reason for this is I had added the ethernet adapter to AD01 without removing the WAN connection. After this I restarted the VM and tested if I had external connectivity by pinging google.com.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/43ded46d-52a6-4435-8727-5ead71a135c3)

After confirming I was able to ping google.com, I opened server manager and under "Manage" clicked add roles and features. I went through the installation wizard and selected to add the Active Directory Domain Services under the server roles tab. Towards the end of the installation I choose the restart destination server option and confirmed. After this I confirmed that I did indeed change the hostname of the computer. After I reconfirmed this, I configured the server to be the primary domain controller by clicking the yellow sign, and clicking promote this server to domain controller. When going through the installation, I made sure to change the deployment operation to add a new forest named isaiah.local, and provided a DSRM password that could be used if things went wrong. After a long reboot, I logged into my new AD Administrator account using the credentials ISAIAH\Administrator. When I logged in I confirmed that my DNS for my ethernet had changed to 127.0.0.1, the local loopback adapter for ad01, and that DNS queries that are not being handled locally are being fowarded to my firewall, fw01-isaiah.
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/fdf70691-acfb-4e99-99f6-c0cb077c43ea)

I then tried pinging my firewall by IP and name to show that my DNS is not capable of resolving by name.
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/fcbd838e-cb7d-4c50-9807-07973d3b19fc)

After this I navigated to DNS Manager, and under Forward Lookup Zones clicked "New Host (A or AAAA)." I then named it to my firewall, fw01-isaiah, and set its IP to 10.0.5.2, and checked the "update associated pointer (PTR) record" box. After checking through a warning message, I navigated to the "Reverse Lookup Zone" in DNS Manager, and added a New Zone. After going through the wizard I set the Network ID to 10.0.5, then went back to my newly created forward lookup zones, and unchecked and rechecked the "update associated pointer (PTR) record" box. After this I navigated to Active Directory Users and Computers, and added a new User with the name isaiah.river-adm, and than added the account to the group "Domain Admins." After this I created another account without the administrative privileges with just the credentials of isaiah.river. I then navigated to my ws01-isaiah VM to change the DNS to our newly created AD DNS server so that it is not going directly to the firewall. After this I went to command prompt and tried pinging my firewall by name, which it could not find, and then used nslookup on the address 10.0.5.2, and then ran ping on fw1-isaiah.isaiah.local in which I got a response. 
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/89b93fae-6e80-4b16-bac2-a8bfddd9101c)

Initially ran into a slight issue where I misnamed my firewall as fw1 rather than fw01, which is something I will have to look into fixing. After this I went into the system settings of my workstation VM and tried to change my domain. At this point I had issues where I was unable to find the domain "isaiah." Not knowing where exactly I went wrong I had to revert to previous snapshots and retry this whole lab.