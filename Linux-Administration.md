### fdisk

* [How to Use Fdisk to Manage Partitions on Linux](http://www.howtogeek.com/106873/how-to-use-fdisk-to-manage-partitions-on-linux/)

### GParted
  
A GUI partition manager.

[Bootable disk images.](http://gparted.org/download.php)

## Permissions
* [Digital Ocean: An Introduction to Linux Permissions](https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-permissions)  
* [Arch Wiki: File Permissions and Attributes](https://wiki.archlinux.org/index.php/File_permissions_and_attributes)  
* [linux.com: Understanding Linux File Permissions](https://www.linux.com/learn/tutorials/309527-understanding-linux-file-permissions)  

### chmod
[http://ubuntuforums.org/showthread.php?t=1252905](http://ubuntuforums.org/showthread.php?t=1252905)  
  
`chmod` = **ch**ange **mod**e  

####Symbolic (e.g. `chmod +x`)  
  
`chmod <people><+/-><permissions>` 
   
Example: `chmod o-w (deny others from editing the file)`  
Example: `chmod u+rwx (give the owner full control)`  
Exmaple: `chmod +rwx (give everyone full control)`  
Example: `chmod +x (allow anyone to execute the file)`  
  
Key:  
`r` - Read  
`w` - Write  
`x` - Execute  
  
`u` - The owner of the file  
`g` - The group that the file belongs to  
`o` - Anybody who is not one of the above  
`a` - All users  
  
`+` - Add permissions  
`-` - Remove permissions  
  
####Numeric (e.g. `chmod 700`):  

[Numeric Converter](http://catcode.com/teachmod/numeric2.html)  

3 integers are used to set permissions using binary references.  

Example: `chmod 770 FILE`  
  
The above example grants the owner and group read, write, and execute permissions, and no permissions for everyone else. Notice the simple arithmetic to arrive at 7. Simply add the integers of each permission together, like 4 plus 2 to get 6, which would grant read and write (but no execution) access.

`r` = 4  
`w` = 2  
`x` = 1  

## SSH

> **[ssh-keygen](http://askubuntu.com/questions/46930/how-can-i-set-up-password-less-ssh-login)**
