To start this lab we began by confirming our ping to champlain.edu still works on our workstation VM.
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3fbd722f-ca8d-4b15-825b-58dd603746a2)

I then configured the AD01 computer to have an ethernet cable.
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/8431e442-3dd5-4548-b807-4d9e2d4ebade)

After this I renamed the computer to the naming convention used, in this case ad01-isaiah.
![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/cfa57764-0daa-48d8-af95-ffd890a0a7a8)

I then created a new local administrator account using a similar process as Lab 01, and then added it to the ad01-isaiah\Administrators group

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/c77172a0-5744-40f5-bf56-c87aa6b6e611)

After this I configured my IPV4 for my ethernet connection. Initially I ran into an issue where I had two ethernets showing up. The reason for this is I had added the ethernet adapter to AD01 without removing the WAN connection. 