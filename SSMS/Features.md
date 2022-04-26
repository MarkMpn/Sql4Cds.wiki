# SQL 4 CDS Features in SSMS

## Execute Queries

The SQL 4 CDS plugin will automatically detect when you are running a query that is for a D365 instance and is not
already supported by the TDS Endpoint. Queries for regular SQL Server instances, and queries that only use supported
[Dataverse SQL](https://docs.microsoft.com/en-us/power-apps/developer/data-platform/how-dataverse-sql-differs-from-transact-sql?tabs=supported),
will continue to run without any interference by SQL 4 CDS.

When SQL 4 CDS detects an appropriate query that it can run, you will get the results in the grid and message panes
as normal. The message pane will also show a header indicating it has used SQL 4 CDS.

If you do find SQL 4 CDS is incorrectly intercepting a query you do not want it to work with, include the phrase
`Bypass SQL 4 CDS` in your query. This can be in a comment, e.g.

```sql
-- Bypass SQL 4 CDS
SELECT name FROM account
```

## Execution Plans

You can obtain execution plans using the standard "Display Estimated Execution Plan" and "Include Actual Execution Plan"
options. The execution plan will be shown in a new "SQL 4 CDS Execution Plan" pane. You can select nodes in the
execution plan and see its details in the Properties pane in the same way as for a regular SQL Server execution plan.

You can also double-click a "FetchXML Scan" node to open the corresponding FetchXML query in a new tab.

## Convert to FetchXML

Click the "FetchXML" button in the toolbar to convert the current SQL query to FetchXML. If the query requires more than
one FetchXML query, multiple tabs will be opened. This is equivalent to opening the estimated execution plan and double-clicking
on all the FetchXML Scan nodes.

## Convert to SQL

With an XML file open and a TDS Endpoint instance selected in the Object Explorer, click the "SQL" button in the toolbar
to convert the query to SQL.

## Convert to M

Click the "M" button in the toolbar to convert the current SQL query to M format, ready to use in Power BI.

## Settings

SQL 4 CDS settings can be configured in SSMS under the Tools > Options menu. A new "SQL 4 CDS" section is added
to the list of available options on the left.

### Bypass Custom Plugins

Set to True if you want to skip executing any custom plugins when you run `INSERT`/`UPDATE`/`DELETE` operations.

### Show FetchXML in Estimated Execution Plans

When you get an estimated execution plan, set this to True to see how the query would be executed using FetchXML
even if the query can be executed with the TDS Endpoint. Useful if you want to convert the query to run from custom
SDK code.

### Use native FetchXML to SQL Conversion

Set to True to use the built-in conversion method when converting FetchXML queries to SQL. This generally gives more
complex SQL queries but gives a better view of how the query will be executed.

### Batch Size

Controls how many records will be sent in each batch for `INSERT`/`UPDATE`/`DELETE` statements. You may want to tweak
this setting for better performance for bulk operations.

### Max. Degree of Parallelism

Controls how many batches of records can be sent simultaneously for `INSERT`/`UPDATE`/`DELETE` statements. You may
want to tweak this setting for better performance for bulk operations.

### Block DELETE without WHERE

Prevents you running a `DELETE` command that doesn't have a corresponding `WHERE` clause and accidentally deleting
all your records. If you do need to delete all records you can work around this safety limit for an individual query
by adding a WHERE clause like `WHERE 1 = 1`.

### Block UPDATE without WHERE

Prevents you running an `UPDATE` command that doesn't have a corresponding `WHERE` clause and accidentally modifying
all your records. If you do need to update all records you can work around this safety limit for an individual query
by adding a WHERE clause like `WHERE 1 = 1`.