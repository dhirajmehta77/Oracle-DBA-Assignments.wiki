# user

## 1. Create a user named as SHAUSR.

<pre>SQL> create user shausr identified by oracle;

User created.
SQL> col username for a20
SQL> /

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
SYS		     SYSTEM
SYSTEM		     SYSTEM
XS$NULL 	     SYSTEM
OJVMSYS 	     SYSTEM
LBACSYS 	     SYSTEM
OUTLN		     SYSTEM
SYS$UMF 	     SYSTEM
DBSNMP		     SYSAUX
APPQOSSYS	     SYSAUX
DBSFWUSER	     SYSAUX
GGSYS		     SYSAUX

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
ANONYMOUS	     SYSAUX
HR		     SYSAUX
CTXSYS		     SYSAUX
DVSYS		     SYSAUX
DVF		     SYSAUX
GSMADMIN_INTERNAL    SYSAUX
MDSYS		     SYSAUX
OLAPSYS 	     SYSAUX
XDB		     SYSAUX
WMSYS		     SYSAUX
GSMCATUSER	     USERS

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
MDDATA		     USERS
SYSBACKUP	     USERS
REMOTE_SCHEDULER_AGE USERS
NT

GSMUSER 	     USERS
SYSRAC		     USERS
GSMROOTUSER	     USERS
SI_INFORMTN_SCHEMA   USERS
AUDSYS		     USERS
SHAUSR		     USERS

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
DIP		     USERS
ORDPLUGINS	     USERS
DHIRAJ		     USERS
DTO_1		     USERS
DTO_2		     USERS
SYSKM		     USERS
ORDDATA 	     USERS
ORACLE_OCM	     USERS
SCOTT		     USERS
SYSDG		     USERS
ORDSYS		     USERS

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
MEHTA		     MOON

43	ows selected.</pre>

## 2. How to check number of users and their account status at DB level

<pre>SQL> select account_status,count(*) as user_count from dba_users group by account_status;

ACCOUNT_STATUS			 USER_COUNT
-------------------------------- ----------
EXPIRED & LOCKED			  3
OPEN					  9
LOCKED					 31</pre>


## 3. How to lock user account

<pre>SQL> alter user shausr account lock;

User altered.
SQL> select username,account_status from dba_users;

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
SYS		     OPEN
SYSTEM		     OPEN
XS$NULL 	     EXPIRED & LOCKED
OJVMSYS 	     LOCKED
LBACSYS 	     LOCKED
OUTLN		     LOCKED
SYS$UMF 	     LOCKED
DBSNMP		     LOCKED
APPQOSSYS	     LOCKED
DBSFWUSER	     LOCKED
GGSYS		     LOCKED

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
ANONYMOUS	     EXPIRED & LOCKED
HR		     OPEN
CTXSYS		     EXPIRED & LOCKED
DVSYS		     LOCKED
DVF		     LOCKED
GSMADMIN_INTERNAL    LOCKED
MDSYS		     LOCKED
OLAPSYS 	     LOCKED
XDB		     LOCKED
WMSYS		     LOCKED
GSMCATUSER	     LOCKED

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
MDDATA		     LOCKED
SYSBACKUP	     LOCKED
REMOTE_SCHEDULER_AGE LOCKED
NT

GSMUSER 	     LOCKED
SYSRAC		     LOCKED
GSMROOTUSER	     LOCKED
SI_INFORMTN_SCHEMA   LOCKED
AUDSYS		     LOCKED
SHAUSR		     LOCKED

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
DIP		     LOCKED
ORDPLUGINS	     LOCKED
DHIRAJ		     OPEN
DTO_1		     OPEN
DTO_2		     OPEN
SYSKM		     LOCKED
ORDDATA 	     LOCKED
ORACLE_OCM	     LOCKED
SCOTT		     OPEN
SYSDG		     LOCKED
ORDSYS		     LOCKED

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
MEHTA		     OPEN

43	ows selected.</pre>

## 4. How to unlock user account


<pre>SQL> alter user shausr account unlock;

User altered.

SQL> select username,account_status from dba_users;

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
SYS		     OPEN
SYSTEM		     OPEN
XS$NULL 	     EXPIRED & LOCKED
OJVMSYS 	     LOCKED
LBACSYS 	     LOCKED
OUTLN		     LOCKED
SYS$UMF 	     LOCKED
DBSNMP		     LOCKED
APPQOSSYS	     LOCKED
DBSFWUSER	     LOCKED
GGSYS		     LOCKED

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
ANONYMOUS	     EXPIRED & LOCKED
HR		     OPEN
CTXSYS		     EXPIRED & LOCKED
DVSYS		     LOCKED
DVF		     LOCKED
GSMADMIN_INTERNAL    LOCKED
MDSYS		     LOCKED
OLAPSYS 	     LOCKED
XDB		     LOCKED
WMSYS		     LOCKED
GSMCATUSER	     LOCKED

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
MDDATA		     LOCKED
SYSBACKUP	     LOCKED
REMOTE_SCHEDULER_AGE LOCKED
NT

GSMUSER 	     LOCKED
SYSRAC		     LOCKED
GSMROOTUSER	     LOCKED
SI_INFORMTN_SCHEMA   LOCKED
AUDSYS		     LOCKED
SHAUSR		     OPEN

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
DIP		     LOCKED
ORDPLUGINS	     LOCKED
DHIRAJ		     OPEN
DTO_1		     OPEN
DTO_2		     OPEN
SYSKM		     LOCKED
ORDDATA 	     LOCKED
ORACLE_OCM	     LOCKED
SCOTT		     OPEN
SYSDG		     LOCKED
ORDSYS		     LOCKED

USERNAME	     ACCOUNT_STATUS
-------------------- --------------------------------
MEHTA		     OPEN

43	ows selected.</pre>

## 5. How to identify the default tablespace allocated to particular user

<pre>SQL> select username,default_tablespace from dba_users where username='SHAUSR';

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
SHAUSR		     USERS,</pre>


## 6. How to drop a user normally and with cascade option

<pre>SQL> drop user dooom;

User dropped.

SQL> select username from dba_users where username='DOOOM';

no rows selected

SQL> drop user shausr cascade;

User dropped.

SQL> select username,default_tablespace from dba_users where username='SHAUSR';

no rows selected</pre>

## 7. How to check system privilege assigned to user

<pre>SQL> grant create session,create table to mehta;

Grant succeeded.
SQL> desc dba_sys_privs;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 GRANTEE					    VARCHAR2(128)
 PRIVILEGE					    VARCHAR2(40)
 ADMIN_OPTION					    VARCHAR2(3)
 COMMON 					    VARCHAR2(3)
 INHERITED					    VARCHAR2(3)
SQL> select grantee,privilege,admin_option from dba_sys_privs where grantee='MEHTA'
  2  ;

GRANT PRIVILEGE 			       ADM
----- ---------------------------------------- ---
MEHTA CREATE TABLE			       NO
MEHTA CREATE SESSION			       NO</pre>

## 8. How to check object privilege assigned to user

<pre>SQL> col grantee for a20
SQL> col owner for a20
SQL> col table-name for a20
SQL> col privilege for a20
SQL> select grantee,owner,table_name,privilege from dba_tab_privs where grantee='HR';

GRANTEE 	     OWNER		  TABLE_NAME													   PRIVILEGE
-------------------- -------------------- -------------------------------------------------------------------------------------------------------------------------------- --------------------
HR		     SYS		  DBMS_STATS								
					   EXECUTE</pre>

## 9. How to check what roles is assigned to a user 

<pre>SQL> grant select,update,insert on scott.emp to mehta;

Grant succeeded.

SQL> select grantee,owner,table_name,privilege from dba_tab_privs where grantee='MEHTA';

GRANTEE 	     OWNER		  TABLE_NAME													   PRIVILEGE
-------------------- -------------------- -------------------------------------------------------------------------------------------------------------------------------- --------------------
MEHTA		     SCOTT		  EMP														   INSERT
MEHTA		     SCOTT		  EMP														   SELECT
MEHTA		     SCOTT		  EMP</pre>													   UPDATE

## 10. Create a script to kill all sessions of a specific user.

NULL