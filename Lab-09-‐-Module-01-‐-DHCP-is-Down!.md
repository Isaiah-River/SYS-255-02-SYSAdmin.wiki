# Main Lab
### Overview
My DHCP server has been stolen! This module focuses on resolving this issue and moving my DHCP server to my Windows fs01-isaiah VM.


**Objectives:**

* Deploy DHCP on a Windows member server that works EXACTLY the same as the old server did.
### Part 01 - Temporarily Assign Static IP to wks02-isaiah
When I opened up my wks02-isaiah VM I was greeted with a lack of internet as seen below.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/ae8e1976-e9f6-4fc7-a8e5-10f598d41448)

I started my fix by reassigning a Static IP to WKS02 so that it is able to communicate with the web and server. In order to do so I went into my IPv4 properties and changed them back to static settings similar to what I had prior to setting up DHCP.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b525c55e-a180-45f6-b7b5-93657f180f27)

I then set up a new A record in DNS manager pointing to to the new IP for wks02-isaiah.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/f14b3cea-a27e-4076-af76-b899f13cbc7e)

After this I was greeted with a working internet connection.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/f60453f7-1401-46e9-bb54-f32cbaaf1e9a)

### Part 02 - Installing and Configuring the DHCP Server in a Workgroup

Now that I've resolved the lack of internet temporarily on wks02-isaiah, it was time to install and configure my Windows DHCP Server. In order to install it I used the command `PowerShell` to open up PowerShell on fs01-isaiah, after this I ran the command `Install-WindowsFeature DHCP -IncludeManagementTools` to install DHCP services.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/7b7eb481-ecfc-48cc-ad2a-b5310cd9f07f)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/24191cca-2a20-43df-8858-eeb7969b8341)


### Part 03 - Authorize the DHCP server in Active Directory

### Part 04

***

# Further Research