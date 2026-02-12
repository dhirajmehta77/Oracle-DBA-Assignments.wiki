# Recovery 

## How to recover SYSTEM datafile by RMAN

* if there is system datafile is available then we have to remove it first
<pre>[oracle@localhost PROD]$ cd /u01/app/oracle/oradata/PROD
[oracle@localhost PROD]$ ll
total 2479876
-rw-r-----. 1 oracle oinstall  10600448 Dec  7 13:12 control01.ctl
-rw-r-----. 1 oracle oinstall 209715712 Dec  7 12:59 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  7 13:12 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  7 12:58 redo03.log
-rw-r-----. 1 oracle oinstall 576724992 Dec  7 13:11 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Dec  7 13:11 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Dec  7 12:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 361766912 Dec  7 13:11 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Dec  7 12:59 users01.dbf
[oracle@localhost PROD]$ rm -rf system01.dbf
[oracle@localhost PROD]$ ll
total 1548028
-rw-r-----. 1 oracle oinstall  10600448 Dec  8 13:17 control01.ctl
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:16 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:16 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:17 redo03.log
-rw-r-----. 1 oracle oinstall 576724992 Dec  8 13:16 sysaux01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Dec  7 12:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 361766912 Dec  8 13:16 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Dec  8 13:16 users01.dbf
[oracle@localhost PROD]$</pre>
<img width="612" height="436" alt="r1" src="https://github.com/user-attachments/assets/3abfd3d2-4e8f-41e8-86f8-5eab715af809" />
* shut down the database 
* start the database in mountstate 
<pre>SQL> shut immediate 
ORA-01116: error in opening database file 1
ORA-01110: data file 1: '/u01/app/oracle/oradata/PROD/system01.dbf'
ORA-27041: unable to open file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 3
SQL> SHUTDOWN ABORT;
ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  905969664 bytes
Database Buffers	  620756992 bytes
Redo Buffers		    7876608 bytes
Database mounted.</pre>
<img width="608" height="316" alt="image" src="https://github.com/user-attachments/assets/aedbd439-b104-414a-86f8-831059e5d358" />
* Find SYSTEM datafile number
<pre>SQL> select file#, name from v$datafile;

FILE# NAME
----- ------------------------------------------------------------------------------------------
    1 /u01/app/oracle/oradata/PROD/system01.dbf
    3 /u01/app/oracle/oradata/PROD/sysaux01.dbf
    4 /u01/app/oracle/oradata/PROD/undotbs01.dbf
    7 /u01/app/oracle/oradata/PROD/users01.dbf</pre>
<img width="467" height="161" alt="image" src="https://github.com/user-attachments/assets/9b8fea67-1d31-4ddd-b3b2-a9ba2dccdfea" />

* Now start RMAN
* Run restore command
* Recover SYSTEM datafile
<pre>SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Dec 8 13:56:30 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=630975678, not open)

RMAN> restore datafile 1;

Starting restore at 08-DEC-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PROD/system01.dbf
channel ORA_DISK_1: reading from backup piece /backup/rman_0s4ao582_1_1.bkp
channel ORA_DISK_1: piece handle=/backup/rman_0s4ao582_1_1.bkp tag=TAG20251207T125842
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:15
Finished restore at 08-DEC-25

RMAN> recover datafile 1;

Starting recover at 08-DEC-25
using channel ORA_DISK_1

starting media recovery
media recovery complete, elapsed time: 00:00:00

Finished recover at 08-DEC-25</pre>

<img width="821" height="572" alt="image" src="https://github.com/user-attachments/assets/20eb829d-d5b4-43fd-ad0e-0ad37b5428ea" />
* now open the database 
<pre>SQL> alter database open;

Database altered.

SQL></pre>
<img width="271" height="104" alt="image" src="https://github.com/user-attachments/assets/f80bac53-a717-4b0e-b406-a1128799d00b" />

* check it physically 
<pre>[oracle@localhost PROD]$ ll
total 2479876
-rw-r-----. 1 oracle oinstall  10600448 Dec  8 14:10 control01.ctl
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 14:09 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:58 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:58 redo03.log
-rw-r-----. 1 oracle oinstall 576724992 Dec  8 14:04 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Dec  8 14:04 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Dec  7 12:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 361766912 Dec  8 14:04 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Dec  8 13:58 users01.dbf
[oracle@localhost PROD]$</pre>
<img width="613" height="225" alt="r6" src="https://github.com/user-attachments/assets/4d358dd3-51fd-46ba-aa60-25e242668986" />


## 2. How to recover SYSAUX datafile by RMAN
* when database is down
* if there is sysaux datafile is available then we have to remove it first 
<pre>[oracle@localhost PROD]$ ll
total 2479876
-rw-r-----. 1 oracle oinstall  10600448 Dec  8 14:19 control01.ctl
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 14:19 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:58 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:58 redo03.log
-rw-r-----. 1 oracle oinstall 576724992 Dec  8 14:18 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Dec  8 14:18 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Dec  7 12:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 361766912 Dec  8 14:18 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Dec  8 13:58 users01.dbf
[oracle@localhost PROD]$ rm -rf sysaux01.dbf
[oracle@localhost PROD]$ ll
total 1916664
-rw-r-----. 1 oracle oinstall  10600448 Dec  8 14:20 control01.ctl
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 14:20 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:58 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 13:58 redo03.log
-rw-r-----. 1 oracle oinstall 954212352 Dec  8 14:20 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Dec  7 12:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 361766912 Dec  8 14:20 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Dec  8 14:20 users01.dbf
[oracle@localhost PROD]$</pre>
<img width="640" height="436" alt="image" src="https://github.com/user-attachments/assets/eb6d3b3c-d5a5-40db-8da7-af6b0b06620a" />

* startup the database in mount state 
* find sysaux datafile number 
* Now start RMAN
* Run restore command
* Recover SYSTEM datafile
* then open the database 
<pre>SQL> shut immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  905969664 bytes
Database Buffers	  620756992 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> select file#, name from v$datafile;

FILE# NAME
----- ------------------------------------------------------------------------------------------
    1 /u01/app/oracle/oradata/PROD/system01.dbf
    3 /u01/app/oracle/oradata/PROD/sysaux01.dbf
    4 /u01/app/oracle/oradata/PROD/undotbs01.dbf
    7 /u01/app/oracle/oradata/PROD/users01.dbf

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Dec 8 14:23:31 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=630975678, not open)

RMAN> restore datafile 3;

Starting restore at 08-DEC-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=45 device type=DISK

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PROD/sysaux01.dbf
channel ORA_DISK_1: reading from backup piece /backup/rman_0s4ao582_1_1.bkp
channel ORA_DISK_1: piece handle=/backup/rman_0s4ao582_1_1.bkp tag=TAG20251207T125842
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:07
Finished restore at 08-DEC-25

RMAN> recover datafile 3;

Starting recover at 08-DEC-25
using channel ORA_DISK_1

starting media recovery

archived log for thread 1 with sequence 16 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_16_nmbc649q_.arc
archived log for thread 1 with sequence 17 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_08/o1_mf_1_17_nmf0l95t_.arc
archived log for thread 1 with sequence 18 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_08/o1_mf_1_18_nmf31xhn_.arc
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_16_nmbc649q_.arc thread=1 sequence=16
media recovery complete, elapsed time: 00:00:01
Finished recover at 08-DEC-25

RMAN> exit 


Recovery Manager complete.

SQL> alter database open;

Database altered.

SQL></pre>
<img width="883" height="551" alt="image" src="https://github.com/user-attachments/assets/3ad71326-2d37-45d7-b80a-9829febb91cb" />
<img width="1362" height="562" alt="image" src="https://github.com/user-attachments/assets/3cb398b0-b1ac-48b0-b194-f05db9791702" />
<img width="249" height="103" alt="image" src="https://github.com/user-attachments/assets/db2cec82-bad6-462d-a41a-61d49fbbbe17" />


## 3. How to recover USERS datafile by RMAN

* when database is in open running
* if there is sysaux datafile is available then we have to remove it first 
<pre>[oracle@localhost PROD]$ cd /u01/app/oracle/oradata/PROD
[oracle@localhost PROD]$ ll
total 2479872
-rw-r-----. 1 oracle oinstall  10600448 Dec  8 15:00 control01.ctl
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 15:00 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 14:57 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 14:57 redo03.log
-rw-r-----. 1 oracle oinstall 576724992 Dec  8 14:57 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Dec  8 14:57 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Dec  7 12:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 361766912 Dec  8 14:57 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Dec  8 14:57 users01.dbf
[oracle@localhost PROD]$ rm -rf users01.dbf</pre>
<img width="624" height="237" alt="image" src="https://github.com/user-attachments/assets/fcd3b106-d67d-434a-b8da-1c51fa0953bc" />

* offline the datafile 
* start RMAN 
* run restore command 
* run recover command 
<pre>SQL> ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/users01.dbf' OFFLINE;

Database altered.

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Dec 8 15:03:37 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=630975678)

RMAN> RESTORE DATAFILE '/u01/app/oracle/oradata/PROD/users01.dbf';

Starting restore at 08-DEC-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: reading from backup piece /backup/rman_0s4ao582_1_1.bkp
channel ORA_DISK_1: piece handle=/backup/rman_0s4ao582_1_1.bkp tag=TAG20251207T125842
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 08-DEC-25

RMAN> RECOVER DATAFILE '/u01/app/oracle/oradata/PROD/users01.dbf';

Starting recover at 08-DEC-25
using channel ORA_DISK_1

starting media recovery

archived log for thread 1 with sequence 16 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_16_nmbc649q_.arc
archived log for thread 1 with sequence 17 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_08/o1_mf_1_17_nmf0l95t_.arc
archived log for thread 1 with sequence 18 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_08/o1_mf_1_18_nmf31xhn_.arc
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_12_07/o1_mf_1_16_nmbc649q_.arc thread=1 sequence=16
media recovery complete, elapsed time: 00:00:00
Finished recover at 08-DEC-25
SQL> ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/users01.dbf' ONLINE;

Database altered.

SQL></pre>

<img width="803" height="506" alt="r12" src="https://github.com/user-attachments/assets/66be3198-d14b-405f-9ac0-6c97d5d13cd0" />
<img width="1357" height="297" alt="r13" src="https://github.com/user-attachments/assets/68a55486-4ca2-4607-b193-fbac1f75b54e" />
<img width="727" height="102" alt="r14" src="https://github.com/user-attachments/assets/19a6e4e7-028d-4c78-a92a-51c94f025bbe" />

* verify 
<pre>[oracle@localhost PROD]$ ll
total 2479872
-rw-r-----. 1 oracle oinstall  10600448 Dec  8 18:42 control01.ctl
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 18:42 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 14:57 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Dec  8 14:57 redo03.log
-rw-r-----. 1 oracle oinstall 576724992 Dec  8 14:57 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Dec  8 18:32 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Dec  7 12:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 361766912 Dec  8 18:32 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Dec  8 15:10 users01.dbf
[oracle@localhost PROD]$ </pre>
<img width="622" height="228" alt="image" src="https://github.com/user-attachments/assets/30d4b24b-1d07-4cdd-a3c3-575577a34f72" />

## 4. How to create Recovery Catalog 

## 5. How to recover corrupted block

## 6. How to recover dropped tablespace with RMAN

## 7. Recovery of drop table with purge condition using current SCN

## 8. How to recover drop table from recyclebin using flashback 

## 9. Restore control file when it lost without any backup 


# Expdp/Impdp 

## 1. commands to check expdp jobs status 

<img width="1256" height="109" alt="image" src="https://github.com/user-attachments/assets/f0f89858-f404-43f3-9d82-faea08d3b0bd" />

## 2. How to start & stop expdp jobs

### TO stop 
* <img width="528" height="29" alt="image" src="https://github.com/user-attachments/assets/beb42893-dd01-4dfa-8afd-32781dd36541" />
* <img width="682" height="492" alt="image" src="https://github.com/user-attachments/assets/19a8f31f-1bdd-4370-a387-1161ebae1e9b" />
* <img width="1278" height="212" alt="image" src="https://github.com/user-attachments/assets/d8d44ff5-fb5f-4067-b077-f1fa38451f0e" />

### TO start
* <img width="812" height="238" alt="image" src="https://github.com/user-attachments/assets/333d1e17-a134-483d-981a-5b0b63c63ae3" />
* <img width="647" height="32" alt="image" src="https://github.com/user-attachments/assets/3b61a5f4-97a4-4c6c-bf82-5d6de9caa47d" />
* <img width="1280" height="113" alt="image" src="https://github.com/user-attachments/assets/7c217e1e-0a8d-4327-b128-0de545f48a91" />


## 3. How to kill expdp/impdp jobs 
### First we have to check which job is running
<img width="1278" height="115" alt="image" src="https://github.com/user-attachments/assets/686a8250-04f0-49bc-be16-8678f286986b" />
<img width="767" height="255" alt="image" src="https://github.com/user-attachments/assets/b4620602-c455-47b7-b77f-87991f1dcfed" />
<img width="562" height="151" alt="image" src="https://github.com/user-attachments/assets/1b05bef5-9a57-436f-a391-a0505776c082" />

### Verify
<img width="969" height="118" alt="image" src="https://github.com/user-attachments/assets/50978e25-be18-458d-86b5-62085cbfa698" />

## 4. How to export a schema from 12c and import in 19c
NULL

## 5. How to take expdp of schemas & tables 
### SCHEMA
<img width="1211" height="625" alt="image" src="https://github.com/user-attachments/assets/5ab57ce8-3d91-4f10-bc88-ccc0938a4e7a" />

### TABLE
<img width="1273" height="420" alt="image" src="https://github.com/user-attachments/assets/299581cb-a143-4b20-ab56-351bc443d3f3" />

## 6. How to take backup of data only of specific schema
<img width="1309" height="424" alt="image" src="https://github.com/user-attachments/assets/68320ad2-90c2-4559-964c-f91c72ef19d8" />

## 7. How to take backup of only metadata of specific schema
<img width="1314" height="428" alt="image" src="https://github.com/user-attachments/assets/354685ca-019c-420a-8eeb-309fade1e469" />

## 8. perform remap schema <HR:SHA> 




## 9. perform remap table <EMPLOYEE:EMPP>

## 10. How to run export/import backup via NOHUP
<img width="1027" height="107" alt="image" src="https://github.com/user-attachments/assets/0bbd47ab-2bcd-4b18-96e3-97732941d608" />

### OS Level Check
<img width="622" height="64" alt="image" src="https://github.com/user-attachments/assets/554b284a-ea42-45ff-8cd5-5aeb14a84bb0" />

### Check nohup.out File (Live Monitoring)
<img width="823" height="347" alt="image" src="https://github.com/user-attachments/assets/e4cc2c84-9131-4c93-9742-82813dc3b600" />






