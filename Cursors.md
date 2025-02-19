[Cursors](https://learn.microsoft.com/en-us/sql/relational-databases/cursors?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) can be used to operate on individual rows one at a time.

A cursor must first be [`DECLARE`d](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/declare-cursor-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) with the `SELECT` statement that defines the data that it will operate on. SQL 4 CDS currently only supports [static cursors](https://learn.microsoft.com/en-us/sql/relational-databases/cursors?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16#static) - any attempts to use dynamic, keyset or fast-forward cursors will generate an error.

Once declared, the cursor must then be [`OPEN`ed](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/open-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) ready for use. At this point the `SELECT` statement will be executed and a copy of the results stored in the cursor.

Data can now be [`FETCH`ed](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/fetch-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) from the cursor. SQL 4 CDS implements all the available `FETCH` options, allowing you to navigate forwards and backwards through the data in the cursor.

The [`@@FETCH_STATUS`](https://learn.microsoft.com/en-us/sql/t-sql/functions/fetch-status-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) function can be used to identify whether data was successfully `FETCH`ed from the cursor - this is commonly used in a loop to process all the available data.

Once you have finished using the cursor it should be [`CLOSE`d](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/close-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) and [`DEALLOCATE`d](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/deallocate-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) to release the resources used in SQL 4 CDS to store the data.

## DECLARE

The following [`DECLARE`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/declare-cursor-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) syntax is supported:

ISO syntax:

```
DECLARE cursor_name [ INSENSITIVE ] CURSOR
    FOR select_statement
    [ FOR READ_ONLY ]
```

Transact-SQL extended syntax:

```
DECLARE cursor_name CURSOR [ LOCAL | GLOBAL ]
    [ FORWARD_ONLY | SCROLL ]
    [ STATIC ]
    [ READ_ONLY ]
    FOR select_statement
```

## OPEN

The following [`OPEN`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/open-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) syntax is supported:

```
OPEN [ GLOBAL ] cursor_name
```

## FETCH

The following [`FETCH`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/fetch-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) syntax is supported:

```
FETCH
    [ [ NEXT | PRIOR | FIRST | LAST
        | ABSOLUTE { n | @nvar }
        | RELATIVE { n | @nvar }
      ]
      FROM
    ]
[ GLOBAL ] cursor_name
[ INTO @variable_name [ ,...n ] ]
```

## CLOSE

The following [`CLOSE`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/close-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) syntax is supported:

```
CLOSE [ GLOBAL ] cursor_name
```

## DEALLOCATE

The following [`DEALLOCATE`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/deallocate-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) syntax is supported:

```
DEALLOCATE [ GLOBAL ] cursor_name
```

## Examples

```sql
-- Declare the cursor
DECLARE MyCursor CURSOR
FOR
SELECT name
FROM   account

-- Open the cursor - a snapshot of the data is taken at this point
OPEN MyCursor

-- Declare a variable to hold the data from each row
DECLARE @name NVARCHAR(100)

-- Try to get the first row from the cursor and store the results in @name
FETCH NEXT FROM MyCursor INTO @name

-- Keep iterating over the data in the cursor until we reach the end
WHILE @@FETCH_STATUS = 0
BEGIN
  -- TODO: Process data from current row, available in @name

  -- Move on to the next row
  FETCH NEXT FROM MyCursor INTO @name
END
```