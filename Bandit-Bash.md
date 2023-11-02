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

Password: `rRGizSaX8Mk1RTb1CNQoXTcYZWU6lgzi`

### Problem 2-3
After I got into bandit2, I had to open a file that had spaces in the name. In order to do this I used then command `cat "spaces in this filename"` I then used this password to log into bandit3.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/946021bb-9611-40a1-812e-6ed38a09f91a)

Password: `aBZ0W5EmUfAf7kHTQeOwd8bauFJ2lAiG`

### Problem 3-4
For this problem the password was in a hidden file within the directory `inhere` which I accessed with the command `cd inhere` and then used the command `ls -a` to view the hidden files within the directory. After this I used the command `cat .hidden` to open the hidden file that contains the password.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/355fa74f-69aa-4536-8251-40632c1932b3)

Password: `2EW7BBsr6aMMoJ2HjW067dm8EgX26xNe`

### Problem 4-5
This problem involved opening the `inhere` directory, and going through some files to find the only one with readable information. I could have gone through all nine files until I came across the one that I could read, but instead I ran the command `for x in {0..9}; do file ./-file0$x; done` to run the file command that gives me information about each of these files. After finding out that all of them except for file seven contain data, I then used the command `cat <-file07` to open file07 and get the password.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3dafb075-5c8e-47db-a49d-4cd6aee71e58)

Password: `lrIWWI6bB37kxfiCQZqUdOIYfr6eEeqR`

## Part 02 - Problems 6-10
### Problem 5-6
I began this part by opening up the inhere folder, and using `ls` to view the content to find that there is 17 directories each with files that could potentially contain the password. To find the right one I had to find a way of searching for the parameters of the file: human-readable, 1033 bytes in size, and not executable.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3725d09f-6691-40e1-b4d0-49c08981ab44)

In order to search for the correct file, I used the command `man find` to look through the manual to view the parameters for find. After some scrolling and googling I came across the `-size`, `-type`, and `-executable` options.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/526c140a-bca2-4fa6-9267-6565d566f232)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/8ba2ace7-32cd-42dd-a5f0-c6f99f27a538)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/023599ea-be9c-40d7-9955-95b8e134e979)

Using this I put together the command `find -type f -size 1033c ! -executable`. After running this I was given the results `./maybehere07/.file2`, leading me to the password for the next level.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/c6701947-6592-4274-ba7c-0938693a7b4f)

Password: `P4L4vucdmLnm8I7Vl7jG1ApGSfjYKqJU`

### Problem 6-7

In order to find the password here, I had to find a file that was owned by user bandit7, owned by group bandit6, and 33 bytes in size. To do this I used the `find` command with the `-user` and the `group` parameters. I needed to also start from the root folder by using the location of `/`. The command came out to `find / -user bandit7 -group bandit6 -size 33c`. This spat out a whole long list of error messages.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/64f2c9ab-ad4f-4907-ad0b-04663a80f91a)

In order to filter through these results more efficiently I tagged on the `2>/dev/null` expression on the end to filter out standard error messages. With this final bit my command was `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`, which when ran showed me the file `bandit7.password`.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/11eaca14-ad14-41cd-a4b1-58affbd5ce4f)

Password: `z7WtoNQU2XfjmMtWA8u5rN4vzqu4v99S`

### Problem 7-8

The password for this problem was hidden in a file named data.txt next to the word "millionth". Using the command `cat data.txt | grep millionth` solved this problem quickly.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/85544cad-8b41-43bc-9c4f-f8b8454facfe)

Password: `TESKZC0XvTetK0S9xNwm25STk5iWrBvP`

### Problem 8-9

For this problem I had to go through data.txt to find the only unique line. In order to do this I looked into the `sort` command, which allows me to sort through a file. Using the `uniq` with the `-u` option lets me filter for only the unique lines.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/e72c1d88-e264-481b-8d2f-1fe8f8e2bad2)

I then put together the command `sort data.txt | uniq -u` to find the only unique line in the file. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/8dbc488b-59fe-4e1a-9aac-f00b7e1338c3)

Password: `EN632PlfYiZbn3PhVK3XOGSlNInNE00t`

### Problem 9-10

This time the password was stored alongside numerous equal signs. When I tried to search for this with the command `cat data.txt | grep =` it interpreted the equal sign as a expression instead of a string.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/874e0669-d560-4339-b826-3651a1fc196e)

I then used `cat data.txt` to see what exactly the file looked like, which appears to be an amalgamation of both strings and data.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/eb12dc8f-bb88-4337-99ae-49c8633bbe0d)

When looking into this and the overthewire hints, I found that using the `strings` command allows me to print only the printable characters within a file.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/cdae7e1a-83b4-4e03-9363-c46862dc8e79)

I also found that using a `^` sign will allow me to grep for an equal sign where it will not be taken as an expression. Combining this knowledge I ended up with the command `cat data.txt | strings | grep ^=`, which when used resulted in a couple lines, and only one that seemed like the password I was looking for.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/09f04104-cc41-41cc-9454-c98af706645c)

Password: `G7w8LIi6J3kTb8A7j9LgrywtEUlyyp6s`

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