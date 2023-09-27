For today's lab we worked on setting up group policies, and familiarizing ourselves with organizational units. We started by going into active directory users and computers. After this I went into my isaiah.local domain and right click created a new organizational unit name "SYS255." Under this newly created OU, I made three more OUs, Accounts, Computers, and Groups. I then created three users, bob, alice, and charlie under the accounts OU.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/9fe75e67-af20-4cf2-b2de-bb0219419b94)

I then drag and dropped my wks01 computer to the newly created Computers OU. After this under the Groups OU I made a new global security group with the name "custom-desktop" and double clicked it and went to members to add the users bob and alice.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/024b61a0-7d64-4558-8d12-880015f349fe)

I then opened up Group Policy Management, and navigated to my SYS255 OU and created a new group policy object and called it sys255-desktop. After creating this I double clicked it to create a security filter to restrict users from applying or reading the group policy. I started by adding my recently created "custom-desktop" group and removing the authenticated users from the security filter, and adding Domain Computers.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/8315fb63-0713-404f-ad3a-7e7e3adc4417)

I then went to the delegations tab and set it so Domain Computers could not apply group policy.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/177cbfc6-a6aa-4a12-8a50-717105f557dd)

I then right clicked > edited my sys255-desktop group policy. I then navigated under user configuration and found Remove Recycle Bin icon from desktop.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b1d542b3-318b-4dd1-9b6b-73c80520e861)

I then double clicked this and enabled it.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/047aeeca-d179-440a-a082-a2aa8b7ba289)

After this I logged onto my wks01 VM with my newly created alice account. I was greeted by a desktop without a recycling bin and used the command gpresult /r to view my group policies and grabbed a screenshot.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/9bdb49ac-c81a-4a69-a9ac-650b464588f8)

After this I created a computer policy to disable the previously logged on users feature. I started by going into Group Policy Management and creating a GPO under my SYS255 > Computers OU. Similar to before I set the security filtering to Domain Computers, and removed authenticated users. I then went under computer configurations to find "Do not display last user name."

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3c61c0cb-042b-4b50-9c3c-babc35c0853f)

I then made sure to enable this policy.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/9d1fdcab-bb0b-47ad-9693-6277ca5a22f7)

After this I started an elevated command prompt on wks01 and used the commands gpupdate /force and then gpresult /scope computer /r. The first command updated the group policies, and the second one showed the applied group polices.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/638d2a77-f91f-43d4-9946-38ffc3f06a1d)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b4fff5cf-7fd2-4a40-bbbd-b3c528453556)

For the end of the lab I created a detailed plan for finishing my assessment on Tuesday in a timely manner. I started by creating a bookmark folder with links to all my assignments and tech journals split into five parts. After this I created the following diagram to lay out my various parts I have to complete for each part of my lab.

![SYSAdmin Assesment drawio](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/8349f418-cf43-4eb0-ae00-9207127ea574)
