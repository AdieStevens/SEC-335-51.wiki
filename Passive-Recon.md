# Passive Recon Notes From Assignment

* theHarvester tool in kali to gather as much info from organization 
  *`theHarvester -d <target> -b all`
* https://sitereport.netcraft.com/ for site reports
* Metagoofil script to use to find public documents
   *`~$ sudo metagoofil -d champlain.edu -t pdf -l 10 -f
metagoo_out/mydomainfiles.txt`

* Metagoofil will not propely download the discovered files just there links. Therefore, this is the script to overcome that. 
![image](https://github.com/AdieStevens/SEC-335-51/assets/90576946/7b3021ff-6d5f-48d9-a032-9f4004dae891)

* Exiftool is used for metadata extraction with suppoprt for several filetypes, first you want to go to whaterver directory your saved files from before lie, then, 
  * `sudo exiftool name_of_a_file`
  * `sudo exiftool *.pdf|more`
* Google Hacking
* `site:yoursite.com inurl:admins` - This is to find amin only web pages 
* `site:yoursite.com filetype:pdf` - This outputs companies public pdfs 
* `"target name" filetype:pdf OR filetype:xlsx OR filetype:docx` - Shows all public documents and pdfs that are associated with that specific name
