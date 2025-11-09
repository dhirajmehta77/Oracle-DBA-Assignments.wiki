## 1.Create listener with port 1721 via netmgr.
<pre>[oracle@localhost ~]$ !netmgr
Netmgr
[oracle@localhost ~]$ lsnrctl start LISTENER20

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 07-SEP-2025 16:34:11

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener20/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.165.26.110)(PORT=1721)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.165.26.110)(PORT=1721)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER20
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                07-SEP-2025 16:34:12
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener20/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.165.26.110)(PORT=1721)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully
[oracle@localhost ~]$</pre>

## 2.Create TNSnames file with manual method.

Null

## 3.Perform db connectivity using service name

> When listener is down
<pre>[oracle@localhost ~]$ sqlplus sys/oracle@prod

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 14 17:19:28 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

ERROR:
ORA-12541: TNS:no listener</pre>

> When listener is up
<pre>[oracle@localhost ~]$ sqlplus sys/oracle@prod as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 14 17:24:01 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> !
[oracle@localhost ~]$ tnsping prod

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 14-SEP-2025 17:25:16

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 10.165.26.110)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = prod)))
OK (10 msec)</pre>

## 4.List out some ORA error if user is not able to do connectivity using service name due to listener issues 

<pre>ORA-12514: TNS:listener does not currently know of service requested in connect descriptor
ORA-12541: TNS:no listener
ORA-12560: TNS:protocol adapter error
ORA-12154: TNS:could not resolve the connect identifier specified
ORA-12505: TNS:listener does not currently know of SID given in connect descriptor</pre>

## 5.How to stop, start the listener process?

<pre>[oracle@localhost ~]$ lsnrctl start listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 14-SEP-2025 16:42:40

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.165.26.110)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.165.26.110)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     listener
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                14-SEP-2025 16:42:41
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.165.26.110)(PORT=1521)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully
[oracle@localhost ~]$ lsnrctl stop listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 14-SEP-2025 16:42:57

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.165.26.110)(PORT=1521)))
The command completed successfully</pre>


## 6. How to check status of listener 
<pre>[oracle@localhost ~]$ lsnrctl status

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 14-SEP-2025 16:44:15

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.165.26.110)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     listener
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                14-SEP-2025 16:44:06
Uptime                    0 days 0 hr. 0 min. 8 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.165.26.110)(PORT=1521)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully</pre>

## 7. What command you will use to reload listener ? 

<pre>[oracle@localhost ~]$ lsnrctl reload

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 14-SEP-2025 16:47:18

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.165.26.110)(PORT=1521)))
The command completed successfully</pre>

## 8.How to check listener status from os promt 

<pre>[oracle@localhost ~]$ lsnrctl status

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 14-SEP-2025 16:44:15

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.165.26.110)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     listener
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                14-SEP-2025 16:44:06
Uptime                    0 days 0 hr. 0 min. 8 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.165.26.110)(PORT=1521)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully</pre>

## 9.	How to kill listener process (pid) from os prompt 
<pre>[oracle@localhost ~]$ ps -ef | grep tnslsnr
oracle    3994     1  0 16:44 ?        00:00:00 /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr listener -inherit
oracle    4557  3736  0 16:52 pts/0    00:00:00 grep --color=auto tnslsnr
[oracle@localhost ~]$ kill -9 3994
[oracle@localhost ~]$ ps -ef | grep tnslsnr
oracle    4645  3736  0 16:54 pts/0    00:00:00 grep --color=auto tnslsnr</pre>



## 10.	How to check listener logs

<pre>[oracle@localhost trace]$ cd /u01/app/oracle/diag/tnslsnr/localhost/listener/trace/
[oracle@localhost trace]$  tail -1 listener.log
14-SEP-2025 16:47:18 * (CONNECT_DATA=(CID=(PROGRAM=)(HOST=localhost.localdomain)(USER=oracle))(COMMAND=reload)(ARGUMENTS=64)(SERVICE=LISTENER)(VERSION=318767104)) * reload * 0</pre>




