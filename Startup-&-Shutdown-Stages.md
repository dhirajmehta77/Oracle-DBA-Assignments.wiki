# How to start DB in restricted mode.

## Method 1 ( IF database is down ) 
`STARTUP RESTRICT;`
<pre>
SQL> startup restrict
ORACLE instance started.

Total System Global Area 1442836560 bytes
Fixed Size                  8896592 bytes
Variable Size             352321536 bytes
Database Buffers         1073741824 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL>
</pre>
<img width="435" height="224" alt="image" src="https://github.com/user-attachments/assets/f6a2287d-a566-4c2f-8ee0-ae62952e9558" />

* Verify
<pre>
SQL> SELECT logins FROM v$instance;

LOGINS
----------
RESTRICTED

SQL>
</pre>
<img width="433" height="142" alt="image" src="https://github.com/user-attachments/assets/b22264e5-f82a-465b-a80d-c37c12140f55" />

## Method 2 ( IF database is up ) 
`ALTER SYSTEM ENABLE RESTRICTED SESSION;`
`SELECT logins FROM v$instance;`
<pre>
SQL> ALTER SYSTEM ENABLE RESTRICTED SESSION;

System altered.

SQL>
SQL>
SQL> SELECT logins FROM v$instance;

LOGINS
----------
RESTRICTED

SQL>
</pre>

<img width="499" height="269" alt="image" src="https://github.com/user-attachments/assets/315e64f8-5631-4186-8ee4-1cf6ba51966c" />

#  How to bring DB to no restricted mode.
<pre>
SQL> ALTER SYSTEM DISABLE RESTRICTED SESSION;

System altered.

SQL>
SQL>
SQL>
SQL> SELECT logins FROM v$instance;

LOGINS
----------
ALLOWED

SQL>
</pre>
<img width="486" height="255" alt="image" src="https://github.com/user-attachments/assets/005d28b6-6eb0-4632-a9f2-e416cd4a04a0" />








