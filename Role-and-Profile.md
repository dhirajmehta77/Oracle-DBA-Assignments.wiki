# Role 

## 1. Create a role names as SHAR1

<pre>SQL> create role SHAR1;

Role created.

SQL></pre>
<img width="286" height="89" alt="r12" src="https://github.com/user-attachments/assets/1edf6b43-6513-47b5-9ad5-793b51f37f70" />

## 2. Grant Create session, create tablespace privs to role SHAR1

<pre>SQL> Grant Create session, create tablespace to SHAR1;

Grant succeeded.

SQL></pre>
<img width="504" height="104" alt="r2" src="https://github.com/user-attachments/assets/8163d5e2-f7ef-4d05-ba0b-c01abf9f3a9e" />

## 3. Grant role SHAR1 to user SHAUSR 

<pre>SQL> create user SHAUSR identified by oracle;

User created.

SQL> grant SHAR1 to SHAUSR;

Grant succeeded.

SQL></pre>
<img width="432" height="172" alt="r3" src="https://github.com/user-attachments/assets/624acd92-568f-4021-9f9e-cb4b8e2f4c3a" />

## 4. Revoke role SHAR1 to user SHAUSR

<pre>SQL> revoke SHAR1 from SHAUSR;

Revoke succeeded.

SQL></pre>

<img width="299" height="108" alt="r4" src="https://github.com/user-attachments/assets/00ece9c9-4b91-4ff0-b01d-ba8c42a007f3" />

## 5. How to check what privs is present in specific roles

<pre>SQL> select * from dba_sys_privs where grantee='SHAR1';

GRANT PRIVILEGE 			       ADM COM INH
----- ---------------------------------------- --- --- ---
SHAR1 CREATE TABLESPACE 		       NO  NO  NO
SHAR1 CREATE SESSION			       NO  NO  NO

SQL></pre>
<img width="571" height="133" alt="r5" src="https://github.com/user-attachments/assets/97fc6759-0275-4b76-b730-0e25e784bca5" />

## 6.  How to how many roles are created at DB level 

<pre>
SQL> select count (*) from dba_roles;

  COUNT(*)
----------
	91

SQL></pre>
<img width="358" height="136" alt="r6" src="https://github.com/user-attachments/assets/5bfcaf5c-5ab8-4d76-974c-792c6a74d06d" />

#  Profile

## 1. How to check what is the default profile associated with Database

<pre>SQL> select PROFILE,RESOURCE_NAME,RESOURCE_TYPE from dba_profiles where profile='DEFAULT';

PROFILE 	     RESOURCE_NAME	  RESOURCE_TYPE
-------------------- -------------------- --------------------
DEFAULT 	     COMPOSITE_LIMIT	  KERNEL
DEFAULT 	     SESSIONS_PER_USER	  KERNEL
DEFAULT 	     CPU_PER_SESSION	  KERNEL
DEFAULT 	     CPU_PER_CALL	  KERNEL
DEFAULT 	     LOGICAL_READS_PER_SE KERNEL
		     SSION

DEFAULT 	     LOGICAL_READS_PER_CA KERNEL
		     LL

DEFAULT 	     IDLE_TIME		  KERNEL
DEFAULT 	     CONNECT_TIME	  KERNEL
DEFAULT 	     PRIVATE_SGA	  KERNEL
DEFAULT 	     FAILED_LOGIN_ATTEMPT PASSWORD
		     S

DEFAULT 	     PASSWORD_LIFE_TIME   PASSWORD
DEFAULT 	     PASSWORD_REUSE_TIME  PASSWORD
DEFAULT 	     PASSWORD_REUSE_MAX   PASSWORD
DEFAULT 	     PASSWORD_VERIFY_FUNC PASSWORD
		     TION

DEFAULT 	     PASSWORD_LOCK_TIME   PASSWORD
DEFAULT 	     PASSWORD_GRACE_TIME  PASSWORD
DEFAULT 	     INACTIVE_ACCOUNT_TIM PASSWORD
		     E


17 rows selected.

SQL></pre>

<img width="997" height="562" alt="r7" src="https://github.com/user-attachments/assets/f950f88d-1ad2-4b3c-a651-a7a465018139" />

## 2. How to create profile SHA_PR

<pre>SQL> create profile SHA_PR limit sessions_per_user unlimited failed_login_attempts 3;

Profile created.

SQL></pre>
<img width="935" height="132" alt="r8" src="https://github.com/user-attachments/assets/54e58523-c076-46f8-a3a9-cf431f89c12b" />

## 3. Create a profile with password limits: PASSWORD GRACE TIME 10

<pre>SQL> create profile SHA_100 limit PASSWORD_GRACE_TIME 10;

Profile created.

SQL></pre>
<img width="649" height="93" alt="r9" src="https://github.com/user-attachments/assets/e77d34fc-0474-4aca-ba60-00b4d4653f14" />


## 4. Create a profile with resource limits: SESSIONS PER USER UNLIMITED

<pre>SQL> create profile SHA_101 limit sessions_per_user unlimited;

Profile created.

SQL></pre>
<img width="711" height="132" alt="r10" src="https://github.com/user-attachments/assets/616a1b50-5748-43e3-b773-631a713449de" />

## 5. How to assigned profile SHA_PR to user SHAUSR


<pre>SQL> alter user SHAUSR profile SHA_PR;

User altered.

SQL></pre>

<img width="433" height="117" alt="r11" src="https://github.com/user-attachments/assets/0e243660-bd97-4dfd-97cb-f9bf9abbd073" />






