# Notes 
* Http uses port 80 
* Https uses port 443 
* Script to ping sweeper in an ip range of 10.0.5.2-10.0.5.50 (see script in code section under week 2) 
* Make sure when creating bash script to make it executable by running 
   * `chmod +x file_name.sh`
* Then we made a fping bash one liner to do the same thing over the samee range of IP addresses
    * `fping -g 10.0.5.2 10.0.5.50 -aq 2>/dev/null >> sweep2.txt`
* Then we made a bash one liner to also do the same thing as before but instead conducts an nmap -sn scan
    * `sudo nmap -n -vv -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep3.txt`
# Troubleshooting Steps / Notes for future
* CHECK SYNTAX - the smallest error can throw your script off completely 
* use sudo when using nmap or else wireshark might not catch the full interaction. 
* update your linux - this can help with a variety of problems
     * `sudo apt-get update`
* Use filters on wireshark to narrow down your search - this could be ip filter or protocol filter

