# SQL 4 CDS Features in XrmToolBox

## Execute Queries

The "Execute" button runs the current query. If there is any selected text in the query editor, only that portion
of the query runs. Otherwise, all the text in the query editor will run.

## Execution Plans

You can obtain execution plans using the "Display Estimated Execution Plan" and "Include Actual Execution Plan"
options. The execution plan will be shown in a new "SQL 4 CDS Execution Plan" pane. You can select nodes in the
execution plan and see its details in the Properties pane.

You can also double-click a "FetchXML Scan" node to open the corresponding FetchXML query in a new tab.

## Convert to FetchXML

Click the "Convert" > "FetchXML" button in the toolbar to convert the current SQL query to FetchXML. If the query requires more than
one FetchXML query, multiple tabs will be opened. This is equivalent to opening the estimated execution plan and double-clicking
on all the FetchXML Scan nodes.

## Convert to SQL

From the FetchXML Builder tool, open or build your FetchXML query, click "View" > "SQL Query" and then "Edit in SQL 4 CDS".

## Convert to M

Click the "Convert" > "M" button in the toolbar to convert the current SQL query to M format, ready to use in Power BI.

## Switch Connections

Use the drop-down menu in the toolbar to select a different connection to link the current query tab to. All connections that have
already been added to the Object Explorer pane will be listed here, as well as the option to pick a new connection. All connections
are managed by the standard XrmToolBox connection list.

## Connection Status

The yellow bar at the bottom of each query tab shows summary information about the connection:

* Current status
* Server name
* Username
* Organization name
* Elapsed time
* Row count

Click on the username field to impersonate another user or revert to the original user. Alternatively, use the `EXECUTE AS`/`REVERT`
query syntax.

## Format Query

Click the "Convert" button in the toolbar to apply standard formatting to the current query tab.

## Browse Metadata

The Object Explorer pane displays details of the tables that are available in each instance. These are split into two sections,
"Entities" and "Metadata". Within each table you can browse the list of attributes (columns) and relationships. Double-click on
any to add them to your query.

## Manage TDS Endpoint

For online instances, a "TDS Endpoint" item will be shown within the Object Explorer. Right-click on this for options to enable or
disable the TDS Endpoint feature.

## Settings

Click the "Settings" button in the toolbar to access configuration options.

### Quoted Identifiers

Controls how double quotes are handled when parsing the SQL queries, equivalent to the
[`SET QUOTED_IDENTIFIER`](https://docs.microsoft.com/en-gb/sql/t-sql/statements/set-quoted-identifier-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver15)
command in T-SQL.

### Batch Size

Controls how many records will be sent in each batch for `INSERT`/`UPDATE`/`DELETE` statements. You may want to tweak
this setting for better performance for bulk operations.

### Max. Degree of Parallelism

Controls how many batches of records can be sent simultaneously for `INSERT`/`UPDATE`/`DELETE` statements. You may
want to tweak this setting for better performance for bulk operations.

### Use Bulk Delete Operations

When running a `DELETE` command, use this option to run it as a background bulk delete operation in Dataverse rather
than deleting each record individually.

### Bypass Custom Plugins

Set to True if you want to skip executing any custom plugins when you run `INSERT`/`UPDATE`/`DELETE` operations.

### Use TDS Endpoint where possible

Enable this option to run queries against the TDS Endpoint when it is enabled and the SQL query uses only supported
[Dataverse SQL](https://docs.microsoft.com/en-us/power-apps/developer/data-platform/how-dataverse-sql-differs-from-transact-sql?tabs=supported).

### Show FetchXML in Estimated Execution Plans

When you get an estimated execution plan, set this to True to see how the query would be executed using FetchXML
even if the query can be executed with the TDS Endpoint. Useful if you want to convert the query to run from custom
SDK code.

### Timezone

Select whether date/time values should be treated as if they are in the UTC timezone or your local time zone. TDS Endpoint
only supports UTC timezone.

### Limit results

Specify a number here to only get the first records from each query without having to specify a `TOP` clause explicitly.

### Maximum retrievals

Some queries may use a lot of API requests, so use this option to prevent runaway queries consuming all your available
API request limits.

### Warn when inserting/updating/deleting records

Present a confirmation message before any data changes are made. If you are expecting to only modify 1 record at a time, set
this to 1 and you'll be prompted if your query unexpectedly affects 2 or more records.

### Block DELETE without WHERE

Prevents you running a `DELETE` command that doesn't have a corresponding `WHERE` clause and accidentally deleting
all your records. If you do need to delete all records you can work around this safety limit for an individual query
by adding a WHERE clause like `WHERE 1 = 1`.

### Block UPDATE without WHERE

Prevents you running an `UPDATE` command that doesn't have a corresponding `WHERE` clause and accidentally modifying
all your records. If you do need to update all records you can work around this safety limit for an individual query
by adding a WHERE clause like `WHERE 1 = 1`.

### Show tooltips

Hover over column and table names in your query and you'll be shown a tooltip with the display name and description of
the query. Use this option to turn this on or off.

### Auto-size columns

Adjust the width of columns in the grid to fit the returned data. Can be slow in large result sets.

### Remember session details

Stores all your open tabs even if you don't save your queries so they are available next time you open the tool.

### Show date/time values in local format

Date/time values are normally shown in ISO standard format (`yyyy-MM-dd HH:mm:ss`). This may cause issues when you
copy & paste the values to Excel depending on your regional settings, so this option displays them according to your
local format. Note that this does not change the time zone of the results, only how they are formatted.

### Use native FetchXML to SQL Conversion

Set to True to use the built-in conversion method when converting FetchXML queries to SQL. This generally gives more
complex SQL queries but gives a better view of how the query will be executed.
