The goal of this lab is to get our DHCP virtual machine set up and running DHCP services, and configuring our WKS virtual machine to automatically obtain its IP through our DHCP server. I began by remote accessing into my DHCP virtual machine with my AD virtual machine. After this I used the command sudo yum install dhcp to install DHCP on the server. I then used the command sudo -i to become the system user, and then used vi /etc/dhcp/dhcpd.conf to open the DHCP configuration with vim. After this I configured the configuration file as seen below.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/bcb536bc-28eb-46a5-bf8b-1fc53fa60c28)

I then used the command :wq to save and quit vim. I then use the command systemctl start dhcpd to start my DHCP service, and then used the command systemctl status dhcpd in order to check the status.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/31e697ff-af3c-4126-bd61-083f739e3e18)

I then used the command systemctl enable dhcpd in order to allow DHCP to run on bootup.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/a73d5d91-e56b-44dd-b5ef-20c8f8ed585f)

After this I needed to configure my firewall in order to allow incoming DHCP requests. The command firewall-cmd --list-all shows the configuration for the firewall.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/6c70e434-344e-45f7-a1df-42420c3ed1cc)

I then used the command firewall-cmd --add-service=dhcp --permanent to permanently add DHCP to the services allowed through firewall. I then used firewall-cmd --reload to refresh my firewall. After this I checked the configuration of the firewall to see that I've added DHCP to the services.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/6114e2d1-fcc0-4569-aaeb-40b9ee0f1e5e)

Now that I've installed, configured, and allowed DHCP through the firewall, I went to WKS virtual machine, and set my IPv4 configuration to use dynamic addressing.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/59319eb5-37ee-4d69-b43d-b4692a7b9878)



