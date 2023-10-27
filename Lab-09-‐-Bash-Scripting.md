# Main Lab
### Overview
This lab serves as an introduction to BASH scripting, walking through the creation of several scripts.

**Objectives**
* 
***

### Part 01 -

I began by using the string of commands on wks02-isaiah: `Write-Host ; Write-Host "Who is logged in atm" ; whoami ; Write-Host ; echo "Which OS is this on atm?" ; hostname ; Write-Host` to show the user and domain that I am logged in as, as well as the hostname of wks02-isaiah. After this I remote connected to my isaiah account on web01-isaiah. After this I used the string of elevated commands `echo ; echo "What is the version of BASH atm?" ; bash -version ; echo ; echo "Where is BASH's file path?" ; which bash ; echo` to show the current version of BASH and its file path. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/007361f0-251e-456b-80d4-a665881e08c6)

After this I familiarized myself with the PATH Environment Variable, which tells a BASH interpreter which directory to scan for applications that match a command. I ran the command `echo $PATH` to echo the directory of root, and then the command `env` to see the possible Environment Variables.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/89b31681-f0c4-484e-bfbe-1da77b393ee1)

After this I exited out of my elevated state, and used the `echo $PATH` command to compare the results with the example above.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/24bbeeb8-296d-4dbe-b406-9e930fd99c61)

The most notable difference is that while my isaiah account is stored in the `/bin:/` directory, the sudo account is stored in the `/sbin:/` directory.

After this I used the command `ls -la` to see that the `-la` command option is used to view hidden files and directories within linux.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/b7f3fc75-e9d4-4959-90a3-86b965774030)

***

# Further Research

### What does Bash stand for?

Bourne Again Shell

### Where and how do you modify the path for all users?

If you want to modify the path for all users, then you would do so in a file in /etc.  If you are just changing the user's specific environment, then you would do it in configurations located in their home directory.

https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html



