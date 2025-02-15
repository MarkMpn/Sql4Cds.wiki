[Cursors](https://learn.microsoft.com/en-us/sql/relational-databases/cursors?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) can be used to operate on individual rows one at a time.

A cursor must first be [`DECLARE`d](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/declare-cursor-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) with the `SELECT` statement that defines the data that it will operate on. SQL 4 CDS currently only supports [static cursors](https://learn.microsoft.com/en-us/sql/relational-databases/cursors?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16#static) - any attempts to use dynamic, keyset or fast-forward cursors will generate an error.

Once declared, the cursor must then be [`OPEN`ed](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/open-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) ready for use. At this point the `SELECT` statement will be executed and a copy of the results stored in the cursor.

Data can now be [`FETCH`ed](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/fetch-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) from the cursor. SQL 4 CDS implements all the available `FETCH` options, allowing you to navigate forwards and backwards through the data in the cursor.

The [`@@FETCH_STATUS`](https://learn.microsoft.com/en-us/sql/t-sql/functions/fetch-status-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) function can be used to identify whether data was successfully `FETCH`ed from the cursor - this is commonly used in a loop to process all the available data.

Once you have finished using the cursor it should be [`CLOSE`d](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/close-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) and [`DEALLOCATE`d](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/deallocate-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16) to release the resources used in SQL 4 CDS to store the data.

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