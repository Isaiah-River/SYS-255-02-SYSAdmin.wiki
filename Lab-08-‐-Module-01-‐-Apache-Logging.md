# Main Lab
### Overview
This module focused on looking through the Apache logs analyzing the results. 
### Accessing Logs
To begin I used my ad02 VM to SSH into my web01 VM with my local `isaiah@web01-isaiah` account.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/6b70b32c-f52b-4c95-be98-171d68a19f87)

After this I opened up my web browser on wks02, and navigated to `http://web01-isaiah/?test=1`, which loaded with no issue, and then navigated to `http://web01-isaiah/totallyexist.html`, which resulted in a "Not Found" error. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/df2afc92-05dc-4f2f-b219-6deeb55c5027)

After these attempts, I used the elevated command `tail -n 3 /var/log/httpd/access_log` to show the recent entries in the access log file.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/3bf6ea9e-7540-418a-9635-6899a2097c70)


