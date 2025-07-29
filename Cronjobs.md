# cronjobs

This page contains information on the currently running [cronjobs](https://chatgpt.com/share/688916ec-71d8-8007-9fec-8362275c68fd).

## xnat2.bu.edu

Below are short descriptions cronjobs running on `xnat2.bu.edu`.

### user: `mribkup`

Below are short descriptions of cronjobs running for the `mribkup` user on `xnat2.bu.edu`.

```
[mribkup@xnat2 ~]$ crontab -l
30 3 1,15 * * /home/mribkup/xnat-mribkup/check_storage.sh | mail -s "CILSE-CNC" xnat-admin@scv.bu.edu
0 6 * * * /home/mribkup/xnat-mribkup/dicom_maketar_xnat2.sh 
0 23 * * * /home/mribkup/xnat-mribkup/dicom_sort_xnat2.sh >> /home/mribkup/xnat-mribkup/cron.log 2>&1
```

  - check storage status and email xnat admins on the 1st and 15th of each month  
`30 3 1,15 * * /home/mribkup/xnat-mribkup/check_storage.sh | mail -s "CILSE-CNC" xnat-admin@scv.bu.edu`
  - check for 2-week old data not compressed and compress it daily at 6am  
`0 6 * * * /home/mribkup/xnat-mribkup/dicom_maketar_xnat2.sh`
  - check for new data and sort it daily at 11pm  
`0 23 * * * /home/mribkup/xnat-mribkup/dicom_sort_xnat2.sh >> /home/mribkup/xnat-mribkup/cron.log 2>&1` 
### user: `xnat`

Below are short descriptions of cronjobs running for the `xnat` user.

```
[xnat@xnat2 ~]$ crontab -l
0 22 * * * /data/pg_dump/pgsql_backup.sh
```

  - dump the xnat database daily to /data/pg_dump  
`0 22 * * * /data/pgsql_backup.sh`
  - This was modified on 9/19/2024 by Brian to use the "-F c" option for pg_dump, which uses a binary Postgres format that enables faster restores if needed. The backup file is then compressed with `gzip -9`. 
  - Backups older than 90 days are automatically deleted in that same script.
### System-wide 

Below is a list of the system wide cronjobs on `xnat2.bu.edu`.

```
[user@xnat2 ~]$ sudo ls /etc/cron.d
0hourly  compliance-scan  savestats
```
```
[user@xnat2 ~]$ sudo ls /etc/cron.hourly/
0anacron
```
## xnat.bu.edu

Below are short descriptions cronjobs running on `xnat.bu.edu`.  

### System-wide 

Below is a list of the system-wide cronjobs currently running on `xnat.bu.edu`.  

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

Below are short descriptions cronjobs running on `xnat-db.bu.edu`.  

### postgres

Below is a list of the cronjobs running for the user `postgres` on `xnat-db.bu.edu`.

```
0 22 * * * /var/lib/pgsql/scripts/pgsql_backup.sh
```
### System-wide 

Below is a list of the cronjobs running system-wide on `xnat-db.bu.edu`.  

```
[user@xnat-db ~]$ sudo ls /etc/cron.d
0hourly  raid-check  savestats  sysstat
```
```
[user@xnat-db ~]$ sudo ls /etc/cron.daily/
certwatch  logrotate  man-db.cron  mlocate
```
```
[user@xnat-db ~]$ sudo ls /etc/cron.hourly/
0anacron
```