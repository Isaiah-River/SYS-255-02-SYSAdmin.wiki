The goal of this lab is to get our DHCP virtual machine set up and running DHCP services, and configuring our WKS virtual machine to automatically obtain its IP through our DHCP server. I began by remote accessing into my DHCP virtual machine with my AD virtual machine. After this I used the command sudo yum install dhcp to install DHCP on the server. I then used the command sudo -i to become the system user, and then used vi /etc/dhcp/dhcpd.conf to open the DHCP configuration with vim. After this I configured the configuration file as seen below.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/187ac3b4-73c0-4664-bc73-ac65adb47679)

I then used the command :wq to save and quit vim. I then use the command systemctl start dhcpd to start my dhcp service.