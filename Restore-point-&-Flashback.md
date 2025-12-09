# Restore point

## 1. How to create guranteed restore point 

<pre>SQL> create restore point data_grp guarantee flashback database;

Restore point created.

SQL></Pre>
<img width="585" height="96" alt="image" src="https://github.com/user-attachments/assets/6db1b9a7-7eb9-47b0-b7cd-7623f4deeb1e" />

## 2. How to check if guranteed restore point is created or not

<pre>SQL> select name, guarantee_flashback_database from v$restore_point;

NAME																 GUA
-------------------------------------------------------------------------------------------------------------------------------- ---
DATA_GRP															 YES

SQL></pre>

<img width="1192" height="131" alt="image" src="https://github.com/user-attachments/assets/5081c7bd-fa9c-4d6b-98e5-4d8ccb4abfbe" />


## 3. How to drop guranteed restore point 

<pre>SQL> drop restore point data_grp;

Restore point dropped.

SQL></pre>
<img width="337" height="105" alt="image" src="https://github.com/user-attachments/assets/51c1f9b7-3629-4cf7-8812-cab845b52d1c" />

# Flashback

## 1. How to enable flashback 
* shut down the database 
* startup in mount stage 
* turn the flashback on 
* open the database 
<pre>SQL> shut immediate 
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  922746880 bytes
Database Buffers	  603979776 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> alter database flashback on; 

Database altered.

SQL> alter database open;

Database altered.

SQL></pre>
<img width="429" height="403" alt="image" src="https://github.com/user-attachments/assets/a4570025-b025-4ad8-b9d8-8f17c66baf37" />

## 2. How to check flashback is enabled or disabled 
<pre>SQL> select flashback_on from v$database;

FLASHBACK_ON
------------------
YES

SQL></pre>

<img width="381" height="138" alt="image" src="https://github.com/user-attachments/assets/726fe9db-e0e9-4575-9087-f61131e4e3bc" />

## 3. How to flashback a dropped table from recyclebin 

## 4. How to purge recyclebin 

<pre>SQL> PURGE RECYCLEBIN;

Recyclebin purged.

SQL></pre>

<img width="241" height="101" alt="image" src="https://github.com/user-attachments/assets/6f7b37e9-fedc-4b0c-b730-8edbea25086d" />

## 5. How to flashback database to SCN & timestamp 









