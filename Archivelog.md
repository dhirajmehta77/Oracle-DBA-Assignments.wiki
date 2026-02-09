# How to set recovery file destination to '/u01/app/oracle/FRA'

##  First of all we check the current location of FRA
<pre>
SQL> show parameter reco

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time        integer     7
db_recovery_file_dest                string      +FRA1
db_recovery_file_dest_size           big integer 8256M
db_unrecoverable_scn_tracking        boolean     TRUE
recovery_parallelism                 integer     0
remote_recovery_file_dest            string
</pre>
<img width="756" height="156" alt="image" src="https://github.com/user-attachments/assets/5880e381-9039-475d-9908-320fea46d215" />
## Now we have to create the directories 
<pre>
[oracle@localhost ~]$ cd /u01/app/oracle
[oracle@localhost oracle]$ ll
total 4
drwxr-x---.  4 oracle oinstall   30 Feb  9 10:24 admin
drwxr-x---.  4 oracle asmadmin   30 Feb  9 10:27 audit
drwxr-x---.  4 oracle oinstall   34 Feb  6 13:10 cfgtoollogs
drwxr-xr-x.  2 oracle oinstall    6 Feb  5 22:07 checkpoints
drwxrwxr-x. 23 oracle oinstall 4096 Feb  5 22:07 diag
drwxrwxr-x.  3 oracle oinstall   20 Feb  5 20:56 product
[oracle@localhost oracle]$ mkdir FRA
[oracle@localhost oracle]$ ll
total 4
drwxr-x---.  4 oracle oinstall   30 Feb  9 10:24 admin
drwxr-x---.  4 oracle asmadmin   30 Feb  9 10:27 audit
drwxr-x---.  4 oracle oinstall   34 Feb  6 13:10 cfgtoollogs
drwxr-xr-x.  2 oracle oinstall    6 Feb  5 22:07 checkpoints
drwxrwxr-x. 23 oracle oinstall 4096 Feb  5 22:07 diag
drwxr-xr-x.  2 oracle oinstall    6 Feb  9 21:46 FRA
drwxrwxr-x.  3 oracle oinstall   20 Feb  5 20:56 product
</pre>
<img width="577" height="292" alt="image" src="https://github.com/user-attachments/assets/512198d0-9b88-4ff5-a2b4-54f9e6ba008b" />

## Now we will verify 
<pre>
SQL> alter system set db_recovery_file_dest='/u01/app/oracle/FRA' scope=both;

System altered.

SQL> show parameter reco

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time        integer     7
db_recovery_file_dest                string      /u01/app/oracle/FRA
db_recovery_file_dest_size           big integer 8256M
db_unrecoverable_scn_tracking        boolean     TRUE
recovery_parallelism                 integer     0
remote_recovery_file_dest            string
SQL>
</pre>
<img width="654" height="229" alt="image" src="https://github.com/user-attachments/assets/a02116d9-4f65-4762-9cd1-c4d1a5a09360" />


#  How to set recovery file destination Size to 8900MB.

* first of all we check the old value 
<pre>
SQL> show parameter reco

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time        integer     7
db_recovery_file_dest                string      /u01/app/oracle/FRA
db_recovery_file_dest_size           big integer 8256M
db_unrecoverable_scn_tracking        boolean     TRUE
recovery_parallelism                 integer     0
remote_recovery_file_dest            string
SQL>
</pre>
<img width="653" height="160" alt="image" src="https://github.com/user-attachments/assets/6edd2236-bb30-4c09-a1e8-b47e0ef3b9f3" />

## Now we will change the value and verify
<pre>
SQL> alter system set  db_recovery_file_dest_size=8900M scope=both;

System altered.

SQL> show parameter reco;

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time        integer     7
db_recovery_file_dest                string      /u01/app/oracle/FRA
db_recovery_file_dest_size           big integer 8900M
db_unrecoverable_scn_tracking        boolean     TRUE
recovery_parallelism                 integer     0
remote_recovery_file_dest            string
</pre>
<img width="660" height="212" alt="image" src="https://github.com/user-attachments/assets/ea5fb16a-efd5-4ff3-bc65-931119cb1170" />

#  How to enable archivelog

* To enable the archive log we have to take proper approval and down time coz we have to bounce the database 
## verify 
<pre>
SQL> archive log list
Database log mode              No Archive Mode
Automatic archival             Disabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     9
Current log sequence           11
</pre>
<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/deba23f0-533f-4eac-94db-7c791fbe0e9b" />

## Now we have to shut down the database and open it in mount mode
<pre>
SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1442836560 bytes
Fixed Size                  8896592 bytes
Variable Size             352321536 bytes
Database Buffers         1073741824 bytes
Redo Buffers                7876608 bytes
Database mounted.
SQL> alter database archivelog;

Database altered.

SQL> alter database open;

Database altered.

SQL> archive log list
Database log mode              Archive Mode
Automatic archival             Enabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     9
Next log sequence to archive   11
Current log sequence           11
SQL>
</pre>
<img width="484" height="441" alt="image" src="https://github.com/user-attachments/assets/7fc4f14d-cb16-4cea-94c9-699dbbaebbbb" />


#  How to disable archivelog?

## verify the db is it in archive mode or noarchive mode 
<pre>
SQL> archive log list
Database log mode              Archive Mode
Automatic archival             Enabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     9
Next log sequence to archive   11
Current log sequence           11
</pre>
<img width="544" height="113" alt="image" src="https://github.com/user-attachments/assets/496aa238-4ebb-4a67-8b9c-d27af403bb42" />

## Now we have to shut down the database and open it in mount mode 
<pre> 
SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1442836560 bytes
Fixed Size                  8896592 bytes
Variable Size             352321536 bytes
Database Buffers         1073741824 bytes
Redo Buffers                7876608 bytes
Database mounted.
SQL> alter database noarchivelog;

Database altered.

SQL> alter database open;

Database altered.

SQL> archive log list
Database log mode              No Archive Mode
Automatic archival             Disabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     9
Current log sequence           11
SQL>
</pre>
<img width="529" height="419" alt="image" src="https://github.com/user-attachments/assets/f00ee3fa-9efb-4951-888a-04223c695c1f" />

#  How to Check size of archive generation per day 

<pre>
SQL> select to_char(first_time, 'YYYY-MM-DD') as archive_date, round(sum(blocks * block_size)/1024/1024,2) as size_mb from v$archived_log
  2  where first_time >= SYSDATE - 7
  3  group by to_char(first_time, 'YYYY-MM-DD')
  4  order by archive_date;

ARCHIVE_DA    SIZE_MB
---------- ----------
2026-02-06     288.25
2026-02-07       65.5
2026-02-09      57.95

SQL>
</pre>
<img width="1105" height="181" alt="image" src="https://github.com/user-attachments/assets/ead17797-da05-4ea6-92b7-0ddb5e0467d1" />

#  How to check FRA Usage
<pre>
SQL> select name, space_limit/1024/1024 total_mb,
  2  space_used/1024/1024 used_mb,
  3  space_reclaimable/1024/1024 reclaimable_mb,
  4  (space_used - space_reclaimable)/1024/1024 actual_used_mb
  5  from v$recovery_file_dest;

NAME                   TOTAL_MB    USED_MB RECLAIMABLE_MB ACTUAL_USED_MB
-------------------- ---------- ---------- -------------- --------------
/u01/app/oracle/FRA        8900        414              0            414

SQL>
</pre>
<img width="717" height="142" alt="image" src="https://github.com/user-attachments/assets/b0c26ca3-3bbb-4d11-8bcf-f5f8a5ee9456" />














