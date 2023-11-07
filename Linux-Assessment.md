# Main Lab
### Overview
Web02 has been replaced with Blog01. My job is to a new server and install blogging or content management software of my choice on it.

**Objectives**

* Configure Blog01
* Install a blogging or content management software on Blog01.

***

# Part 01 - Configuring Blog01
With my Web02 VM gone, I had to configure my new Blog01 VM. In order to do this I started by first wiring my ethernet for my VM. I then booted the computer up and used the command `nmtui` to open the Network Manager. Here I set the hostname of my computer(`blog01-isaiah`), the IPv4 Address(`10.0.5.4/24`), the default gateway (`10.0.5.2`), the DNS server(`10.0.5.6`), and the search domain(`isaiah.local`).

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/9c54beaa-0943-4688-9277-8b5bb78cb5e5)
![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/976c6d6d-9f1a-4f67-84c8-1a8d9ae0f6c2)

After configuring these, I created a new administrator user using the command useradd isaiah to create the user 'isaiah'. I then use the command passwd isaiah to set a password for the account. I then needed to give the account administrative privlages with the command usermod -aG wheel isaiah.

![image](https://github.com/Isaiah-River/SYS-255-02-SYSAdmin/assets/122812369/feed6123-1540-4222-8d30-7189b7259c53)

# Part 02 - I
***

# Further Research

### Object 1
