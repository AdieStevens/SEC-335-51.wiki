# Grabbing Password Hashes 

* To do this you have to have root access to the linux system first. From there you would typically find your hashhes stored in '/etc/shaow'. 
   * `sudo cat /etc/shadow`
* This will provide the logins with the hashes in this type of format
   * `username:$type$salt$hashedpassword`
* Here are the different types of hashes you will see
   * '$1$' for MD5
   * '$5$' for SHA-256 
   * '$6$' for SHA-512
* There are other hashes but these are the most common and in this lab we were using the SHA-512 hash.
# Unshadow Tool 
* `unshadow`tool is used in linus systems as part of a password cracking process. 
* The main purpose of this tool is to combine the information from the `/etc/passwd` file and `/etc/shadow` file into one single file. This merger provides a more convenient format for password cracking tools to work with. 
# Cracking with john
* Once you create this file of the combined files you can use the John the Ripper(JtR) and crack the unsahdowed files hashes.
* To do this you need to install jtr if it is not already installed and this is the format you would use to run it 
    * `sudo john --wordlist=/path/to/wordlists.txt unshadow.txt` (the unshadow.txt is the combined /passwd and /shadow files
* This will most likley take a long time depending on how big your wordlist you are scanning through with 
   * You can press `enter` to see status 
# Crackingwith Hashcat
* Hashcat is similar to JtR however some may argue it is quicker and more reliable 
* To run hashcat and output into a file called cracked_passwords.txt it would look something like this 
   * `hashcat -m 1800 -a 0 -o cracked_passwords.txt unshadow.txt wordlist.txt`
* This will then output the cracked passwords into a file called cracked_passwords.txt

# Understanding Shadow file 
* This is a great resource to help understand the context of what you are even looking at in shadow files
   * [Understanding Shadow File](https://www.cyberciti.biz/faq/understanding-etcshadow-file/)