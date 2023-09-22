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

