There is a sub-module within this repo called [xnat-mribkup](https://github.com/bu-rcs/xnat-mribkup). This contains the legacy scripts used for sorting and compressing the DICOMS as well as the new scripts. These scripts are run via cronjobs which you can see on the [Cronjobs page](https://github.com/bu-rcs/bu-xnat/wiki/Cronjobs).   

- ### Current Scripts  
  - https://github.com/bu-rcs/xnat-mribkup/tree/main/mhorn  
  - Required installation of dcmtk 
```
ssh xnat2.bu.edu
sudo su mribkup
mkdir dcmtk
cd dcmtk
wget https://download-ib01.fedoraproject.org/pub/epel/9/Everything/x86_64/Packages/d/dcmtk-3.6.6-12.el9.x86_64.rpm
rpm2cpio dcmtk-3.6.6-12.el9.x86_64.rpm | cpio -D . -idmv
export PATH=$PATH:/home/mribkup/dcmtk/usr/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/mribkup/dcmtk/usr/lib64
export DCMDICTPATH=/home/mribkup/dcmtk/usr/share/dcmtk/dicom.dic
```
- ### Old Scripts  
  - https://github.com/bu-rcs/xnat-mribkup/tree/main/tkohl  
  - https://github.com/bu-rcs/xnat-mribkup/tree/main/clarkdc

- ### Output 
  - output is emailed to group xnat-admin@scv.bu.edu
  - output is also saved to the following file `/home/mribkup/xnat-mribkup/CILSE-CNC`