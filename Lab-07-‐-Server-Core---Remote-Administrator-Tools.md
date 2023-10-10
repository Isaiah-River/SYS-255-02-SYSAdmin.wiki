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

