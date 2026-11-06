SQL 4 CDS supports query hints and table hints to control how the query is executed, similar to
[SQL Server](https://learn.microsoft.com/sql/t-sql/queries/hints-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16).
Currently, join hints are not supported.

## Table Hints

The only currently supported table hint is `NOLOCK`. This applies the `no-lock` option to any generated FetchXML.

```sql
SELECT name
FROM   account (NOLOCK)
```

generates

```xml
<fetch xmlns:generator='MarkMpn.SQL4CDS' no-lock='true'>
  <entity name='account'>
    <attribute name='name' />
  </entity>
</fetch>
```

Attempting to use any other table hint will generate an "Unsupoprted table hint" error.

## Query Hints

Any [SQL Server query hint](https://learn.microsoft.com/sql/t-sql/queries/hints-transact-sql-query?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
can be used, but only the following hints currently have any effect in SQL 4 CDS:

### MAXDOP

Overrides the maximum number of worker threads used for `INSERT` `UPDATE` and `DELETE` queries defined in the Settings dialog.
Must be set to a value of 1 or greater.

```sql
UPDATE contact
SET    firstname = 'Mark'
OPTION (MAXDOP 10)
```

This hint has no effect on other query types.

### NO_PERFORMANCE_SPOOL

A table spool may be added to cache the results of an inner query used by a nested loop operator. This option disables this
and runs the inner query for each record in the outer result set, which may be more efficient if the outer query produces
fewer results than the query plan anticipates.

```sql
SELECT name,
       (SELECT   TOP 1 fullname
        FROM     contact
        WHERE    parentcustomerid = account.accountid
        ORDER BY createdon DESC) AS LatestContact
FROM   account
OPTION (NO_PERFORMANCE_SPOOL)
```

### BYPASS_CUSTOM_PLUGIN_EXECUTION

This custom SQL 4 CDS hint disables plugins when running an `INSERT`, `UPDATE` or `DELETE` query, and can be used instead of
enabling the option to bypass plugins for all queries in the Settings dialog.

```sql
UPDATE contact
SET    firstname = 'Mark'
OPTION (USE HINT ('BYPASS_CUSTOM_PLUGIN_EXECUTION'))
```

### RETRIEVE_TOTAL_RECORD_COUNT

Dataverse provides a fast method of getting the total number of records in a table using the RetrieveTotalRecordCount message,
but the values returned by this message are cached and therefore don't provide a reliable figure when accuracy is required.
If a table contains a large number of records and a fast but possibly out of date result to a simple `SELECT COUNT(*) FROM table`
query is required, this hint can be used to activate this optimization.

```sql
SELECT COUNT(*)
FROM   account
OPTION (USE HINT ('RETRIEVE_TOTAL_RECORD_COUNT'))
```

### DEBUG_BYPASS_OPTIMIZATION

Generally used for debugging the SQL 4 CDS engine itself and not for normal use, this skips the entire query optimization step
and allows the naive query plan to be reviewed.

```sql
SELECT COUNT(*)
FROM   account
OPTION (USE HINT ('DEBUG_BYPASS_OPTIMIZATION'))
```

### FETCHXML_PAGE_SIZE

Sets the number of records to be retrieved in each page of a FetchXML request. By default the maximum 5,000 records will be
retrieved at once, but if a large number of columns are requested this will be reduced automatically to improve responsiveness.
If over 100 columns are requested only 1,000 records will be retrieved at once, and if over 500 columns are requested the page
size is reduced automatically to 500. This hint can be used to override this to any value between 1 and 5,000.

```sql
SELECT name
FROM   account
OPTION (USE HINT ('FETCHXML_PAGE_SIZE_2000'))
```

### FORCE_SQL_4_CDS

Forces the query to be executed by SQL 4 CDS even if the query optimizer would normally choose to use the TDS Endpoint.

```sql
SELECT name
FROM   account
OPTION (USE HINT ('FORCE_SQL_4_CDS'))
```

`FORCE_SQL4CDS` can also be used as a synonym.

### DISABLE_STATE_TRANSITIONS

Disables the state transition logic which is normally applied to `UPDATE` queries. This logic normally attempts to apply a
sequence of updates to change a record from one state to another if
[restricted state transitions are enabled](https://markcarrington.dev/2023/01/30/msdyn365-internals-restricted-state-transitions/)
for the entity.

For example, if an opportunity record is currently in Lost status and a query attempts to change it to Won, SQL 4 CDS will
execute the following query by applying an initial Update request to change the state to Open, followed by a `WinOpportunity`
request to change the state to Won:

```sql
UPDATE opportunity
SET    statecode = 1,
	   statuscode = 3
WHERE  opportunityid = '...'
```

This hint disables this logic and allows the query to be executed as-is, which may be useful if the state transition logic
is not required or if the query is being used to update a record to a state which is not normally allowed.

```sql
UPDATE opportunity
SET    statecode = 1,
	   statuscode = 3
WHERE  opportunityid = '...'
OPTION (USE HINT ('DISABLE_STATE_TRANSITIONS'))
```

### BATCH_SIZE

Sets the number of records to be updated in each batch when executing an `INSERT`, `UPDATE` or `DELETE` query. By default the
global settings for SQL 4 CDS determine the batch size, but this hint can be used to override this to any value between 1 and
1,000 for an individual query.

```sql
UPDATE contact
SET    firstname = 'Mark'
OPTION (USE HINT ('BATCH_SIZE_100'))
```

### IGNORE_DUP_KEY

This is an option on unique indexes in SQL Server, but is used as a query hint in SQL 4 CDS to get the same effect. When inserting
records, this hint indicates that any duplicate key errors should be silently ignored instead of stopping the batch with an error.
For example, you could use this query to copy security roles from one user to another without worrying about whether the new user
already has any of those roles:

```sql
INSERT INTO systemuserroles (systemuserid, roleid)
SELECT @NewUser,
       roleid
FROM   systemuserroles
WHERE  systemuserid = @OldUser
OPTION (USE HINT ('IGNORE_DUP_KEY'))
```

### USE_LEGACY_UPDATE_MESSAGES

When updating owner or state fields, this hint forces SQL 4 CDS to generate `AssignRequest` or `SetStateRequest` requests
instead of the standard `UpdateRequest` messages. If other fields are being updated at the same time, those fields will still
use an `UpdateRequest`. If multiple requests are needed to update all the required fields, the requests for each individual
record will be combined in a transaction.

```sql
UPDATE contact
SET    ownerid = CURRENT_USER,
       statecode = 1
WHERE  ...
OPTION (USE HINT ('USE_LEGACY_UPDATE_MESSAGES'))
```

### CONTINUE_ON_ERROR

When a DML statement is working on multiple records, by default the statement will fail as soon as a single record fails. SQL 4 CDS does not support transactions so any records that have already been processed will remain, but any unprocessed records will not be touched. 

If you want the statement to get as much work done as possible before stopping with an error, this query hint causes the engine to note any failures internally but continue working on any remaining records. Once all records have been processed, any errors that occurred will be raised.

```sql
UPDATE account
SET    name += ' Updated'
WHERE  ...
OPTION (USE HINT ('CONTINUE_ON_ERROR'))
```

If 100 records are covered by the `WHERE` clause but the first one fails to update for any reason, with this hint specified the other 99 records will still be updated. Without the hint, no records would be updated.

### NO_DIRECT_DML

Most `UPDATE` and `DELETE` operations require querying the table to be updated first to identify the unique keys of the records to be affected. When the query specifies the IDs however, the engine optimizes this to avoid the read and uses the supplied key values directly. Using this hint disables this optimization and forces the engine to check that a record exists with the specified key before attempting the update or delete operation.

```sql
UPDATE account
SET    name = 'Updated'
WHERE  accountid = '70C8943D-5E8F-4092-B4D5-A01DF1E031F3'
OPTION (USE HINT ('NO_DIRECT_DML'))
```

### MINIMAL_UPDATES

When a record is updated in Dataverse, various plugins, flows or other automations can be triggered depending on what columns are being set. It can therefore be important to ensure that only columns that are genuinely being changed are included in an `UPDATE` statement to avoid triggering these processes when setting a column to the existing value. If you are updating many columns at once this can be hard to achieve without writing a large number of different queries to handle each possible combination that needs to be set, so this query hint forces the engine to check the existing values for each record and only run an update on the columns that have genuinely changed for that record.

```sql
UPDATE account
SET    ownerid = CURRENT_USER,
       statecode = 1
WHERE  industrycode = 1
OPTION (USE HINT ('MINIMAL_UPDATES'))
```

This would normally trigger an update for each account record in the matching industry. With this hint applied however, the existing owner and state code of each record is checked first. If both already have the new value, no update is applied to that row. If the owner is already the correct value but the state code is not, the update is triggered but only includes the state code change, and vice versa.

### FetchXML Compatible Hints

In addition to the hints listed above which affect the query plan generated by SQL 4 CDS, FetchXML also supports a number of
query hints itself which can be passed through to the underlying SQL Server database. If any of these hints are used in your
query they will automatically be added to the generated FetchXML. See the list of
[supported query options](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml-performance?WT.mc_id=DX-MVP-5004203#supported-query-options).
