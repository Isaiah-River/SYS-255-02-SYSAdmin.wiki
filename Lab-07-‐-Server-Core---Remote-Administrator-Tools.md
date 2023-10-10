Today's lab involves setting up a file server virtual machine continuing to build from the environment we created through our assessment. I started by creating a snapshot of my unconfigured VM, and then cabled the ethernet. After this I started the computer and set the password for my fileserver using the password `KWPWG501!`. I then needed to configure my VM. To accomplish this I used the command `sconfig`, which gave me a configuration menu.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/364e14b3-0030-41e5-8acc-cd6167142b68)

I then updated my hostname to `FS01-isaiah`, domain, IP, default gateway, DNS as seen below.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/a20d9167-971f-429a-9868-b59c19790a83)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/32b55f5e-0b28-48f5-b6cc-7e27b36cb156)

After a restart, I pressed escape to sign in as another user, and logged into my isaiah.river-adm account, and went back to sconfig to screenshot a deliverable for the lab. After this I signed into my AD02 VM and went to add the File Server Resource Manager Tools feature. I did this by going to Server Manager and then the add roles and features wizard, and continuing until I skipped over server roles, and into the features tab. Here I went under `Remote Server Administration Tools > Role Administration Tools > File Services Tools > File Server Resource Manager Tools`. After installing this, I navigated back to Sever Manager, and right clicked All Servers to add a new server. Here I searched for fs and found my FS01-isaiah VM and added it. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/7e14d04a-c79a-4d27-b530-9b4cdcfe48ce)

I then navigated to Active Directory Users and Computers, and under my isaiah.local domain created the organizational unit `SYS-255` in which under I created three more OUs, `Computers`, `Users`, and `Groups`.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/8e6075d5-c5be-4f98-92b0-7ae2b0b5a2a4)

I then added a new global security group to `Groups` named `Sales-Users`.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3386774f-0366-4776-aa24-6e8e85706713)

Then under my newly created `Users` OU I made the two users `Bob` and `Alice`.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/42bfecbb-371b-4991-a3b4-400f13f253df)

After this I added `Alice` to the `Sales-Users` group.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/a26665fb-21c7-44fd-b050-4b5fe226118d)

After this I went back into Server Manager, and right clicked my FS01-isaiah computer and clicked Add Roles and Features, I then navigated through the wizard to Server Roles, and found and enabled File Server and File Server Resource Manager under `File and Storage Services > File and iSCSI Services`. After installing this I went to my FS01-isaiah VM and ran the Net Shell command `netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/395e8df6-2451-4e63-8534-c79568aa7030)

I then navigated to the File and Storage Services, and under FS01 clicked File Server Resource Manager, and took a screenshot for a deliverable.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/80f04f1d-4356-4fef-b898-719609de95f8)

I then went to Shares under Server Manager, and created a new share with the SMB Quick Share option. I then customized the Share path to FS01, set the share name to Sales, and customized the permissions to allow full control for the `Sales-Users` group, and removed access for everyone else.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/a8f9c0f5-532d-48bf-835c-09f0d62a0a25)


