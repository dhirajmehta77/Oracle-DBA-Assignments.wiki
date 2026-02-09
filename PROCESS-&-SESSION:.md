#  How to check total/active/inactive session?
## total session
<pre>
SQL> SELECT COUNT(*) AS total_sessions
FROM v$session;
  2  
TOTAL_SESSIONS
--------------
	    57
</pre>
<img width="428" height="124" alt="image" src="https://github.com/user-attachments/assets/9ff2fe87-62d4-45fa-9c5c-ce33070ac3ba" />

## active sessions
<pre>
SQL> select count(*) as active_sessions from v$session where status='ACTIVE';

ACTIVE_SESSIONS
---------------
	     57
SQL> 
</pre>
<img width="724" height="137" alt="image" src="https://github.com/user-attachments/assets/d524fb5e-204a-4099-a0aa-07230e6b77a0" />

## Inactive sessions
<pre>
SQL> select count(*) as active_sessions from v$session where status='INACTIVE';

ACTIVE_SESSIONS
---------------
	      1
SQL> 
</pre>
<img width="724" height="137" alt="image" src="https://github.com/user-attachments/assets/c84fd5b5-a759-49be-a933-946ca4a5894c" />


#  How to identify and kill inactive session?

<pre>
SQL> col username for a20
SQL> col machine for a30
SQL> col program for a50
SQL> set lin 200
SELECT sid,
       serial#,
       username,
       status,
       last_call_et,
       program,
       machine
  5    6    7    8  FROM v$session
WHERE status = 'INACTIVE'
  AND username IS NOT NULL;
 10  
       SID    SERIAL# USERNAME		   STATUS   LAST_CALL_ET PROGRAM					    MACHINE
---------- ---------- -------------------- -------- ------------ -------------------------------------------------- ------------------------------
	37	64092 SYSRAC		   INACTIVE	   12930 oraagent.bin@localhost.localdomain (TNS V1-V3)     localhost.localdomain
	38	 8810 SYS		   INACTIVE	    1228 sqlplus@localhost.localdomain (TNS V1-V3)	    localhost.localdomain

SQL> alter system kill session '37,64092';

System altered.

SQL> 
SQL> select sid, serial#, username, status, machine, program from v$session
   where status='INACTIVE' and
  3    username is NOT NULL;

       SID    SERIAL# USERNAME		   STATUS   MACHINE			   PROGRAM
---------- ---------- -------------------- -------- ------------------------------ --------------------------------------------------
	38	 8810 SYS		   INACTIVE localhost.localdomain	   sqlplus@localhost.localdomain (TNS V1-V3)

SQL> 
</pre>
<img width="1337" height="306" alt="image" src="https://github.com/user-attachments/assets/7f7ba709-e95f-4095-8dd6-9d0a45bd189e" />
<img width="1285" height="241" alt="image" src="https://github.com/user-attachments/assets/72a7d0a1-738c-4060-917c-372cededdd52" />

#  How to kill multiple inactive session via script?

##  first of all we have to generate kill command (Recommanded )

<pre>
SQL> select 'alter system kill session '''||sid||','||serial#||''' immediate;' from v$session
  2  where status = 'INACTIVE' and
  3  username is NOT NULL and
  4  username NOT IN ('SYS','SYSTEM');

'ALTERSYSTEMKILLSESSION'''||SID||','||SERIAL#||'''IMMEDIATE;'
------------------------------------------------------------------------------------------------------------------------
alter system kill session '99,45852' immediate;
alter system kill session '116,41247' immediate;

SQL> 
</pre>
<img width="1122" height="173" alt="image" src="https://github.com/user-attachments/assets/0a1d05d0-014b-4bcc-a16e-dc4b8220ea93" />

## To create a script first we have to make directories, change the permission and ownership
<pre>
[root@localhost script]# mkdir -p /u03/session_kill/
[root@localhost script]# chmod -R 775 /u03
[root@localhost script]# chown -R oracle:oinstall /u03
</pre>
<img width="556" height="60" alt="image" src="https://github.com/user-attachments/assets/ba9e5de7-1036-41a9-b164-7b7af2585057" />

## Now we have to create a script 
<pre>
[oracle@localhost script]$ vi idle_session_kill.sql
</pre>
<img width="476" height="18" alt="image" src="https://github.com/user-attachments/assets/c0d6ec3c-37e8-4184-9ee0-951de8888a3e" />

<pre>
BEGIN
  FOR r IN (
    select sid, serial# from v$session
    where status = 'INACTIVE' and
    username IS NOT NULL and
    username NOT IN ('SYS','SYSTEM')
  ) LOOP
    EXECUTE IMMEDIATE
      'alter system kill session '''||r.sid||','||r.serial#||''' IMMEDIATE';
  END LOOP;
END;
/
</pre>

<img width="707" height="568" alt="image" src="https://github.com/user-attachments/assets/7a0f9d44-4e3c-4357-8eef-4f35af76017c" />

## Now the script is created first we verify the inactive sessions then we will execute the script

<pre>
SQL> select sid, serial#, username, status, machine, program from v$session
  2  where status='INACTIVE' and
  3  username is NOT NULL and
  4  username NOT IN ('SYS','SYSTEM');

       SID    SERIAL# USERNAME		   STATUS   MACHINE			   PROGRAM
---------- ---------- -------------------- -------- ------------------------------ --------------------------------------------------
	99	45852 HR		   INACTIVE localhost.localdomain	   sqlplus@localhost.localdomain (TNS V1-V3)
       116	41247 DHIRAJ		   INACTIVE localhost.localdomain	   sqlplus@localhost.localdomain (TNS V1-V3)

SQL> 
</pre>

<img width="1236" height="185" alt="image" src="https://github.com/user-attachments/assets/9b682263-37e8-4b2f-adb5-2bfa9ae90849" />

## now we execute the script
<pre>
SQL> @/u03/script/idle_session_kill.sql

PL/SQL procedure successfully completed.

SQL> 
</pre>

<img width="422" height="114" alt="image" src="https://github.com/user-attachments/assets/7114ba6c-75e4-4216-ae75-93ee1fd3cab7" />

## now we will verify
<pre>
SQL> select sid, serial#, username, status, machine, program from v$session
  2  where status='INACTIVE' and
  3  username is NOT NULL and
  4  username NOT IN ('SYS','SYSTEM');

no rows selected

SQL> 
</pre>
<img width="738" height="162" alt="image" src="https://github.com/user-attachments/assets/b5920cf3-80f3-4215-b7fa-e1b04c244f29" />


* Commands to check blocking session?
* How to increase process parameters?