For this module we worked on familiarizing ourselves with Linux file permissions. I started by remote connecting to my DHCP computer, and using the command awk -F: '{print $1}' /etc/passwd to get a clean list of all the user's currently on the system.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/04fd02d5-327a-49d5-a61f-1e392e17ce90)

I then used the command sudo useradd NAME to add the users Bob, Fred, and Alice.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/9e2aaac7-5112-45e3-b58e-cb85bb478935)

I then gave each of these accounts passwords with the command passwd Bob.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3986e2d3-287b-47ef-9d92-1e20fad7bb6f)



