# COMMON USER

**A common user is a Database user, which perform an activity in all the containers including root container of the CDB.**
 
* A common user can only be created in root container (CDB$ROOT)
* Common username must start with C## prefix.
* While creating a common user, we can’t mention container=CURRENT. Either mention container=ALL.
* It is not recommended to create objects under common user.
* Once we create an common user it will automatically get replicated to the all pdb's.
* Privileges for the common user will vary from the CDB & PDB.


## How to to Create Common User

`CREATE USER C##ADMIN IDENTIFIED BY password;`

<img width="760" height="107" alt="image" src="https://github.com/user-attachments/assets/2d7a5597-5ff3-4f29-858d-30e6b8b1b84f" />


## Grant privileges:

`GRANT CREATE SESSION TO C##ADMIN CONTAINER=ALL;`

<img width="632" height="109" alt="image" src="https://github.com/user-attachments/assets/03e25f47-60ea-4f02-878f-9256a51d3d66" />


## Account status check:

`col username for a20`

`col common for a20`

`SELECT username, common FROM dba_users;`

<img width="476" height="284" alt="image" src="https://github.com/user-attachments/assets/1a2dc3f8-5afa-49c4-80ec-b2074a02c3be" />

* If `COMMON = YES` → It is a common user
* If `COMMON = NO` → It is a local user


# LOCAL USER

* Local users are the normal database user, which can be created only in PDBs.
* With the appropriate privileges, a local user can access object in a common user’s schema
* Is not visible in other PDBs
* Does NOT require C## prefix

## How to create local user in PDB:

### You must switch to the PDB first:

`ALTER SESSION SET CONTAINER = pdb1;`

<img width="645" height="104" alt="image" src="https://github.com/user-attachments/assets/d13a4116-2abf-4ab0-98e2-b4f4d2694e18" />

### Then open the pdb:

`alter pluggable database ORCL_PDB open;`

<img width="800" height="230" alt="image" src="https://github.com/user-attachments/assets/da576cc0-f8cd-4ec7-b053-c41d311caddb" />

### Then create user:

`CREATE USER USERNAME IDENTIFIED BY PASSWORD;`

`GRANT CREATE SESSION TO USERNAME;`

<img width="636" height="100" alt="image" src="https://github.com/user-attachments/assets/1e3e132f-70eb-4f8d-8c0b-c032db06aaaa" />

<img width="671" height="107" alt="image" src="https://github.com/user-attachments/assets/5fd20f0e-9e52-43ef-ac86-98e6e31d0e6c" />


## Account status check:

`col username for a20`

`col common for a20`

`SELECT username, common FROM dba_users;`


<img width="661" height="282" alt="image" src="https://github.com/user-attachments/assets/2a7a03ad-0fb5-4c2a-bd1f-e3272251e51d" />

* If `COMMON = YES` → It is a common user
* If `COMMON = NO` → It is a local user


Suppose you have:
* CDB
  * PDB1
  * PDB2

If you create user appuser inside PDB1:
* Accessible in PDB1
* Not accessible in PDB2
* Not accessible in CDB$ROOT


# CDB TABLESPACE INFO:
<pre>
SET LINES 132 PAGES 100
COL con_name FORM A15 HEAD "Container|Name"
COL tablespace_name FORM A15
COL fsm FORM 999,999,999,999 HEAD "Free|Space Meg."
COL apm FORM 999,999,999,999 HEAD "Alloc|Space Meg."
--
COMPUTE SUM OF fsm apm ON REPORT
BREAK ON REPORT ON con_id ON con_name ON tablespace_name
--
WITH x AS (SELECT c1.con_id, cf1.tablespace_name, SUM(cf1.bytes)/1024/1024 fsm
FROM cdb_free_space cf1
,v$containers c1
WHERE cf1.con_id = c1.con_id
GROUP BY c1.con_id, cf1.tablespace_name),
y AS (SELECT c2.con_id, cd.tablespace_name, SUM(cd.bytes)/1024/1024 apm
FROM cdb_data_files cd
,v$containers c2
WHERE cd.con_id = c2.con_id
GROUP BY c2.con_id
,cd.tablespace_name)
SELECT x.con_id, v.name con_name, x.tablespace_name, x.fsm, y.apm
FROM x, y, v$containers v
WHERE x.con_id = y.con_id
AND x.tablespace_name = y.tablespace_name
AND v.con_id = y.con_id
UNION
SELECT vc2.con_id, vc2.name, tf.tablespace_name, null, SUM(tf.bytes)/1024/1024
FROM v$containers vc2, cdb_temp_files tf
WHERE vc2.con_id = tf.con_id
GROUP BY vc2.con_id, vc2.name, tf.tablespace_name
ORDER BY 1, 2; 
</pre>

<img width="683" height="625" alt="image" src="https://github.com/user-attachments/assets/aa943f2c-cd70-4974-90f6-0f66653932c6" />






















