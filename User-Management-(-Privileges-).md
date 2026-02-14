# Grant system privs(Create session, create tablespace) to user SHAUSR.
<pre>
SQL> grant create session,create tablespace to SHAUSR;

Grant succeeded.

SQL>
</pre>
<img width="967" height="124" alt="image" src="https://github.com/user-attachments/assets/b90bd8ee-30d9-49c1-8499-8d7896d46d21" />

# Grant system privs(Create session, create tablespace) to user SHAUSR1 with admin option.
<pre>
SQL> grant create session,create tablespace to SHAUSR1 with admin option;

Grant succeeded.

SQL>

</pre>
<img width="873" height="112" alt="image" src="https://github.com/user-attachments/assets/c315dc71-55c9-4efa-a2fc-56e514f7ce79" />

#  How to check which user has admin privs
<pre>
SQL> select grantee,privilege,admin_option from dba_sys_privs where admin_option='YES';

GRANTEE                        PRIVILEGE                      ADM
------------------------------ ------------------------------ ---
SHAUSR                         CREATE SESSION                 YES
SHAUSR1                        CREATE TABLESPACE              YES
SHAUSR1                        CREATE SESSION                 YES
SHAUSR                         CREATE TABLESPACE              YES
SYS                            CREATE ANY RULE SET            YES
SYS                            EXECUTE ANY RULE SET           YES
SYS                            CREATE RULE                    YES
SYS                            ALTER ANY RULE                 YES
SCHEDULER_ADMIN                MANAGE SCHEDULER               YES
SYSKM                          ADMINISTER KEY MANAGEMENT      YES
SYS                            DROP ANY RULE                  YES
</pre>
<img width="1028" height="355" alt="image" src="https://github.com/user-attachments/assets/6510915f-b782-40e8-9f42-11d96d4f5763" />

#  Grant object privs(Select , Insert) to user SHAUSR to access and insert HR.Employees tables.
<pre>
SQL> grant select,insert on hr.employees to SHAUSR;

Grant succeeded.

SQL>
</pre>
<img width="866" height="120" alt="image" src="https://github.com/user-attachments/assets/20eb44ab-5f28-4dec-b335-fd98d0d60114" />

#  Grant object privs(Select , Update) to user SHAUSR1 to access and append HR.Employees tables with Grant option.
<pre>
SQL> grant select,update on hr.employees to SHAUSR1 with grant option;

Grant succeeded.

SQL>
</pre>
<img width="947" height="117" alt="image" src="https://github.com/user-attachments/assets/a0008b77-004c-484a-8bce-ea7d1837c446" />

#  Create a read user "SHA_READ" and grant Select privs to access all HR Schemas database objects. (With Script)



# Revoke system privs(Create session, create tablespace) from user SHAUSR.
<pre>
SQL> revoke create session,create tablespace from  SHAUSR;

Revoke succeeded.

SQL>
<img width="792" height="124" alt="image" src="https://github.com/user-attachments/assets/9672b416-81f3-4bfd-affe-de8a38c6733e" />

#  Revoke object privs(Select , Insert) from user SHAUSR to restrict access HR.Employees tables.
<pre>
SQL> revoke select,insert on hr.employees from SHAUSR;

Revoke succeeded.

SQL>
</pre>
<img width="837" height="124" alt="image" src="https://github.com/user-attachments/assets/f99e436d-365a-43fe-a2f2-8ecf90d4d9c1" />









