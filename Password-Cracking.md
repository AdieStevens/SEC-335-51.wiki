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