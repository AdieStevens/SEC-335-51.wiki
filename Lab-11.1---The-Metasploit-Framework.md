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

**Navigating msfconole**

Once you pick your exploit you `use`, then you can type in `show options` to enter your custom options in the exploit. For this specific exploit I just needed to add the host and root password which I already knew from a previous lab. 

* `set Rhost http://10.0.5.28`
* `set Password gandalfthewhite`

Once that is done you use the `run` command to start `meterpreter`

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/404c0959-fe5d-4a50-b0b7-0114720a67dc)

Now we are in, however, we want to drop `shell` command and for a morre interactive shell you can type `python3 -c 'import pty; pty.spawn("/bin/bash")'`

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/4bb77077-a7ba-4e1e-b1d3-719c880bae29)

**Obtaining Root and User Flags**

We want to do `su gandalf` to go to gandalfs user and type in the password we know

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/11a0e471-04c9-4dcf-9f69-041c9617e4ae)

Then navigate to where the flag is hidden 

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/805f4042-c59a-407c-8a54-51d5ffa16369)

Now we want to do `sudo -i` to obtain root and find the root-flag

![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/b856d911-0d36-437a-a31d-52a94ba1e2b2)

# Reflection 

**Metasploit vs Hand Crafted Exploits**

Once you learn how to navigate around the Metasploit Framework it can make hacking a lot easier and do all the hardwork for you. All you need to do on your own is search online for certain exploits that work on certain versions of web servers and operating systems. 
