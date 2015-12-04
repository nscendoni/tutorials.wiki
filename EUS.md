1. Install OUD with support for EUS
2. Create global user on Database:

> 	[oracle@rhel62 bin]$ sqlplus / as sysdba

> 	SQL*Plus: Release 11.2.0.3.0 Production on Tue Mar 24 11:48:22 2015

> 	Copyright (c) 1982, 2011, Oracle.  All rights reserved.


> 	Connected to:
> 	Oracle Database 11g Enterprise Edition Release 11.2.0.3.0 - 64bit Production
> 	With the Partitioning, OLAP, Data Mining and Real Application Testing options

> 	SQL> create user test1 identified globally;

> 	User created.

> 	SQL> grant create session to test1;

> 	Grant succeeded.

> 	SQL> grant connect to test1;

> 	Grant succeeded.


> 	SQL> quit
