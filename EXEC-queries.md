SQL 4 CDS translates `EXEC` queries to execute a built-in message or custom action or custom API using stored procedure syntax.

The supported syntax is the same as [SQL Server](https://learn.microsoft.com/sql/t-sql/language-elements/execute-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
with the exception that the `OUTPUT` clause is not supported.

Not all messages, custom actions or custom APIs are supported. To be able to be invoked as a stored procedure, all request fields for the message
(represented as input parameters to the stored procedure) must be scalar values (except for a single PagingInfo parameter if the output is an entity
collection).

If the response fields (if any) are either:

1. A single field of an entity-derived type, or
2. A single field of an entity collection, or
3. A single field of an array of a scalar type, or
4. Any number of fields of a scalar type

then the results will be output as individual columns with the same names as the output parameters or, if the output is an entity or entity collection of a known type, the attributes of that type will be used as the output columns.

If there is an entity type output parameter but the message metadata does not identify what type that entity will be, it will be returned as a JSON-formatted string. Otherwise, a column will be included in the output for each column defined for that entity type.

If the response fields are of another complex type, a single `Value` column will be returned with a single row containing a JSON-formatted string.

## Examples

### WhoAmI

```sql
DECLARE @UserId UNIQUEIDENTIFIER
EXEC WhoAmI @UserId = @UserId OUTPUT

SELECT @UserId
```

## sp_whoisactive

In addition to the messages defined in the Dataverse environment, the system stored procedure [`sp_whoisactive`](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver17) can also be used to execute dynamic SQL.

As described in the Microsoft documentation for that stored procedure, this can accept input and output parameters for values that can be used within the dynamic SQL.

> [!WARNING]
> Executing dynamic SQL can leave your application vulnerable to SQL injection attacks. Ensure any user input is appropriately sanitised and/or passed
> via parameters rather than being concatenated into the SQL statement to be executed.