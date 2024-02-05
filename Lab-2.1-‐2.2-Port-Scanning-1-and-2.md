# Port Scanning 1 Overview 

**KALI LINUX**
* Note any scripts I mention can be found in my code section
* I used my pingsweeper.sh script to upload all IP targets into a txt file called sweep.txt 
* Then made a simple list of popular tcp ports that I put into a file called mytcpports.txt
* From there we were give a pretty basic port scanning bash script that allows you to put our sweep.txt and mytcpports.txt in our command line while calling the script that assings them as variables.  
   * `./portscanner.sh sweep.txt mytcpports.txt`
* This will just provide us a source code listing that shows us our IP addresses and what ports are open for them. 
* I then enhanced this script to show me error checcking, parameter and option checking 
*  We then messed around with nmap scans 
* You can target a specific port by typing the follow in your terminal 
   * `sudo nmap 10.0.5.31 -p 3389` or whatever port you want to target 


# Port Scanning 2 Overview 

**WINDOWS**

* First enable remote desktop services - go to system settings - remote desktop - click enable - apply - save 
* How to run a nmap scan against the rdp tcp port 
    * `sudo nmap -p 3389 10.0.17.140`
* Install freerdp2-x11
   * you may run into an error so download any packages that it tells you to download in my case I had to download 
   * `sudo apt-get install lbavcodec60`
* How to initiate an rdp session to your windows box
  * `xfreerdp /v:<target_ip_or_hostname> /u:<username> /p:<password>`
* Going back to before we are going to run the command 
   * `sudo nmap -p 3389 -sV 10.0.17.140`
* When we add that -sV flag nmap will try and tell us what service and version is running on that specific port
* Now if we change that -sV with a -A this will attempt to derive more information on the host and exposed service 
  * `sudo nmap -p 3389 -A 10.0.17.140`
* Now to run a nmap scan for more than 1 port 
   * `sudo nmap -p 1-6000 <target address>`
* Now if you see more then one port open and you want to run a version scan on multiple ports this is what you would type in 
   * `sudo nmap -p 135,139,445,3389 -sV <your_windows_10_ip>`
* Now if you want to Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan. 
   * `nmap -p 135,139,445,3389 -A --traceroute <your_windows_10_ip>`
# Troubleshooting/Reflection

* This lab was pretty straight forward 
* Only trouble I had was installing freerdp2-x11 which you just have to install a package that it will tell you to install before trying to install the one you want 
* On top of this just make sure you are doing your sudo command before nmap or your results will vary and not be correct
* Also notice myself getting lazy and typing in wrong IP Addresses so just make sure you double check everything and don't get lazy!!!