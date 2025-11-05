# Parameter & Passwordfile

1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'

<pre>SQL> create pfile='/home/oracle/initmoon.ora' from spfile;

File created.

SQL></pre>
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

2. Create password file with sys password as oracle1 

3. Create parameterfile in different location /u01 and start the DB to up and running condition


<pre>SQL> create pfile='/u01/initmoon.ora' from spfile;

File created.

SQL> shutdown immediate</pre>
> check physically
,pre>[oracle@localhost ~]$ cd /u01
[oracle@localhost u01]$ ll
total 4
drwxr-xr-x. 4 oracle oinstall   40 Jul 17 20:31 app
-rw-rw-r--. 1 oracle oracle   1094 Nov  5 14:30 initmoon.ora
[oracle@localhost u01]$</pre>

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

4. How to check all parameters associated with database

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

> 2nd way 
<pre>SQL> select num, name, type, value from v$parameter</pre>


5. How to change specific parameters with Scope=both/spfile/memory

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



6. How to check which parameter files required DB bounce for the changes to get reflected







