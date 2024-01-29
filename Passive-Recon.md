# Passive Recon Notes From Assignment

* theHarvester tool in kali to gather as much info from organization 
  *`theHarvester -d <target> -b all`
* https://sitereport.netcraft.com/ for site reports
* Metagoofil script to use to find public documents
   *`~$ sudo metagoofil -d champlain.edu -t pdf -l 10 -f
metagoo_out/mydomainfiles.txt`

`#!/bin/bash
input="/home/champuser/metagoo_out/mydomainfiles.txt"
counter=0
while read -r line
do
   curl "${line}" -o "/home/champuser/metagoo_out/${counter}.pdf"
   let counter++
done < "${input}"`