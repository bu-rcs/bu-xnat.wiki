# Background
### Scanner
There is a 3T Siemens MAGNETOM Prisma MRI scanner in the CNC. The system OS and software suite was upgraded to Siemens XA30 in 03/2024. This had considerable changes to operation, file-naming convention, file-storage convention, and processing.
### Images
Images are originally stored on the MRI console itself. It has about a 2-week local lifetime on the system and is set to automatically remove old files as new ones are acquired. The machine uses the conventional medical imaging standard called DICOMs, which contain both imaging data (2D, 3D, or 4D) as-well as metadata that contain critical information about the scan parameters. The scanner also hosts RAW data, which contains data before the standardized Fourier transforms are applied. This is useful for some researches interested in looking at improving the scan physics. 
### External Machines
There's a number of machines that are used and involved in to workflow. This is a list of the machines:
  - **xnat.db.bu.edu**  
  1 of 2 VMs that host the BU XNAT-1 system. This machine is host of the postgresql database and caching.
  - **xnat.bu.edu**  
  2 of 2 VMs that hosts the BU XNAT-1 system. This machine is host of the tomcat, nginx, and java app. 
  - **nas1:/ou/cilse-cnc**  
  1 of 2 Linux NAS machines that hosts the actual XNAT install. This includes the WAR file, data, pre-archive, etc. 
  - **nas2:/ou/cilse-cnc**  
  2 of 2 Linux NAS machines that I can't tell what it does. It's mounted RO. 
  - **nas-ru1.bu.edu**   
  Windows mount for the scan data. This is the alternative plain-sorted backup of the imaging data. 
  - **xnat2.bu.edu**  
  The new VM that hosts the BU XNAT-2 system. This machine hosts all working process of XNAT. 
### Workflow
1. Scan is acquired on the MRI machine and images (DICOMS) are stored locally on the scanner.
2. Images are pushed to Windows NAS (nas-ru1.bu.edu:/DATA/tmp) from the scanner. 
3. Images are separately pushed to BU XNAT-1 (xnat.bu.edu). Pushed automatically to xnat2 by the scanner, the scanning software is configured to do this. push to xnat1 was automatic, that can now be triggered automatically.
4. Each night, a cronjob on xnat2.bu.edu is run under service user mribkup. This cronjob does 2 things to the images in nas-ru1.bu.edu:/DATA/tmp
  a. Sort the new DICOMS into nas-ru1.bu.edu:/DATA/INVESTIGATORS by the lab PI. Once sorted, removed from /DATA/tmp. 
  b. Archives (tar and zip) studies within nas-ru1.bu.edu:/DATA/INVESTIGATORS that are older than 2-weeks old. 
5. Cronjob runs daily on xnat2.bu.edu under service user mribkup. This cronjob checks the storage utility on nas-ru1.bu.edu and nas1:/ou/cilse-cnc. 
6. Once pushed to BU XNAT-2 (xnat2.bu.edu), images are stored in the "prearchive" folder (`/data/xnat/prearchive`) and automatically sorted/tagged by the xnat software. This data is stored on nas1:/ou/cilse-cnc.  