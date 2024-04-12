SQL 4 CDS translates `INSERT` queries to a set of standard create requests that are processed by Dataverse / Dynamics 365.
It **does not** perform any unsupported modifications directly to the underlying SQL database.

The supported syntax is based on [SQL Server](https://learn.microsoft.com/sql/t-sql/statements/insert-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16).

```
INSERT
    [ INTO ]
    { table_name }
    (
        { column_name  } [ ,...n ]
    )
    {
        VALUES ( { expression } [ ,...n ]) [ ,...n ]
        | { select_statement }
    }
	[ OPTION ( { query_hint } [ ,...n ] ) ]
```

If you are inserting multiple records it is much more efficient to do so in a single query rather than have multiple
queries each inserting a single record - this allows SQL 4 CDS to take advantage of the [parallelism featres](Parallelism)
to insert your records quicker.

## Examples

### Simple record insert

```sql
INSERT INTO account (name)
VALUES ('Data8')
```

A new account will be created with the given name. The `@@IDENTITY` global variable will be set to the ID of the new account.

### Multiple inserts

```sql

INSERT INTO account (name)
VALUES ('Data8'), ('Data9')
```

Two new accounts will be created.

### Insert with SELECT query

```sql
INSERT INTO contact (firstname, lastname)
SELECT firstname, lastname FROM systemuser
```

New contact records will be created for each user, copying the names for each one.

### Inserting into a many-to-many relationship

```sql
INSERT INTO listmember (listid, entityid)
SELECT '44C3EAE1-252B-4D20-AD12-74AF0C9981D5', contactid FROM contact WHERE firstname = 'Mark'
```

All contacts called Mark will be added to the marketing list with the specified ID.

### Copy values between instances

```sql
INSERT INTO [UAT Instance].dbo.account (name)
SELECT name
FROM   [DEV Instance].dbo.account
```

Using a [cross-instance query](Cross%20Instance%20Queries), this copies the names of accounts from a development instance to a
UAT instance ready for testing.

### Ignoring duplicate key errors

```sql
INSERT INTO systemuserroles (systemuserid, roleid)
SELECT @NewUser,
       roleid
FROM   systemuserroles
WHERE  systemuserid = @OldUser
OPTION (USE HINT('IGNORE_DUP_KEY'))
```

The server will normally produce an error if you try to insert a value that already exists, with unique constraints imposed on
primary key and alternate key fields. Use the `IGNORE_DUP_KEY` query hint to ignore any such errors and continue inserting any
other records in the same batch.