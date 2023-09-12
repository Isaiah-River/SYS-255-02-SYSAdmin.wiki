To start our lab we began by cabling our DHCP VM to the LAN. After this I logged into my DHCP VM and logged into the root account with the password Ch@mpl@1n!22. After this I used the command ifconfig to confirm that I do not have an IP address assigned. After this I use the command nmtui to access the Network Manager TUI application. I then select the edit connection option, and tab to the IPv4 configuration and change it from automatic to manual. I then set the address to 10.0.5.3/24, and set the default gateway to my firewall - 10.0.5.2, as well as my DNS server - 10.0.5.5, and finally I set the search domain to isaiah.local. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/4b36b0ce-2130-4e73-8e9f-d5be2fc0c877)

After this I confirmed my settings and went back and set the hostname to dhcp01-isaiah. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/d290ed1b-61e0-483e-b6a8-9d5c964ebe45)

I then quit and use the command clear to remove the blue overlay left on my terminal.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/5f25978a-4c27-4d39-94fe-4addf1d54dbc)

I then used ifconfig to determine if I had an IPv4 address, though I currently do this wont always be the case, in which I can fix by using the command systemctl restart network, and then I use exit to make sure the host name has changed as well. After logging back into the root account, I use the command useradd isaiah to add a new user, and give the user a password with passwd isaiah. After this I gave my newly created account admin privileges with usermod -aG wheel isaiah. Wheel is the administrative group on cintOS. After this I use the command sudo -i and enter my password to bring myself out to root. After all this I logged into my adm account on my AD01 VM, went to DNS manager, and created forward lookup and reverse lookup zones for my dhcp01 VM (10.0.5.3)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/2c3f3933-2dc3-4867-8e67-79b1a2777c89)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/64645135-dd44-4352-b86e-bdeae343c8a6)

After this I logged into my created account in CintOS and pinged google.com, ad01-isaiah, and fw01-isaiah. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/ab05fa13-ea6e-476f-be1e-fb285ee84458)

I then logged into the wks01 VM and pinged dhcp01-isaiah by its name to show that I am able to ping by hostname alone.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/c953cd07-d2b4-413c-9bc9-54a0a6e2e852)

I then remote accessed into my dhcp01-isaiah VM from my wks01-isaiah VM using the command ssh isaiah@dhcp01-isaiah, and then typing yes to continue connecting, and supplying my password.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/628134a9-da18-4083-84bb-56a9dac74ad9)


***


After this I learned some basic commands for navigating and moving around CintOS.
* **pwd** - Shows the present working directory

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/a0dfe160-9302-47bc-bace-a5e97feca270)

* **cd /home & ls** - (cd /home) Navigates to the home directory and (ls) lists the content

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/dd153d28-4206-4bc6-9064-5ae43b89c940)

* **cd ..** - Uses a relative cd command to direct to the parent directory

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/81b775f7-35f0-4bef-9591-7e122f28b93b)

* **ls -l** - Long lists the files and directories in the present working directory.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/d08ab749-5ee1-43f7-8cf2-a2e9c3892afd)

* **man hier** - Shows the manual telling what each hierarchy in the directory is used for.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b4a83ea4-0d67-4d81-b0fa-5b24d4095bca)

* **cd ~** - Shortcuts back to the home directory.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/ad65bef6-c4fe-486a-a66e-84cd03e84844)

* **mkdir (NAME)** - Makes a directory in the present working directory.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b267b418-cf42-405a-9db7-f66d845d65db)

* **rmdir (NAME)** - Removes a directory in the present working directory.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/581b5cbf-4fe6-467f-880f-3a86cd8cf749)

* **yum install -y tree** - Tries to install the "tree" package, which it is unable to as the named account does not have privileges to install software.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b4af0f24-d38b-4c9a-b51a-e1bda08fc357)

* **sudo install -y tree** - sudo elevates the privileges to execute as a super user for one execution. In this case it is used in order to install the tree package. Requires password input.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/e55d6bf5-d6a4-4030-9e2e-4267c66599ac)

* **groups** - Shows the groups in which the current user has been assigned to. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/1dda10ee-e9f0-414c-9db9-af8c665d482a)

* **sudo -i** - Become root for an extended period of time, very useful/necessary when one has many things to do in a privileged state. exit is used to exit out of the root shell when one is done.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/f7a297ae-c73f-4a7a-a121-7fcd84cf1614)

* **history | head -n 10** - Shows the history of the first ten commands I used saved in the history file. Alternatively history -n 10 would show the last 10 commands I used.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/2ce19ddf-10d2-4fab-8ce2-21cb9a5d2e66)

* **ls -la ~** - Shows hidden files within a directory.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/a1be9ae9-212b-4d43-9d09-0757bbb3c3b0)

* **cat .bash_history** - Concatenate (cat) is used to view the content of a file. In this case it is used to view the bash_history file. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/365a0783-92ed-4a15-a2fd-4e47a76864fa)

* **history -c** - Clears the bash_history.
* **history -w** - Writes the bash_history with the current bash history.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/cfad240d-ca87-469d-af55-f37f0830168e)

* **cp filename.txt /home/username/Documents**


***


Some additional things not touched on in this lab:

* **touch filename** - Creates a file in the present working directory.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/e21fb045-98bf-4769-a183-866933e02eae)

* **rm filename** - Removes a file in the present working directory. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/4c44ca1a-6601-4500-87fd-65a8273503b5)

* **cp filename directory** - Copies a file from the present working directory to another directory.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/62a6749c-7d7f-4ac6-a223-0b98bb9a19d9)

* **mv filename directory** - Moves a file from the present working directory to another directory

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/13cb1a53-bec4-4ea4-9e20-0a8dac35ebce)


