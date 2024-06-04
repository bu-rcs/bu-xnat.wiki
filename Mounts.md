# xnat.bu.edu
nas1:/ou/cilse-cnc /data nfs rw,bg,intr,nosuid,nodev 0 0  
nas2:/ou/cilse-cnc /data-ro nfs ro,bg,intr,nosuid,nodev,noauto 0 0  

# xnat-db.bu.edu
//nas-ru1.bu.edu/CNC   /cnc  cifs credentials=/etc/credentials,uid=mribkup,gid=mribkup,file_mode=0775,dir_mode=0775 0 0  

# xnat2.bu.edu
  - this is where the xnat2 system will be moved to  
```
nas1:/ou/cilse-cnc /data-ro_1 nfs ro,bg,intr,nosuid,nodev 0 0
nas2:/ou/cilse-cnc /data-ro_2 nfs ro,bg,intr,nosuid,nodev,noauto 0 0
```
  - this is where the images are pushed to as a separate backup  
```
//nas-ru1.bu.edu/CNC   /cnc cifs credentials=/etc/credentials,uid=mribkup,gid=mribkup,file_mode=0775,dir_mode=0775 0 0
```
To get this nas-ru1 mounted, which is a cifs windows share, we use a service account called mribkup. This is a "guest" BU user. It has a text password file on the machine itself. This account is used to mount the share as it is also the user that will be used to sort the dicoms, tar, and remove them from /cnc/DICOMS/tmp.  
The actual command to mount (must be done on restart)
```
mount -v -t cifs -o domain=ad.bu.edu,username=mribkup,vers=3.0,sec=ntlmv2 //nas-ru1.bu.edu/CNC /cnc
```
