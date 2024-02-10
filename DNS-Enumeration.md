# DNS Enumeration Class Activity Overview 

* Created a script that scans against 10.0.5.0/24 network targeting the tcp port 53 associated with DNS. You can find my script in week 3 codes. 
* Then we wanted to push these new changes to github 
   * `git status`
   * `git add .`
   * `git commit -m "Week 3 Scripts" `
   * `git push `
* We can nslookup certain address by asking the dns server 10.0.5.22
   * `nslookup 10.0.5.21 10.0.5.22`
* Then you can automate this with all different IP address in that 10.0.5 network - you can see my "dns-serverscanner.sh" script in my code
* Here is the one liner script to user nmap to scan for dns servers and put them into a seperate file
   * `sudo nmap -p 53 --open -oG dns-servers2.txt 10.0.5.0/24`
* Now if you want to parse through those and only get back the ip address for the file do the following one liner 
    * `cat dns-servers2.txt | grep -v ^# | grep -w "open" | awk '{print $2}' | sort -u`
* Now Reverse lookup with nmap scirpt to only come back with hostnames 
    * `sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep 'org' | awk '/[a-zA-Z]/ {print $5, $6 }'`
    * now grep 'org' could be something else it just depends on what you are looking for but you could do something like grep .local
* to zone trasnfer 
   * `dig axfr @nameserver zonetransfer.me`
* to add that information to a file 
   * `dig axfr @nameserver zonetransfer.me > zt.txt`
* to parse through so that we have a hostname and associated ip address with my @nameserver 
    *`cat zt.txt | grep -E "([0-9]{1,3}[.]){3}[0-9]{1,3}"| awk {'print $1","$5'} | grep -v ";"`
* This is will only work if your zone transfer worked. 
# Troubleshooting

* When working with git if it does not work try putting sudo in front of whatever you type 
* Make sure ownership is under your user and not root 
   * `ls -l` Gives files and subdirectories in your current directory and shows you the owner and what group it belongs to 
* To change file permission from root to user  
  * `sudo chmod :user /file.or.directory`
* To change file group from root to user 
   * `sudo chgrp :user /file.or.directory`
