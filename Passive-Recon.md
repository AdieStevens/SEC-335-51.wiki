# Passive Recon Notes From Assignment

* theHarvester tool in kali to gather as much info from organization 
  *`theHarvester -d <target> -b all`
* https://sitereport.netcraft.com/ for site reports
* Metagoofil script to use to find public documents
   *`~$ sudo metagoofil -d champlain.edu -t pdf -l 10 -f
metagoo_out/mydomainfiles.txt`

* `It will have the following content:
* #! /bin/bash
* input = “/home...<Your full location to this file>.../metagoo_out/mydomainfiles.txt”
* counter=0
* while read -r line
* do
*   curl “${line}” -o “/home...<Your full location to this folder>.../${counter}.pdf”
*   let counter++
* done < “${input}"`