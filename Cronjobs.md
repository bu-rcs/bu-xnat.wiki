## xnat2.bu.edu
- mribkup
  - check storage email xnat admins 1st and 15th each month  
`30 3 1,15 * * /home/mribkup/xnat-mribkup/check_storage.sh | mail -s "CILSE-CNC" xnat-admin@scv.bu.edu`
  - check for 2-week old data not compressed, and compress it daily at 6am  
`0 6 * * * /home/mribkup/xnat-mribkup/dicom_maketar_xnat2.sh`
  - check for new data and sort it daily at 11pm  
`0 23 * * * /home/mribkup/xnat-mribkup/dicom_sort_xnat2.sh >> /home/mribkup/xnat-mribkup/cron.log 2>&1` 
- xnat
  - dump the xnat database daily to /data/pg_dump 
`0 22 * * * /data/pgsql_backup.sh`
  - This was modified on 9/19/2024 by Brian to use the "-F c" option for pg_dump, which uses a binary Postgres format that enables faster restores if needed. The backup file is then compressed with `gzip -9`. 
  - Backups older than 90 days are automatically deleted in that same script.
- System-wide 
```
[mhorn@xnat ~]$ ls /etc/cron.d
0hourly  raid-check  savestats  sysstat
```
```
[mhorn@xnat ~]$ ls /etc/cron.hourly/
0anacron
```
## xnat.bu.edu
- System-wide 
```
[mhorn@xnat ~]$ ls /etc/cron.d
0hourly  raid-check  savestats  sysstat
```
```
[mhorn@xnat ~]$ ls /etc/cron.daily/
certwatch  logrotate  man-db.cron  mlocate
```
```
[mhorn@xnat ~]$ ls /etc/cron.hourly/
0anacron
```
## xnat-db.bu.edu
- postgres
```
0 22 * * * /var/lib/pgsql/scripts/pgsql_backup.sh
```
- System-wide 
```
[xnat@xnat ~]$ ls /etc/cron.d
0hourly  raid-check  savestats  sysstat
```
```
[xnat@xnat ~]$ ls /etc/cron.daily/
certwatch  logrotate  man-db.cron  mlocate
```
```
[mhorn@xnat ~]$ ls /etc/cron.hourly/
0anacron
```