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
* first preview 

<pre>RMAN> report obsolete;

RMAN retention policy will be applied to the command
RMAN retention policy is set to redundancy 2
Report of obsolete backups and copies
Type                 Key    Completion Time    Filename/Handle
-------------------- ------ ------------------ --------------------
Archive Log          1      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_5_nm7rrdbd_.arc
Archive Log          2      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_6_nm7w49no_.arc
Backup Set           1      06-DEC-25         
  Backup Piece       1      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_annnn_TAG20251206T142954_nm7w4bo3_.bkp
Backup Set           2      06-DEC-25         
  Backup Piece       2      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_nnndf_TAG20251206T142956_nm7w4dfg_.bkp
Archive Log          3      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_7_nm7w55o8_.arc
Backup Set           3      06-DEC-25         
  Backup Piece       3      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_annnn_TAG20251206T143021_nm7w55xk_.bkp
Archive Log          4      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_8_nmb6b6y0_.arc
Backup Set           4      06-DEC-25         
  Backup Piece       4      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_06/o1_mf_s_1219156223_nm7w57ly_.bkp
Archive Log          5      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_9_nmb6j27g_.arc
Backup Set           5      07-DEC-25         
  Backup Piece       5      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T113907_nmb6j3go_.bkp
Backup Set           6      07-DEC-25         
  Backup Piece       6      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_nnndf_TAG20251207T113910_nmb6jc5o_.bkp
Archive Log          6      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_10_nmb6k04j_.arc
Backup Set           7      07-DEC-25         
  Backup Piece       7      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T113936_nmb6k0j7_.bkp
Backup Set           8      07-DEC-25         
  Backup Piece       8      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219232377_nmb6k23g_.bkp
Archive Log          7      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_11_nmb6sm00_.arc
Backup Set           9      07-DEC-25         
  Backup Piece       9      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T114411_nmb6sm8o_.bkp

RMAN></pre>
<img width="1355" height="526" alt="r1" src="https://github.com/user-attachments/assets/95de5b1d-f37d-45ba-a984-6a47d55d37a6" />


<pre>RMAN> delete obsolete;

RMAN retention policy will be applied to the command
RMAN retention policy is set to redundancy 2
using channel ORA_DISK_1
Deleting the following obsolete backups and copies:
Type                 Key    Completion Time    Filename/Handle
-------------------- ------ ------------------ --------------------
Archive Log          1      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_5_nm7rrdbd_.arc
Archive Log          2      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_6_nm7w49no_.arc
Backup Set           1      06-DEC-25         
  Backup Piece       1      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_annnn_TAG20251206T142954_nm7w4bo3_.bkp
Backup Set           2      06-DEC-25         
  Backup Piece       2      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_nnndf_TAG20251206T142956_nm7w4dfg_.bkp
Archive Log          3      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_7_nm7w55o8_.arc
Backup Set           3      06-DEC-25         
  Backup Piece       3      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_annnn_TAG20251206T143021_nm7w55xk_.bkp
Archive Log          4      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_8_nmb6b6y0_.arc
Backup Set           4      06-DEC-25         
  Backup Piece       4      06-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_06/o1_mf_s_1219156223_nm7w57ly_.bkp
Archive Log          5      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_9_nmb6j27g_.arc
Backup Set           5      07-DEC-25         
  Backup Piece       5      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T113907_nmb6j3go_.bkp
Backup Set           6      07-DEC-25         
  Backup Piece       6      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_nnndf_TAG20251207T113910_nmb6jc5o_.bkp
Archive Log          6      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_10_nmb6k04j_.arc
Backup Set           7      07-DEC-25         
  Backup Piece       7      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T113936_nmb6k0j7_.bkp
Backup Set           8      07-DEC-25         
  Backup Piece       8      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219232377_nmb6k23g_.bkp
Archive Log          7      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_11_nmb6sm00_.arc
Backup Set           9      07-DEC-25         
  Backup Piece       9      07-DEC-25          /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T114411_nmb6sm8o_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_5_nm7rrdbd_.arc RECID=1 STAMP=1219152741
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_6_nm7w49no_.arc RECID=2 STAMP=1219156193
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_annnn_TAG20251206T142954_nm7w4bo3_.bkp RECID=1 STAMP=1219156194
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_nnndf_TAG20251206T142956_nm7w4dfg_.bkp RECID=2 STAMP=1219156196
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_06/o1_mf_1_7_nm7w55o8_.arc RECID=3 STAMP=1219156221
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_06/o1_mf_annnn_TAG20251206T143021_nm7w55xk_.bkp RECID=3 STAMP=1219156221
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_8_nmb6b6y0_.arc RECID=4 STAMP=1219232159
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_06/o1_mf_s_1219156223_nm7w57ly_.bkp RECID=4 STAMP=1219156223
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_9_nmb6j27g_.arc RECID=5 STAMP=1219232347
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T113907_nmb6j3go_.bkp RECID=5 STAMP=1219232347
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_nnndf_TAG20251207T113910_nmb6jc5o_.bkp RECID=6 STAMP=1219232355
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_10_nmb6k04j_.arc RECID=6 STAMP=1219232376
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T113936_nmb6k0j7_.bkp RECID=7 STAMP=1219232376
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219232377_nmb6k23g_.bkp RECID=8 STAMP=1219232378
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_11_nmb6sm00_.arc RECID=7 STAMP=1219232651
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T114411_nmb6sm8o_.bkp RECID=9 STAMP=1219232651
Deleted 16 objects


RMAN></pre>

<img width="1353" height="523" alt="r2" src="https://github.com/user-attachments/assets/00f22149-37b1-4510-9c02-0f64eb6c3c3b" />

* First mark expired to cross-check
* Then delete expired
* To delete expired archive logs

<pre>RMAN> CROSSCHECK BACKUP;

using channel ORA_DISK_1
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_nnndf_TAG20251207T114414_nmb6spv0_.bkp RECID=10 STAMP=1219232654
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T114440_nmb6tjb9_.bkp RECID=11 STAMP=1219232680
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219232681_nmb6tkt0_.bkp RECID=12 STAMP=1219232681
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T114448_nmb6trv5_.bkp RECID=13 STAMP=1219232688
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_nnndf_TAG20251207T114452_nmb6twbj_.bkp RECID=14 STAMP=1219232692
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_annnn_TAG20251207T114517_nmb6vow9_.bkp RECID=15 STAMP=1219232717
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219232719_nmb6vqf8_.bkp RECID=16 STAMP=1219232719
Crosschecked 7 objects


RMAN> DELETE EXPIRED BACKUP;

using channel ORA_DISK_1
specification does not match any backup in the repository

RMAN> DELETE EXPIRED ARCHIVELOG ALL;

released channel: ORA_DISK_1
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=53 device type=DISK
specification does not match any archived log in the repository

RMAN></pre>

<img width="1362" height="536" alt="r3" src="https://github.com/user-attachments/assets/fc5842bf-c181-4020-a00a-805c62b8b3fa" />
<img width="617" height="168" alt="r4" src="https://github.com/user-attachments/assets/c3ce71fa-5f13-489b-a7ab-85b2ed99b4ac" />

## 6. How to take Incremental level 1 (Cumulative & Differential) & level 0 incremental backup

* Level 0 Incremental Backup 
* Level 0 is the base backup (full).
* It must be taken before Level 1 backups.
<pre>RMAN> BACKUP INCREMENTAL LEVEL 0 DATABASE;

Starting backup at 07-DEC-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 0 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-DEC-25
channel ORA_DISK_1: finished piece 1 at 07-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_nnnd0_TAG20251207T121549_nmb8nx8v_.bkp tag=TAG20251207T121549 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 07-DEC-25

Starting Control File and SPFILE Autobackup at 07-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219234564_nmb8odyc_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-DEC-25

RMAN></pre>
<img width="1362" height="404" alt="r5" src="https://github.com/user-attachments/assets/bfb84e33-6943-4e20-9991-3ca134d8f7de" />


* Level 1 DIFFERENTIAL Incremental Backup
* Backs up only blocks changed since the last Level 0 or Level 1 incremental backup.

<pre>RMAN> BACKUP INCREMENTAL LEVEL 1 DATABASE;

Starting backup at 07-DEC-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 1 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-DEC-25
channel ORA_DISK_1: finished piece 1 at 07-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_nnnd1_TAG20251207T122138_nmb8zv95_.bkp tag=TAG20251207T122138 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 07-DEC-25

Starting Control File and SPFILE Autobackup at 07-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219234914_nmb90bm5_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-DEC-25

RMAN></pre>
<img width="1361" height="410" alt="r6" src="https://github.com/user-attachments/assets/5a6293ef-2006-416e-bc84-569edd29b44d" />

* Level 1 CUMULATIVE Incremental Backup
* Backs up all blocks changed since the last Level 0 backup (ignores previous Level 1).
<pre>RMAN> BACKUP INCREMENTAL LEVEL 1 CUMULATIVE DATABASE;

Starting backup at 07-DEC-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 1 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-DEC-25
channel ORA_DISK_1: finished piece 1 at 07-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_12_07/o1_mf_nnnd1_TAG20251207T122524_nmb96wh0_.bkp tag=TAG20251207T122524 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 07-DEC-25

Starting Control File and SPFILE Autobackup at 07-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219235139_nmb97cso_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-DEC-25

RMAN></pre>
<img width="1361" height="408" alt="r7" src="https://github.com/user-attachments/assets/2eca89fd-3a86-4be4-988b-685b09c5d4c9" />

## 7. How to configure RMAN Default Channels 


<pre>RMAN> CONFIGURE CHANNEL DEVICE TYPE DISK FORMAT '/backup/rman_%U.bkp';

new RMAN configuration parameters:
CONFIGURE CHANNEL DEVICE TYPE DISK FORMAT   '/backup/rman_%U.bkp';
new RMAN configuration parameters are successfully stored
released channel: ORA_DISK_1

RMAN></pre>

<img width="653" height="155" alt="r8" src="https://github.com/user-attachments/assets/0546a96b-c343-48ed-baa0-d63e282cfaf0" />

## 8. How to take Compressed RMAN Backups in RMAN

<pre>RMAN> BACKUP AS COMPRESSED BACKUPSET DATABASE;

Starting backup at 07-DEC-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=53 device type=DISK
channel ORA_DISK_1: starting compressed full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-DEC-25
channel ORA_DISK_1: finished piece 1 at 07-DEC-25
piece handle=/backup/rman_0n4ao3n0_1_1.bkp tag=TAG20251207T123232 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:35
Finished backup at 07-DEC-25

Starting Control File and SPFILE Autobackup at 07-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_12_07/o1_mf_s_1219235587_nmb9ocwr_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-DEC-25

RMAN></pre>
<img width="1114" height="411" alt="r9" src="https://github.com/user-attachments/assets/2cb87e5c-f7bf-44b1-bbee-d57279c99a56" />

## 9. Command to check backup status, its completion & running status

<pre>SQL> SELECT SESSION_KEY,INPUT_TYPE,STATUS,START_TIME,END_TIME,ROUND(ELAPSED_SECONDS/60) "DURATION_MIN"FROM   V$RMAN_BACKUP_JOB_DETAILS ORDER  BY START_TIME DESC;

SESSION_KEY INPUT_TYPE	  STATUS		  START_TIM END_TIME  DURATION_MIN
----------- ------------- ----------------------- --------- --------- ------------
	  7 DB FULL	  COMPLETED		  07-DEC-25 07-DEC-25		54
	  1 DB FULL	  COMPLETED		  06-DEC-25 06-DEC-25		 0

SQL></pre>
<img width="1354" height="173" alt="r10" src="https://github.com/user-attachments/assets/18ffeca9-befb-425f-8749-0fb8be6a4b2b" />

* running status 
<pre>SQL> SELECT SESSION_KEY,INPUT_TYPE,STATUS,START_TIME,END_TIME,ROUND(ELAPSED_SECONDS/60) "DURATION_MIN"FROM   V$RMAN_BACKUP_JOB_DETAILS WHERE STATUS='RUNNING';

no rows selected

SQL></pre>

<img width="1345" height="117" alt="r11" src="https://github.com/user-attachments/assets/e78f9725-417e-4127-b75c-3318a0734782" />

## 10. How to delete archivelog keeping 2 days logs

* Before deleting, always crosscheck to remove missing entries first:
<pre>RMAN> CROSSCHECK ARCHIVELOG ALL;

using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=73 device type=DISK
validation succeeded for archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_12_nmb6tj18_.arc RECID=8 STAMP=1219232680
validation succeeded for archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_13_nmb6trkr_.arc RECID=9 STAMP=1219232688
validation succeeded for archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_14_nmb6volw_.arc RECID=10 STAMP=1219232717
Crosschecked 3 objects


RMAN> DELETE NOPROMPT ARCHIVELOG UNTIL TIME 'SYSDATE-2';

released channel: ORA_DISK_1
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=73 device type=DISK
specification does not match any archived log in the repository

RMAN></pre>
<img width="1243" height="412" alt="r12" src="https://github.com/user-attachments/assets/fd1859e1-304c-410d-9858-681dde0ece02" />

## 11. How to kill/disconnect RMAN Backup session


## 12. How to backup controlfile to trace 


<pre>SQL> ALTER DATABASE BACKUP CONTROLFILE TO TRACE;

Database altered.

SQL></pre>

<img width="448" height="100" alt="r13" src="https://github.com/user-attachments/assets/44c17d58-5437-46cf-84b1-f959aed1361a" />




