# Backup 

## 1. Perform Hot backup 

<pre>SQL> !rman target/

Recovery Manager: Release 19.0.0.0.0 - Production on Sat Dec 6 14:28:49 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=630975678)

RMAN> backup database plus archivelog;


Starting backup at 06-DEC-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=66 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1219152741
input archived log thread=1 sequence=6 RECID=2 STAMP=1219156193
channel ORA_DISK_1: starting piece 1 at 06-DEC-25
channel ORA_DISK_1: finished piece 1 at 06-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_annnn_TAG20251206T142954_nm7w4bo3_.bkp tag=TAG20251206T142954 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 06-DEC-25

Starting backup at 06-DEC-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 06-DEC-25
channel ORA_DISK_1: finished piece 1 at 06-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_nnndf_TAG20251206T142956_nm7w4dfg_.bkp tag=TAG20251206T142956 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 06-DEC-25

Starting backup at 06-DEC-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=7 RECID=3 STAMP=1219156221
channel ORA_DISK_1: starting piece 1 at 06-DEC-25
channel ORA_DISK_1: finished piece 1 at 06-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_annnn_TAG20251206T143021_nm7w55xk_.bkp tag=TAG20251206T143021 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 06-DEC-25

Starting Control File and SPFILE Autobackup at 06-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_06/o1_mf_s_1219156223_nm7w57ly_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-DEC-25

RMAN></pre>
<img width="860" height="230" alt="b1" src="https://github.com/user-attachments/assets/02c888cf-3759-4434-b39f-8d134d9321c3" />
<img width="1352" height="576" alt="b2" src="https://github.com/user-attachments/assets/3415ebc2-f329-4cb8-b943-466f30b82000" />

## 2. Perform Cold backup
* Shutdown the database
* Confirm database is down
<pre>SQL> SHUTDOWN IMMEDIATE;
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> SELECT status FROM v$instance;
SELECT status FROM v$instance
*
ERROR at line 1:
ORA-01034: ORACLE not available
Process ID: 0
Session ID: 0 Serial number: 0


SQL></pre>
<img width="424" height="319" alt="b3" src="https://github.com/user-attachments/assets/4cbb1cc2-826e-4775-bcfc-3bf0f1fa30c5" />

* Backup all necessary files manually like
Datafiles 
Control files 
Redo logs 
SPFILE/PFILE 

<pre>[oracle@localhost ~]$ cp /u01/app/oracle/oradata/PROD/*.dbf /backup
[oracle@localhost ~]$ cp /u01/app/oracle/oradata/PROD/control01.ctl /backup
[oracle@localhost ~]$ cp /u01/app/oracle/fast_recovery_area/PROD/control02.ctl /backup
[oracle@localhost ~]$ cp /u01/app/oracle/oradata/PROD/*.log /backup
[oracle@localhost ~]$ cp $ORACLE_HOME/dbs/spfileprod.ora /backup/</pre>
<img width="957" height="117" alt="b4" src="https://github.com/user-attachments/assets/be9f6e83-5ee3-4659-b730-26a6f73ba95e" />

* Now check it 
<pre>[oracle@localhost oradata]$ cd /backup
[oracle@localhost backup]$ ll
total 2459896
-rw-r-----. 1 oracle oinstall  10600448 Dec  6 14:55 control01.ctl
-rw-r-----. 1 oracle oinstall  10600448 Dec  6 14:55 control02.ctl
-rw-r-----. 1 oracle oinstall 209715712 Dec  6 14:55 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  6 14:55 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  6 14:55 redo03.log
-rw-r-----. 1 oracle oinstall      3584 Dec  6 14:56 spfileprod.ora
-rw-r-----. 1 oracle oinstall 566239232 Dec  6 14:55 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 933240832 Dec  6 14:55 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Dec  6 14:55 temp01.dbf
-rw-r-----. 1 oracle oinstall 361766912 Dec  6 14:55 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Dec  6 14:55 users01.dbf
[oracle@localhost backup]$ 
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Dec 6 15:41:20 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  905969664 bytes
Database Buffers	  620756992 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.</pre>
<img width="609" height="275" alt="b5" src="https://github.com/user-attachments/assets/2184c681-1568-4309-baf0-83dd16c7424d" />
<img width="794" height="420" alt="b6" src="https://github.com/user-attachments/assets/e8c46f7a-ef6e-44a4-8af5-5e968668f8b8" />

## 3. How to configure retention policy to REDUNDANCY 2

<pre>SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Sat Dec 6 15:49:06 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=630975678)

RMAN> CONFIGURE RETENTION POLICY TO REDUNDANCY 2;

using target database control file instead of recovery catalog
new RMAN configuration parameters:
CONFIGURE RETENTION POLICY TO REDUNDANCY 2;
new RMAN configuration parameters are successfully stored

RMAN>show retention policy;

RMAN configuration parameters for database with db_unique_name PROD are:
CONFIGURE RETENTION POLICY TO REDUNDANCY 2;

RMAN></pre>
<img width="864" height="459" alt="b7" src="https://github.com/user-attachments/assets/f1bed539-93db-4741-aeab-99382749969f" />

## 4. How to configure controlfile autobackup ON 

<pre>RMAN> configure controlfile autobackup on;

new RMAN configuration parameters:
CONFIGURE CONTROLFILE AUTOBACKUP ON;
new RMAN configuration parameters are successfully stored

RMAN> show all;

RMAN configuration parameters for database with db_unique_name PROD are:
CONFIGURE RETENTION POLICY TO REDUNDANCY 2;
CONFIGURE BACKUP OPTIMIZATION OFF; # default
CONFIGURE DEFAULT DEVICE TYPE TO DISK; # default
CONFIGURE CONTROLFILE AUTOBACKUP ON;
CONFIGURE CONTROLFILE AUTOBACKUP FORMAT FOR DEVICE TYPE DISK TO '%F'; # default
CONFIGURE DEVICE TYPE DISK PARALLELISM 1 BACKUP TYPE TO BACKUPSET; # default
CONFIGURE DATAFILE BACKUP COPIES FOR DEVICE TYPE DISK TO 1; # default
CONFIGURE ARCHIVELOG BACKUP COPIES FOR DEVICE TYPE DISK TO 1; # default
CONFIGURE MAXSETSIZE TO UNLIMITED; # default
CONFIGURE ENCRYPTION FOR DATABASE OFF; # default
CONFIGURE ENCRYPTION ALGORITHM 'AES128'; # default
CONFIGURE COMPRESSION ALGORITHM 'BASIC' AS OF RELEASE 'DEFAULT' OPTIMIZE FOR LOAD TRUE ; # default
CONFIGURE RMAN OUTPUT TO KEEP FOR 7 DAYS; # default
CONFIGURE ARCHIVELOG DELETION POLICY TO NONE; # default
CONFIGURE SNAPSHOT CONTROLFILE NAME TO '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/snapcf_prod.f'; # default

RMAN></pre>
<img width="1217" height="537" alt="b8" src="https://github.com/user-attachments/assets/ed1c4882-693d-44d7-8943-e9ce3faf298e" />


## 5. How to delete obsolete and Expired backup via RMAN


## 6. How to take Incremental level 1 (Cumulative & Differential) & level 0 incremental backup

## 7. How to configure RMAN Default Channels 


## 8. How to take Compressed RMAN Backups in RMAN

## 9. Command to check backup status, its completion & running status

## 10. How to delete archivelog keeping 2 days logs


## 11. How to kill/disconnect RMAN Backup session

## 12. How to backup controlfile to trace 






