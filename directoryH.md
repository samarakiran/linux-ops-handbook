#file system : Structured hierarchy used by the OS to store,oragize and manage files,dir, and metadata on data partition.
#Linux vs Windows : Linux uses a single inverted tree starting at '/' without mandatory file  extension, unlike windows drive letter ('C:\').
#ext3 : standard type of file system default on ubuntu , offers reliable performance across mixed file sizes.
#xfs : scalable file system , high throughput used in centos for large files.
#inode : unq index no assigned to every file/dir storing its metadata and pointers.

*Linux directory Hierarchy('/'):
1)/(root): top level parent(root) dir from which entire linux file sys branches out.
2)/bin: essential user level commands binaries(ls,cd,cat,grep) for system users.
3)/sbin: sys administration binaries(fdisk,reboot) for root users.
4)/etc: sys configuration files for networking,DNS,users and services.
5)/home: personal dir for regular users isolated from one anotherbuy permissions.
6)/root: dedicated home dir for root superuser diff from home.
7)/var: variable data that changes during operation especially sys and service logs.
8)/boot : static bootloaders files needed to boot sys.
9)/dev: special device files represents attached gardware , terminals .
10)/lib & lib64 : core shared lib and kernel modules required by binaries.
11)/media: automatic mount pt where os mounts removable plug and play media such as usb drives.
12)/mnt: temp manual mount point used by administrators for external disks,network shares or backup.
13)/opt: installations dir for optional third party software packages.
13)/proc: virtual in memory file system exposing live kernels and process info.
14)/sys: virtual kernel interface expose hardware devices,block sizes etc.
15)/run: temp volatile runtime storage contains process ids , sockets.
16)/srv: data served by sys services such as web server.
17)/usr: unix system resources contains read only utilities , shared lib , headers etc.
