# Main Lab
### Overview
Web02 has been replaced with Blog01. My job is to a new server and install blogging or content management software of my choice on it.

**Objectives**

* Configure Blog01
* Install a blogging or content management software on Blog01.

***

# Part 01 - Configuring Blog01
With my Web02 VM gone, I had to configure my new Blog01 VM. In order to do this I started by first wiring my ethernet for my VM. I then booted the computer up and used the command `nmtui` to open the Network Manager. Here I set the hostname of my computer(`blog01-isaiah`), the IPv4 Address(`10.0.5.20/24`), the default gateway (`10.0.5.2`), the DNS server(`10.0.5.6`), and the search domain(`isaiah.local`).

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/35751b39-fe1c-419a-974e-6337de5c5d28)

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/976c6d6d-9f1a-4f67-84c8-1a8d9ae0f6c2)

After configuring these, I created a new administrator user using the command useradd isaiah to create the user 'isaiah'. I then use the command passwd isaiah to set a password for the account. I then needed to give the account administrative privlages with the command usermod -aG wheel isaiah.

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/feed6123-1540-4222-8d30-7189b7259c53)

After this I logged into the adm02-isaiah VM, launched DNS manager, and created A and PTR records for web-01-isaiah.

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/4618efc0-f2b1-4dfa-8bbb-11f41437432f)

I then restarted my VM and confirmed that I had connectivity to the server. 

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/67016438-9318-4372-a8e4-605f7bd1c5e1)

I then went to disable the ability SSH into root. I used the command sudo vi `/etc/ssh/sshd_config`, and then finding the `#PermitRootLogin yes` and changing the yes to no.

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/389ff1bb-ffc0-4eeb-9b2e-be16fcd629f0)

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/7c95f1b0-9f93-4fd7-bb70-057a32b65292)

# Part 02 - Joining the domain

To start I installed the some several packages with the command `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/bf0f92b0-6686-43f7-b867-812ce26e1856)

After this I joined the domain with the command `realm join --user=isaiah.river-adm@isaiah.local isaiah.local`, and then used the command `realm list` to show the realms that my computer is currently connected to.

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/d139a481-69bf-490c-ad1c-0cf9d6a2b2b3)

# Part 03 - Installing Apache, PHP, and MYSQL
After configuring my web01-isaiah VM I had to install apache. I started by installing the httpd packet using the command `sudo yum install httpd`

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/8eff7996-1cf4-411c-a6a1-28188bac0a80)

After this I had to open up the ports 80/tcp and 443/tcp in my firewall. To do this I used the commands `firewall-cmd --zone=public --add-port=80/tcp --permanent` & `firewall-cmd --zone=public --add-port=443/tcp --permanent`

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/a771c61e-71b4-4f55-a801-069eb5ab5357)

I then used `sudo yum install -y php` to install PHP, and then used `sudo yum install mysql` to install MySQL, `sudo yum install mariadb-server` to install the mariadb software package. I then use the command `sudo systemctl enable mariadb.service` to start these services.

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/f2fdbb45-01b7-4660-a307-393bc4443fe5)

***

# Further Research

### Object 1
