## Welcome to the bu-xnat wiki!
This wiki hosts information on the XNAT system in place at the Cognitive Neuroimaging Center (CNC) within Kilachand. 

- [CNC Imaging Workflow](https://github.com/bu-rcs/bu-xnat/wiki/CNC-Imaging-Workflow)  
- [Installation of XNAT-2](https://github.com/bu-rcs/bu-xnat/wiki/Install-of-XNAT%E2%80%902) 
- [Mounted NAS](https://github.com/bu-rcs/bu-xnat/wiki/Mounts)
- [Patching](https://github.com/bu-rcs/bu-xnat/wiki/Patching)
- [Plugins](https://github.com/bu-rcs/bu-xnat/wiki/Plugins)
- [Cronjobs](https://github.com/bu-rcs/bu-xnat/wiki/Cronjobs)  
- [mribkup](https://github.com/bu-rcs/bu-xnat/wiki/mribkup)  
- [LDAPS Authentication](https://github.com/bu-rcs/bu-xnat/wiki/LDAP-Authentication)
- [ServiceNow 2.0 Tickets](https://github.com/bu-rcs/bu-xnat/wiki/ServiceNow-2.0)  
- [ServiceNow Archive Tickets](https://github.com/bu-rcs/bu-xnat/wiki/ServiceNow-Archive)  
- [Yaxil](https://github.com/bu-rcs/bu-xnat/wiki/Yaxil)  

## Machines

| Machine | Notes |
| -- | -- |
| xnat.bu.edu | server that hosts the first installation of xnat. Currently running XNAT version 1.7.6 Build 1694. Only ssh-accessible from the SCC. |
| xnat-db.bu.edu | |
| xnat2.bu.edu | server that hosts the second installation of xnat. Currently running XNAT version 1.8.10.1 Build 52. |
| xnat2-compute.bu.edu | virtual machine. Only ssh accessible from xnat2.bu.edu. Designed to handle computations (i.e., QA routines) for xnat2. |
| nas1:/ou/cilse-cnc | [Network file storage](https://www.bu.edu/tech/services/infrastructure/storage-backup/network-file-storage/) specifically for XNAT and XNAT2 data. The [XNAT File System](https://wiki.xnat.org/documentation/understanding-the-components-of-xnat#UnderstandingtheComponentsofXNAT-XNATFileSystemStructure) lives here. |
| nas-ru1.bu.edu/CNC | [Network file storage](https://www.bu.edu/tech/services/infrastructure/storage-backup/network-file-storage/) for the Cognitive Neuroimaging Center. Scans from Center are backed up here. |

## Responsibilities & Roles:
| XNAT / CNC Role | Name | Group | Notes |   
|----------------------------------|----------|----------|----------|
| `xnat.bu.edu` user support | Kyle Kurkela / Stephanie McMains | CNC | onboards new users, troubleshooting. |
| `xnat.bu.edu` sys-admin | Mike Dugan | RCS | |
| `xnat-db.bu.edu` sys-admin | Mike Dugan | RCS | |
| `xnat2.bu.edu` user support | Kyle Kurkela / Stephanie McMains | CNC | onboards new users, troubleshooting. |
| `xnat2.bu.edu` sys-admin | Storage & Systems Administration IS&T | |
| mribkup on `xnat2.bu.edu` | Kyle Kurkela | RCS | make sure cronjobs run / troubleshoot backups |
| `nas1:/ou/cilse-cnc` monitoring | Storage Administration | IS&T | cronjob on xnat2.bu.edu that send semi-monthly storage checks to xnat-admin |
| `nas-ru1.bu.edu/CNC` monitoring | Storage Administration| IS&T | cronjob on xnat2.bu.edu that send semi-monthly storage checks to xnat-admin |

## Group Email
`xnat-admin@scv.bu.edu` is used for webserver communication from XNAT2. Email is managed by dugan@bu.edu. A list of BU staff that receives these emails can be found on xnat2.bu.edu: `/home/xnat/xnat-admin_userlist`