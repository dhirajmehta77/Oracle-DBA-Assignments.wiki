# Users tablespace

## 1. Create a tablespace sha_tb01

<pre>SQL> create tablespace sha_tb01 datafile '/u01/app/oracle/oradata/MOON/sha_tb01.dbf' size 200m autoextend on;

Tablespace created.

SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/MOON/system01.dbf
/u01/app/oracle/oradata/MOON/sysaux01.dbf
/u01/app/oracle/oradata/MOON/undotbs01.dbf
/u01/app/oracle/oradata/MOON/sha_tb01.dbf
/u01/app/oracle/oradata/MOON/users01.dbf

SQL></pre>
<img width="997" height="281" alt="a1" src="https://github.com/user-attachments/assets/06f62694-b8cf-4e9c-bbb8-95e3a4a6cdd7" />

## 2. Create a datafile named as shadb01.dbf in ‘/opt/stage/shadb01.dbf’ with size 2GB 

* first of all log in with root user and create a directory 'stage' then give the ownership to this directory 
<pre>[oracle@localhost ~]$ cd /opt
[oracle@localhost opt]$ ll
total 4
drwxr-xr-x. 3 root root   22 Jul 17 20:39 ORCLfmap
drwxr-xr-x. 2 root root    6 Aug 25  2018 rh
drwxr-xr-x. 7 root root 4096 Aug 18 15:24 VBoxGuestAdditions-7.1.10
[oracle@localhost opt]$ su root
Password: 
[root@localhost opt]# mkdir stage
[root@localhost opt]# ll
total 4
drwxr-xr-x. 3 root root   22 Jul 17 20:39 ORCLfmap
drwxr-xr-x. 2 root root    6 Aug 25  2018 rh
drwxr-xr-x. 2 root root    6 Nov  9 12:56 stage
drwxr-xr-x. 7 root root 4096 Aug 18 15:24 VBoxGuestAdditions-7.1.10
[root@localhost opt]# chown oracle:oinstall /opt/stage
[root@localhost opt]# ll
total 4
drwxr-xr-x. 3 root   root       22 Jul 17 20:39 ORCLfmap
drwxr-xr-x. 2 root   root        6 Aug 25  2018 rh
drwxr-xr-x. 2 oracle oinstall    6 Nov  9 12:56 stage
drwxr-xr-x. 7 root   root     4096 Aug 18 15:24 VBoxGuestAdditions-7.1.10
[root@localhost opt]#</pre>

<img width="672" height="424" alt="a2" src="https://github.com/user-attachments/assets/f784de70-4295-4ed7-b83e-e8c4cadc4c7a" />

* now create the datafile 
<pre>SQL> create tablespace shadb01 datafile '/opt/stage/shadb01.dbf' size 2g autoextend on;

Tablespace created.

SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/MOON/system01.dbf
/opt/stage/shadb01.dbf
/u01/app/oracle/oradata/MOON/sysaux01.dbf
/u01/app/oracle/oradata/MOON/undotbs01.dbf
/u01/app/oracle/oradata/MOON/sha_tb01.dbf
/u01/app/oracle/oradata/MOON/users01.dbf

6 rows selected.

SQL></pre>

<img width="793" height="333" alt="a3" src="https://github.com/user-attachments/assets/88ca3428-0299-4e0c-940f-ab577e5aa4c1" />


## 3. How to resize datafile shadb01 to 4G

<pre>SQL> alter database datafile '/opt/stage/shadb01.dbf' resize 4g;

Database altered.

SQL> select file_name, bytes/1024/1024 as size_mb from dba_data_files where tablespace_name='SHADB01';

FILE_NAME
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
   SIZE_MB
----------
/opt/stage/shadb01.dbf
      409</pre>
<img width="593" height="63" alt="a4" src="https://github.com/user-attachments/assets/098c8290-71c0-4641-bc27-cab2b6cd2c2f" />
<img width="921" height="168" alt="a5" src="https://github.com/user-attachments/assets/0a0130cb-cc80-4dfd-b561-d272caab3b64" />

## 4. How to check list of datafiles and tablespaces in database

<pre>SQL> select file_id, file_name, tablespace_name, status from dba_data_files;

   FILE_ID FILE_NAME		TABLESPACE_NAME      STATUS
---------- -------------------- -------------------- ---------
	 1 /u01/app/oracle/orad SYSTEM		     AVAILABLE
	   ata/MOON/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX		     AVAILABLE
	   ata/MOON/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1	     AVAILABLE
	   ata/MOON/undotbs01.d
	   bf
	 7 /u01/app/oracle/orad USERS		     AVAILABLE
	   ata/MOON/users01.dbf

	 5 /u01/app/oracle/orad SHA_TB01	     AVAILABLE
	   ata/MOON/sha_tb01.db
	   f

	 2 /opt/stage/shadb01.d SHADB01 	     AVAILABLE
	   bf


6 rows selected.</pre>
<img width="694" height="517" alt="a6" src="https://github.com/user-attachments/assets/ed9710db-1455-4cf7-9603-b1b6391f1f7a" />


## 5. Command to check tablespace utilization (%free, %used)

<pre>SQL> select tablespace_name, used_percent, 
  2  (100 - used_percent) AS free_percent
  3  from dba_tablespace_usage_metrics
  4  order by used_percent desc;

TABLESPACE_NAME      USED_PERCENT FREE_PERCENT
-------------------- ------------ ------------
SYSTEM		       78.6248274   21.3751726
SYSAUX		       48.2480426   51.7519574
USERS		       .234002462   99.7659975
SHA_TB01	       .087070684   99.9129293
SHADB01 	       .024414063   99.9755859
TEMP				0	   100

6 rows selected.

SQL></pre>

<img width="429" height="286" alt="a7" src="https://github.com/user-attachments/assets/8186fb86-cf07-4582-85b2-2e534deeaf20" />


## 6. How will you check the number of datafile and its size which belongs to specific tablespace

<pre>SQL> select file_id, file_name, tablespace_name, bytes/1024/1024 from dba_data_files;

   FILE_ID FILE_NAME									    TABLESPACE_NAME	 BYTES/1024/1024
---------- -------------------------------------------------------------------------------- -------------------- ---------------
	 1 /u01/app/oracle/oradata/MOON/system01.dbf					    SYSTEM			     910
	 3 /u01/app/oracle/oradata/MOON/sysaux01.dbf					    SYSAUX			     590
	 4 /u01/app/oracle/oradata/MOON/undotbs01.dbf					    UNDOTBS1			     340
	 7 /u01/app/oracle/oradata/MOON/users01.dbf					    USERS			       5
	 5 /u01/app/oracle/oradata/MOON/sha_tb01.dbf					    SHA_TB01			     200
	 2 /opt/stage/shadb01.dbf							    SHADB01			    4096

6 rows selected.

SQL></pre>
<img width="1181" height="230" alt="a8" src="https://github.com/user-attachments/assets/ced2df75-4060-4a1a-81bf-104cb5ca2e1d" />

## 7. How to Drop non default datafile

* if the tablespace is empty
<pre>SQL> drop tablespace sha_tb01;

Tablespace dropped.

SQL></pre>
<img width="294" height="68" alt="a9" src="https://github.com/user-attachments/assets/32a64f9d-d33b-42e4-a083-be4164be1030" />

* if there any objects available under the tablespace 
<pre>SQL> drop tablespace shadb01 including contents and datafiles;

Tablespace dropped.

SQL></pre> 
<img width="568" height="64" alt="a10" src="https://github.com/user-attachments/assets/d3359ab4-5fdd-4349-a9b5-a7550bb24e14" />


# Temp tablespace 

## 1. Create temp datafile sha_tmp with 200M size

<pre>SQL> create temporary tablespace sha_temp tempfile'/u01/app/oracle/oradata/sha_temp101.dbf' size 30M;

Tablespace created.

SQL> select file_name,tablespace_name, bytes/1024/1024 "Size in MB" from dba_temp_files;

FILE_NAME
--------------------------------------------------------------------------------
TABLESPACE_NAME 	       Size in MB
------------------------------ ----------
/u01/app/oracle/oradata/PROD/temp01.dbf
TEMP				       32

/u01/app/oracle/oradata/sha_temp101.dbf
SHA_TEMP			       30</pre>
<img width="1114" height="190" alt="a11" src="https://github.com/user-attachments/assets/44da32b6-f322-420a-ab12-d3127bc06899" />


## 2. Check number of temp data files with size

<pre>SQL> select file_name,tablespace_name, bytes/1024/1024 "Size in MB" from dba_temp_files;

FILE_NAME
--------------------------------------------------------------------------------
TABLESPACE_NAME 	       Size in MB
------------------------------ ----------
/u01/app/oracle/oradata/PROD/temp01.dbf
TEMP				       32

/u01/app/oracle/oradata/sha_temp101.dbf
SHA_TEMP			       30</pre>
<img width="1107" height="138" alt="a12" src="https://github.com/user-attachments/assets/a7c4993a-a64b-4f00-901a-7dc0c5e993ab" />

## 3. Command to check temp tablespace utilization (% free, %used).

<pre>SQL> select tablespace_name,
  2  round((free_space/tablespace_size)*100,2) "%FREE",
  3  round(((tablespace_size-free_space)/tablespace_size)*100,2) "%USED"
  4  from dba_temp_free_space;

TABLESPACE_NAME 	  %FREE      %USED
-------------------- ---------- ----------
SHA_TEMP		  96.67       3.33
TEMP			  96.88       3.13

SQL></pre> 
<img width="652" height="166" alt="a13" src="https://github.com/user-attachments/assets/4a850895-b355-4396-be7e-fd86d3e5e557" />


## 4. How to drop temp datafile?

<pre>SQL> drop tablespace sha_temp including contents and datafiles;

Tablespace dropped.</pre>

<img width="600" height="71" alt="a14" src="https://github.com/user-attachments/assets/541e3a7d-901b-4887-a466-39686c291196" />

# Undo Tablespace

## 1.	How to add undo data file with size 1 GB?

<pre>SQL> show parameter undo_tablespac;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
undo_tablespace 		     string	 UNDOTBS1
SQL> alter tablespace UNDOTBS1 add datafile '/u01/app/oracle/oradata/MOON/undotbs001.df' size 1G;

Tablespace altered.

SQL> select file_name,tablespace_name from dba_data_files where tablespace_name like'UNDO%';

FILE_NAME									 TABLESPACE_NAME
-------------------------------------------------------------------------------- --------------------
/u01/app/oracle/oradata/MOON/undotbs001.df					 UNDOTBS1
/u01/app/oracle/oradata/MOON/undotbs01.dbf					 UNDOTBS1

SQL></pre> 

<img width="923" height="283" alt="a15" src="https://github.com/user-attachments/assets/d5c0fe53-764c-41d9-9bc8-a99e39af7704" />


## 2.How to check undo retention parameter at database level?


<pre>SQL> show parameter undo_retention;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
undo_retention			     integer	 900</pre>

<img width="720" height="118" alt="a16" src="https://github.com/user-attachments/assets/a9790aea-2625-4f9a-b335-e1145a807e2a" />



## 3.How to increase undo retention policy for 1-Day?


<pre>SQL> alter system set undo_retention=86400;

System altered.

SQL> show parameter undo_retention;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
undo_retention			     integer	 86400</pre>
<img width="724" height="168" alt="a17" src="https://github.com/user-attachments/assets/94e0111d-ef72-4fbc-89b2-8394fe9b458f" />


## 4.Commands to check undo tablespace utilization?

<pre>SQL>  SELECT 
    a.tablespace_name,
    ROUND(a.bytes/1024/1024,2) total_size_mb,
    ROUND((a.bytes - NVL(b.free_bytes,0))/1024/1024,2) used_mb,
    ROUND(NVL(b.free_bytes,0)/1024/1024,2) free_mb,
    ROUND(((a.bytes - NVL(b.free_bytes,0)) / a.bytes) * 100,2) used_percent,
    ROUND((NVL(b.free_bytes,0) / a.bytes) * 100,2) free_percent
FROM 
    (SELECT tablespace_name, SUM(bytes) bytes
     FROM dba_data_files
     WHERE tablespace_name LIKE 'UNDO%'
     GROUP BY tablespace_name) a,
    (SELECT tablespace_name, SUM(bytes) free_bytes
     FROM dba_free_space
     WHERE tablespace_name LIKE 'UNDO%'
     GROUP BY tablespace_name) b
WHERE a.tablespace_name = b.tablespace_name(+);  2    3    4    5    6    7    8    9   10   11   12   13   14   15   16   17  

TABLESPACE_NAME      TOTAL_SIZE_MB    USED_MB	 FREE_MB USED_PERCENT FREE_PERCENT
-------------------- ------------- ---------- ---------- ------------ ------------
UNDOTBS1		      1364     139.75	 1224.25	10.25	     89.75</pre>

<img width="1145" height="394" alt="a18" src="https://github.com/user-attachments/assets/1e3c17d2-3196-4598-8578-a56f3e79cec9" />


## 5. How to drop undo datafile

<pre>SQL> select file_name,tablespace_name from dba_data_files where tablespace_name like'UNDO%';

FILE_NAME									 TABLESPACE_NAME
-------------------------------------------------------------------------------- --------------------
/u01/app/oracle/oradata/MOON/undotbs001.df					 UNDOTBS1
/u01/app/oracle/oradata/MOON/undotbs2.dbf					 UNDOTBS1
/u01/app/oracle/oradata/MOON/undotbs01.dbf					 UNDOTBS1
/u01/app/oracle/oradata/MOON/undotbs02.dbf					 UNDOTBS2

SQL> drop tablespace undotbs2 including contents and datafiles;

Tablespace dropped.

SQL> select file_name,tablespace_name from dba_data_files where tablespace_name like'UNDO%';

FILE_NAME									 TABLESPACE_NAME
-------------------------------------------------------------------------------- --------------------
/u01/app/oracle/oradata/MOON/undotbs001.df					 UNDOTBS1
/u01/app/oracle/oradata/MOON/undotbs2.dbf					 UNDOTBS1
/u01/app/oracle/oradata/MOON/undotbs01.dbf					 UNDOTBS1</pre>

<img width="920" height="375" alt="a19" src="https://github.com/user-attachments/assets/d91a008b-06ac-45eb-a9ee-5bc06d98c6c2" />













