I started this module by logging into the isaiah domain with my isaiah.river-adm account. After this I installed Wireshark and started up an elevated command prompt. Using the command ipconfig /flushdns I released cached DNS records. 

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/86164bd9-ad28-4897-9afa-665a95f224b9)

I then pinged several different sources, a non existent website (isaiah_abc.edu), a local host (fw01-isaiah), and finally an existing remote site (champlain.edu)

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/fddfa658-e105-4ed0-b25a-2a7772c22294)

After stopping the capture I made note of the source and destination IP addresses for the ping to isaiah_abc.edu.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/dacb7f49-5b80-455d-bbae-2f208006cc61)

After this I made note of the protocol used (UDP) and the source port (52259) and destination port (53).

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/a0fa5541-3be9-4d9f-8fbb-d24bf1276254)

I then did some research to find other times another type of protocol might be used for DNS, where I found out that while UDP is primarily used for DNS, there are cases where TCP is more desirable. One of these cases includes security or privacy concerns. TCP is more desirable in these cases as it offers protection against address spoofing, and it is used widely in response rate limiting for issues such as DDoS attacks. TCP can also be used instead of UDP when more than one UDP packet would be required in a DNS response. These could be cases where TCP is used to managed messages whose size is too large for DNS’s 512 byte limit, or managing full zone transfers. 

I then used the filter "dns" in Wireshark to look for only packets that use use DNS. I then went to my first packet and made note of the authoritative name server used, as well as the code that is used in the .edu lookup. After this I provided a screenshot of the answer section from the query response packet for fw01-isaiah.isaiah.local, showing the address as well as some other basic information.

![image](https://github.com/Isaiah-River/SYS-255-02/assets/122812369/32280cf3-7732-4f4d-88ce-1a155d9c949a)



