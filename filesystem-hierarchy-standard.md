# 1) Filesystem Hierarchy Standard

FHS is stands for Filesystem Hierarchy Standard which from "The Linux Foundation" as shown in header.

There is a a few words for define the file types in GNU/Linux: 'shareable <-> unshareable' and 'variable <-> static'.

- "Shareable" files are those that can be stored on one host and used on others. "Unshareable" files are those
that are not shareable. For example, the files in user home directories are shareable whereas device lock
files are not.

- "Static" files include binaries, libraries, documentation files and other files that do not change without
system administrator intervention. "Variable" files are files that are not static.

|             |       Shareable   | Unshareable|
| :---        |    :----:      |          ---: |
| static      |  ```/usr, /opt```    | ```/etc, /boot```    |
| var         | ```/var/mail, /var/spool/news```| ```/var/run, /var/lock```|

# 2) The Root File System

The root file system has some important components for linux systems like "boot, restore, recover and/or repair the system"

- The Root Filesystem

The following directories, or symbolic links to directories, are required in /.



- ```bin```  -> Essential command binaries

- ```boot``` -> Static files of the boot loader

- ```dev``` -> Device files

- ```etc``` -> Host-specific system configuration

- ```lib``` -> Essential shared libraries and kernel modules

- ```media``` -> Mount point for removable media

- ```mnt``` -> Mount point for mounting a filesystem temporarily

- ```opt``` -> Add-on application software packages

- ```run``` -> Data relevant to running processes

- ```sbin``` -> Essential system binaries

- ```srv``` -> Data for services provided by this system

- ```tmp``` -> Temporary files

- ```usr``` -> Secondary hierarchy

- ```var``` -> Variable data
