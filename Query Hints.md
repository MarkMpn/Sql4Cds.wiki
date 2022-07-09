SQL 4 CDS supports query hints and table hints to control how the query is executed, similar to
[SQL Server](https://docs.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql?view=sql-server-ver16).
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

Any [SQL Server query hint](https://docs.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query?view=sql-server-ver16)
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