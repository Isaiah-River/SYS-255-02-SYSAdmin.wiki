# Main Lab
### Overview
This module involves solving problems 1-20 on the OverTheWire training challenge "Bandit." After solving these problems we also had to record a video of ourselves walking through each problem.

**Objectives**
* Solve problems 0-20
* Record four walkthrough videos

***

## Part 01 - Problems 0-5
### Problem 0
I began by using the command `ssh -p 2220 bandit0@bandit.labs.overthewire.org` to secure shell into `bandit.labs.overthewire.org` as an account name `bandit0` on port 2220. After going through I logged in with the password bandit0.
### Problem 0-1
When signed into bandit0 I used the command `ls` to find a file named readme, which I used the command `cat readme` to find a string of text, which I presumed to be the password for bandit1.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/21754965-a138-4554-badb-97bbf5e20c6b)
Password: `NH2SXQwcBdpmTEzi3bvBHMM9H66vVXjL`

I exited out of my SSH connection, and reconnected with bandit1 and tried this password, which seemed to have worked

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/40bba43c-a3c5-41e3-aa12-5cf041271a92)

### Problem 1-2
When in bandit1 I checked the instructions which said the password was in the home directory. I went there using the command `cd ~` and used `ls` to view the files there. I found there was a file named - which made it so I couldn't directly open it with `cat -` as it would think it was a parameter. In order to go around this I used the command `cat <-` which worked just fine. I logged out and used this password to log into bandit2

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/cb6c51b5-b0d2-434f-bda6-8e2028d2141c)

### Problem 2-3
After I got into bandit2, I had to open a file that had spaces in the name. In order to do this I used then command `cat "spaces in this filename"` I then used this password to log into bandit3.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/946021bb-9611-40a1-812e-6ed38a09f91a)

### Problem 3-4
For this problem the password was in a hidden file within the directory `inhere` which I accessed with the command `cd inhere` and then used the command `ls -a` to view the hidden files within the directory.

### Problem 4-5

## Part 02 - Problems 6-10
### Problem 5-6
### Problem 6-7
### Problem 7-8
### Problem 8-9
### Problem 9-10

## Part 03 - Problems 11-15
### Problem 11
### Problem 12
### Problem 13
### Problem 14
### Problem 15

## Part 04 - Problems 16-20
### Problem 16
### Problem 17
### Problem 18
### Problem 19
### Problem 20

***

# Recordings