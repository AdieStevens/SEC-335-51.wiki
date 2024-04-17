# Metasploit Documentation 

**In this documentation I will be showing you the steps I took to gain a foothold in target 10.0.5.28 Nancuirir using Metasploit**

**NMAP Scan for open ports**

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/59e42ad7-77a8-40c3-b862-0abf10b0d788)

**More Detailed Nmap Scan of Open Port**

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/8c3b3c51-1297-47df-8ee2-c63b44cb6eb3)

**Find Hidden Directories** 

This will help to do research on which exploits will work! 

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/b24065a0-d293-46fa-b057-152972673a95)

**Searching Through Metlaspolit for Exploit Using Key Words**

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/e918823e-863a-4b64-a359-c42ed5053499)

After doing some research on google about "Apache httpd 2.4.52" I found that it needs to be a remote code execution exploit so that is how I knew this was the right exploit to choose

**msfconsole**

Then we want to use `msfconsole` command which brings us to an interface to the Metasploit Framework. Then use the `use` command to use our exploit we found earlier

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/ac7b18da-1b40-4613-b628-8aa6d4bf5d3b)

