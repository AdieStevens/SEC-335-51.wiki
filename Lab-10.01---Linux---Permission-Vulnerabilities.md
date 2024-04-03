# Suid and World Writable Hunting Techniques

To search for SUID programs across your Kali system as a normal user, and to manage permissions errors by directing them to /dev/null, you can use the find command with specific options. This method will list all files with the SUID permission set, which includes the sudo program among others.

* `find / -perm -4000 2>/dev/null`

How to search for a file that is world writable. In this example this user created it under the `/etc` directory 

* `find /etc -type f -perm /o+w 2>/dev/null`

* This is same script as before but we are only looking for it in the `/etc` directorie

Take this example: A world writable file has been hidden on rocky. Please hunt it down. Provide a screenshot that shows the command and file found. It will start with an 's'. (note, the sys and proc directories will give you a lot of false positives)

* `find / -type f -perm /o+w 2>/dev/null | grep -v "^.*sys.*" | grep -v "^.*proc.*" `

This command is split into two important parts 

`find / -type f -perm /o+w 2>/dev/null` : This part finds the file that have permissions set to writable by others, it searchs all file systems 

`| grep -v "^.*sys.*" | grep -v "^.*proc.*"` : This part we use `-v` to basically cut out `/sys` and `proc` directories because we had the hint above that they would not be in there. 