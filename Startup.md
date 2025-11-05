# Parameter & Passwordfile

## 1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'

<pre>SQL> create pfile='/home/oracle/initmoon.ora' from spfile;

File created.

SQL></pre>
<img width="533" height="64" alt="a1" src="https://github.com/user-attachments/assets/dc249b4b-4f00-4ca5-8528-faac4c168015" />

> check physically
<pre>[oracle@localhost ~]$ cd /home/oracle
[oracle@localhost ~]$ ll
total 4
drwxr-xr-x. 3 oracle oracle   26 Sep 19 16:08 Desktop
drwxr-xr-x. 2 oracle oracle    6 Jul 16 15:23 Documents
drwxr-xr-x. 2 oracle oracle    6 Jul 16 15:23 Downloads
-rw-rw-r--. 1 oracle oracle 1094 Nov  5 13:50 initmoon.ora
drwxr-xr-x. 2 oracle oracle    6 Jul 16 15:23 Music
drwxr-xr-x. 2 oracle oracle    6 Jul 16 15:23 Pictures
drwxr-xr-x. 2 oracle oracle    6 Jul 16 15:23 Public
drwxr-xr-x. 2 oracle oracle    6 Jul 16 15:23 Templates
drwxr-xr-x. 2 oracle oracle    6 Jul 16 15:23 Videos
[oracle@localhost ~]$</pre>
<img width="546" height="239" alt="a2" src="https://github.com/user-attachments/assets/bcbb4d59-7a67-4622-9ad0-70ffa340fade" />

## 2. Create password file with sys password as oracle1 

null


## 3. Create parameterfile in different location /u01 and start the DB to up and running condition


<pre>SQL> create pfile='/u01/initmoon.ora' from spfile;

File created.

SQL> shutdown immediate</pre>
<img width="455" height="63" alt="a3" src="https://github.com/user-attachments/assets/36af80b5-7d4e-4828-af4a-7ca8dda17af7" />

> check physically
<pre>[oracle@localhost ~]$ cd /u01
[oracle@localhost u01]$ ll
total 4
drwxr-xr-x. 4 oracle oinstall   40 Jul 17 20:31 app
-rw-rw-r--. 1 oracle oracle   1094 Nov  5 14:30 initmoon.ora
[oracle@localhost u01]$</pre>
<img width="561" height="118" alt="a4" src="https://github.com/user-attachments/assets/e2238bbb-e057-4e4a-9809-9ee32bf07288" />

> now start the databse with pfile

<pre>SQL> startup pfile='/u01/initmoon.ora';
ORACLE instance started.

Total System Global Area 1509945616 bytes
Fixed Size		    8896784 bytes
Variable Size		  905969664 bytes
Database Buffers	  587202560 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL></pre>

## 4. How to check all parameters associated with database

* there are two ways to check 
<pre>SQL> show parameter;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
DBFIPS_140			     boolean	 FALSE
active_instance_count		     integer
adg_account_info_tracking	     string	 LOCAL
adg_redirect_dml		     boolean	 FALSE
allow_global_dblinks		     boolean	 FALSE
allow_group_access_to_sga	     boolean	 FALSE
allow_rowid_column_type 	     boolean	 FALSE
approx_for_aggregation		     boolean	 FALSE
approx_for_count_distinct	     boolean	 FALSE
approx_for_percentile		     string	 none
aq_tm_processes 		     integer	 1

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
archive_lag_target		     integer	 0
asm_diskstring			     string
asm_preferred_read_failure_groups    string
audit_file_dest 		     string	 /u01/app/oracle/admin/moon/adu
						 mp
audit_sys_operations		     boolean	 TRUE
audit_syslog_level		     string
audit_trail			     string	 DB
autotask_max_active_pdbs	     integer	 2
awr_pdb_autoflush_enabled	     boolean	 FALSE
awr_pdb_max_parallel_slaves	     integer	 10</pre>
<img width="741" height="532" alt="a5" src="https://github.com/user-attachments/assets/4289dbff-22d0-4d42-90d3-a9e3cc6dfbd7" />

> 2nd way 
<pre>SQL> select num, name, type, value from v$parameter</pre>


## 5. How to change specific parameters with Scope=both/spfile/memory

* Scope = MEMORY

* The parameter changes only in RAM
* After database restart, the value will revert back
* Used for temporary change

<pre>SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 300
SQL> alter system set open_cursors=500 scope=memory;

System altered.

SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 500
SQL> shut immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1509945616 bytes
Fixed Size		    8896784 bytes
Variable Size		  905969664 bytes
Database Buffers	  587202560 bytes
Redo Buffers		    7876608 bytes
Database opened.
SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 300</pre>
<img width="732" height="257" alt="a6" src="https://github.com/user-attachments/assets/a6b93e7d-932b-476c-b8aa-99acae64715c" />
<img width="722" height="362" alt="a7" src="https://github.com/user-attachments/assets/581f32e8-ba7f-4f90-adb8-e4f9827b7ee2" />


> SCOPE = SPFILE

* Change is stored only in SPFILE
* Restart is required
* Used for permanent change (but applies after restart)

<pre>SQL> show parameter processes;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
aq_tm_processes 		     integer	 1
db_writer_processes		     integer	 1
gcs_server_processes		     integer	 0
global_txn_processes		     integer	 1
job_queue_processes		     integer	 20
log_archive_max_processes	     integer	 4
processes			     integer	 300
SQL> alter system set processes=400 scope=spfile;

System altered.

SQL> shu immediate;
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1509945616 bytes
Fixed Size		    8896784 bytes
Variable Size		  905969664 bytes
Database Buffers	  587202560 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter processes;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
aq_tm_processes 		     integer	 1
db_writer_processes		     integer	 1
gcs_server_processes		     integer	 0
global_txn_processes		     integer	 1
job_queue_processes		     integer	 20
log_archive_max_processes	     integer	 4
processes			     integer	 400
SQL></pre>
<img width="718" height="299" alt="a8" src="https://github.com/user-attachments/assets/21a7ac0b-ba2e-4072-9d5a-e05837822e18" />
<img width="718" height="344" alt="a9" src="https://github.com/user-attachments/assets/c5685743-0e2c-4bac-a520-5e283fef56ad" />
<img width="719" height="406" alt="a10" src="https://github.com/user-attachments/assets/af5ff6e2-11ca-40ad-baf0-be39bd73165e" />

> SCOPE = BOTH

* Works only for dynamic parameters
* Change happens immediately in memory and also saved in spfile
* No restart needed

<pre>SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 300

SQL> alter system set open_cursors=500 scope=both;

System altered.

SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 500
SQL> shut immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1509945616 bytes
Fixed Size		    8896784 bytes
Variable Size		  905969664 bytes
Database Buffers	  587202560 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 500
SQL></pre> 
<img width="719" height="92" alt="a11" src="https://github.com/user-attachments/assets/24e0e4f0-2a93-4810-98dc-9df8a5209d5a" />
<img width="476" height="65" alt="a12" src="https://github.com/user-attachments/assets/77daaae9-75f5-4fc1-a661-1e1df078012e" />
<img width="716" height="461" alt="a13" src="https://github.com/user-attachments/assets/65625531-898d-48c9-aa7c-23fac8bfb3f2" />



## 6. How to check which parameter files required DB bounce for the changes to get reflected

> view to check paramaters 
* in this view we need to look at the ISSYS_MODIFIABLE column in V$PARAMETER.

<pre>SQL> desc v$parameter;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 NUM						    NUMBER
 NAME						    VARCHAR2(80)
 TYPE						    NUMBER
 VALUE						    VARCHAR2(4000)
 DISPLAY_VALUE					    VARCHAR2(4000)
 DEFAULT_VALUE					    VARCHAR2(255)
 ISDEFAULT					    VARCHAR2(9)
 ISSES_MODIFIABLE				    VARCHAR2(5)
 ISSYS_MODIFIABLE				    VARCHAR2(9)
 ISPDB_MODIFIABLE				    VARCHAR2(5)
 ISINSTANCE_MODIFIABLE				    VARCHAR2(5)
 ISMODIFIED					    VARCHAR2(10)
 ISADJUSTED					    VARCHAR2(5)
 ISDEPRECATED					    VARCHAR2(5)
 ISBASIC					    VARCHAR2(5)
 DESCRIPTION					    VARCHAR2(255)
 UPDATE_COMMENT 				    VARCHAR2(255)
 HASH						    NUMBER
 CON_ID 					    NUMBER</pre>
<img width="735" height="422" alt="a14" src="https://github.com/user-attachments/assets/30902355-0e54-4cb7-8d8e-17fb8dced08c" />

> in this view we check ISSES_MODIFIABLE column if it is showing FALSE=RESTART REQUIRED


<pre>SQL> select name, ISSES_MODIFIABLE from v$parameter;

NAME		     ISSES_MODIFIABLE
-------------------- --------------------
lock_name_space      FALSE
processes	     FALSE
sessions	     FALSE
timed_statistics     TRUE
timed_os_statistics  TRUE
resource_limit	     FALSE
license_max_sessions FALSE
license_sessions_war FALSE
ning
long_module_action   FALSE</pre>
<img width="485" height="292" alt="a15" src="https://github.com/user-attachments/assets/fa82dbee-e832-4d98-8093-9443d9627d97" />



## 7.  How to check which parameter files can be changed dynamically?

we need to look at the ISSYS_MODIFIABLE column in V$PARAMETER. if it is IMMEDIATE then change dynamically



<pre>SQL> select name,ISSYS_MODIFIABLE from v$parameter WHERE issys_modifiable='IMMEDIATE';
NAME		     ISSYS_MODIFIABLE
-------------------- --------------------
sessions	     IMMEDIATE
timed_statistics     IMMEDIATE
timed_os_statistics  IMMEDIATE
resource_limit	     IMMEDIATE
license_max_sessions IMMEDIATE
license_sessions_war IMMEDIATE
ning

long_module_action   IMMEDIATE
instance_abort_delay IMMEDIATE
_time</pre>
<img width="805" height="281" alt="a16" src="https://github.com/user-attachments/assets/7e2c1919-4cb2-44c6-b719-39797d65b8d0" />


## 8. How to check which parameter files cannot be changed?


* we need to look at the ISSYS_MODIFIABLE column in V$PARAMETER. if it is DEFERRED then can not be changed 

<pre>SQL> select name,ISSYS_MODIFIABLE from v$parameter WHERE issys_modifiable='DEFERRED'; 

NAME		     ISSYS_MODIFIABLE
-------------------- --------------------
backup_tape_io_slave DEFERRED
s

recyclebin	     DEFERRED
session_cached_curso DEFERRED
rs

private_temp_table_p DEFERRED
refix

audit_file_dest      DEFERRED

NAME		     ISSYS_MODIFIABLE
-------------------- --------------------
object_cache_optimal DEFERRED
_size

object_cache_max_siz DEFERRED
e_percent

sort_area_size	     DEFERRED
sort_area_retained_s DEFERRED
ize

client_statistics_le DEFERRED

NAME		     ISSYS_MODIFIABLE
-------------------- --------------------
vel

olap_page_pool_size  DEFERRED

11 rows selected.

SQL></pre>
<img width="785" height="537" alt="a17" src="https://github.com/user-attachments/assets/743b25c1-99a1-4f98-8fa7-28edec159c66" />









