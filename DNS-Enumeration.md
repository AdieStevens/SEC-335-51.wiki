# DNS Enumeration Class Activity Overview 

* Created a script that scans against 10.0.5.0/24 network targeting the tcp port 53 associated with DNS. You can find my script in week 3 codes. 
* Then we wanted to push these new changes to github 
   * `git status`
   * `git add .`
   * `git commit -m "Week 3 Scripts" `
   * `git push `


# Troubleshooting

* When working with git if it does not work try putting sudo in front of whatever you type 
* Make sure ownership is under your user and not root 
   * `ls -l` Gives files and subdirectories in your current directory and shows you the owner and what group it belongs to 
* To change file permission from root to user  
  * `sudo chmod :user /file.or.directory`
* To change file group from root to user 
   * `sudo chgrp :user /file.or.directory`
* We can nslookup certain address by asking the dns server 10.0.5.22
   * `nslookup 10.0.5.21 10.0.5.22`
* Then you can automate this with all different IP address in that 10.0.5 network - you can see my "dns-serverscanner.sh" script in my code