# Welcome to the SQL 4 CDS wiki!

SQL 4 CDS is a tool for XrmToolBox, a plugin for SQL Server Management Studio (SSMS) and a reusable engine, all to allow
users to interact with Microsoft Dataverse / Dynamics 365 databases using standard SQL syntax.

Note that it does not do any unsupported operations on the back-end SQL Server database. SQL 4 CDS does not touch, or even have access to,
this database. All data access and changes are translated automatically to supported FetchXML and other appropriate requests.

## General

* [Features](Features)
* [Installing](Installing)
* [Connecting](Connecting)

## Supported SQL Syntax

* [SELECT](SELECT%20queries)
* [INSERT](INSERT%20queries)
* [UPDATE](UPDATE%20queries)
* [DELETE](DELETE%20queries)
* [EXEC](EXEC%20queries)
* [EXECUTE AS/REVERT](Impersonation)
* [DECLARE/SET](Variables)
* [IF/WHILE/GOTO](Flow%20Control)
* [TRY/CATCH/THROW &amp; RAISERROR](Error%20Handling)
* [Data Types](Data%20Types)
* [Expressions](Expressions)
* [Query Hints](Query%20Hints)
* [Temporary Tables](Temporary-Tables)
* [Cursors](Cursors)
* [Window Functions](Window-Functions)

## Developers

* [ADO.NET Provider](ADO.NET%20Provider)