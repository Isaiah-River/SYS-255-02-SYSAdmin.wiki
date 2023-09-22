For this module we worked on familiarizing ourselves with Linux file permissions. I started by remote connecting to my DHCP computer, and using the command awk -F: '{print $1}' /etc/passwd to get a clean list of all the user's currently on the system.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/04fd02d5-327a-49d5-a61f-1e392e17ce90)

I then used the command sudo useradd NAME to add the users Bob, Fred, and Alice.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/9e2aaac7-5112-45e3-b58e-cb85bb478935)

I then gave each of these accounts passwords with the command passwd Bob.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3986e2d3-287b-47ef-9d92-1e20fad7bb6f)

After this I looked at the directory for Alice by navigating to home using /ls home then ls -ld /home/Alice to see the user permissions for the directory.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/9395fc18-644e-46c8-bf8b-d1c7e19eb408)

I then created the groups marketing and management using the command groupadd NAME and then the command usermod -aG accounting NAME to add users to the appropriate groups. In my case I added Bob and Fred to the marketing group and Alice in the Management group.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/62148719-cc8d-405b-bf47-67a10d96bfc5)

I then navigated back to the root folder, and made two directories using  the command mkdir /DIRECTORYNAME.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3a188d0b-5690-45a6-9604-1bdfa9dbdffc)

I then navigated to the newly created marketing folder and created a file using the command touch newproducts.txt

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/8bbd586b-8041-4cbf-85d9-60f6fb4ba78a)

I then changed the group for the marketing directory by using the command chgrp marketing /marketing.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b375a1bf-b707-4937-8ee3-e9d3353d0e01)

I then repeated this step for the /management directory. After this I modified the access mode of the /marketing directory so that others could not read, write, or and execute using the command chmod o-rwx /marketing/.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b3348611-971b-426c-af28-bc90c42d05c7)

After this members outside the marketing group, like Alice, were unable to access the file newproducts.txt, while Bob and Fred, who are in the marketing group, could. However neither Bob nor Fred could write this file.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/2a6e49ff-8428-4f66-9fb2-3d054922c146)

In order to resolve this issue and solve the other file access control issues, I had to change the access mode of the file and directories using the command chmod and change ownership of files using the chown command.

**chown** - Used to change the ownership of a file. Example : chown username filename - this would change the owner of filename to username

**chmod** - Used to change the access mode of a directory or file. Example : chmod u+rwx /directory/filename- this would allow the owner of filename contained in directory to be able to read, write, and execute.

Using these commands I set the marketing directory to allow individuals to read, write, and execute within the directory, and others to not have access at all. I repeated this for the management directory. I then set the ownership for newproducts.txt to Fred, and modified its access mode to allow those in the group to read and execute, but not to write, and the owner to be able to read, write, and execute, while others could not access it at all. I then went to the bobreview.txt in the management group and set it so that users in the group could read, write, and execute, while others could not access it (though they did not even have permission to access the directory). I also set the group ownership of newproducts.txt to the marketing group, and the group ownership of bobreview.txt to the management group. Below I've attached screenshots of the various access modes of the files and directories.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/cd220865-ed45-4155-aab6-a5c8981fa6b9)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/2dce18ff-1fd9-43c4-9d5b-5bcbb961e30a)

