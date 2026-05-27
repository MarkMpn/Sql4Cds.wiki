SQL 4 CDS supports a wide range of expressions. It aims to support all the same expression types as shown in
[the T-SQL Expressions documentation](https://learn.microsoft.com/sql/t-sql/language-elements/expressions-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16).

However, only a subset of the standard T-SQL functions are currently implemented in SQL 4 CDS. The supported functions are listed
below. If other functions would be useful, please [create an issue](https://github.com/MarkMpn/Sql4Cds/issues/new/choose) with the details
of the required function.

## Aggregate Functions

* [AVG](https://learn.microsoft.com/sql/t-sql/functions/avg-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [COUNT](https://learn.microsoft.com/sql/t-sql/functions/count-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [MAX](https://learn.microsoft.com/sql/t-sql/functions/max-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [MIN](https://learn.microsoft.com/sql/t-sql/functions/min-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [SUM](https://learn.microsoft.com/sql/t-sql/functions/sum-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

> [!NOTE]
> When using the `OVER` clause, the `RANGE` and `UNBOUNDED FOLLOWING` options are not supported. See the [Window Functions](Window-Functions) page for more details

## Collation Functions

* [COLLATIONPROPERTY](https://learn.microsoft.com/sql/t-sql/functions/collation-functions-collationproperty-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## Configuration Functions

* [@@SERVERNAME](https://learn.microsoft.com/sql/t-sql/functions/servername-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [@@VERSION](https://learn.microsoft.com/sql/t-sql/functions/version-transact-sql-configuration-functions?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## Conversion Functions

* [CAST](https://learn.microsoft.com/sql/t-sql/functions/cast-and-convert-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [CONVERT](https://learn.microsoft.com/sql/t-sql/functions/cast-and-convert-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## Data Type Functions

* [DATALENGTH](https://learn.microsoft.com/sql/t-sql/functions/datalength-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [SQL_VARIANT_PROPERTY](https://learn.microsoft.com/sql/t-sql/functions/sql-variant-property-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## Date & Time Functions

* [CURRENT_TIMESTAMP](https://learn.microsoft.com/sql/t-sql/functions/current-timestamp-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [DATEADD](https://learn.microsoft.com/sql/t-sql/functions/dateadd-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [DATEDIFF](https://learn.microsoft.com/sql/t-sql/functions/datediff-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [DATEPART](https://learn.microsoft.com/sql/t-sql/functions/datepart-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [DATETRUNC](https://learn.microsoft.com/sql/t-sql/functions/datetrunc-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [DAY](https://learn.microsoft.com/sql/t-sql/functions/day-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [GETDATE](https://learn.microsoft.com/sql/t-sql/functions/getdate-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [GETUTCDATE](https://learn.microsoft.com/sql/t-sql/functions/getutcdate-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [MONTH](https://learn.microsoft.com/sql/t-sql/functions/month-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [SYSDATETIME](https://learn.microsoft.com/sql/t-sql/functions/sysdatetime-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [SYSDATETIMEOFFSET](https://learn.microsoft.com/sql/t-sql/functions/sysdatetimeoffset-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [SYSUTCDATETIME](https://learn.microsoft.com/sql/t-sql/functions/sysutcdatetime-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [YEAR](https://learn.microsoft.com/sql/t-sql/functions/year-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## JSON Functions

* [ISJSON](https://learn.microsoft.com/sql/t-sql/functions/isjson-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [JSON_PATH_EXISTS](https://learn.microsoft.com/sql/t-sql/functions/json-path-exists-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [JSON_QUERY](https://learn.microsoft.com/sql/t-sql/functions/json-query-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [JSON_VALUE](https://learn.microsoft.com/sql/t-sql/functions/json-value-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## Logical Functions

* [IIF](https://learn.microsoft.com/sql/t-sql/functions/logical-functions-iif-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## Relational Operators

* [OPENJSON](https://learn.microsoft.com/sql/t-sql/functions/openjson-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [OPENROWSET(BULK)](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql?view=sql-server-ver17&WT.mc_id=DX-MVP-5004203)
* [STRING_SPLIT](https://learn.microsoft.com/en-us/sql/t-sql/functions/string-split-transact-sql?view=sql-server-ver17&WT.mc_id=DX-MVP-5004203)

## Mathematical Functions

* [ABS](https://learn.microsoft.com/en-us/sql/t-sql/functions/abs-transact-sql?view=sql-server-ver17&WT.mc_id=DX-MVP-5004203)
* [CEILING](https://learn.microsoft.com/en-us/sql/t-sql/functions/ceiling-transact-sql?view=sql-server-ver17&WT.mc_id=DX-MVP-5004203)
* [FLOOR](https://learn.microsoft.com/en-us/sql/t-sql/functions/floor-transact-sql?view=sql-server-ver17&WT.mc_id=DX-MVP-5004203)
* [ROUND](https://learn.microsoft.com/en-us/sql/t-sql/functions/round-transact-sql?view=sql-server-ver17&WT.mc_id=DX-MVP-5004203)
* [SIGN](https://learn.microsoft.com/en-us/sql/t-sql/functions/sign-transact-sql?view=sql-server-ver17&WT.mc_id=DX-MVP-5004203)

## Metadata Functions

* [SERVERPROPERTY](https://learn.microsoft.com/sql/t-sql/functions/serverproperty-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## Ranking Functions

* [ROW_NUMBER](https://learn.microsoft.com/en-us/sql/t-sql/functions/row-number-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [RANK](https://learn.microsoft.com/en-us/sql/t-sql/functions/rank-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [DENSE_RANK](https://learn.microsoft.com/en-us/sql/t-sql/functions/dense-rank-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

> [!NOTE]
> The `RANGE` and `UNBOUNDED FOLLOWING` options are not supported. See the [Window Functions](Window-Functions) page for more details

## String Functions

* [ASCII](https://learn.microsoft.com/sql/t-sql/functions/ascii-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [CHAR](https://learn.microsoft.com/sql/t-sql/functions/char-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [CHARINDEX](https://learn.microsoft.com/sql/t-sql/functions/charindex-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [LEFT](https://learn.microsoft.com/sql/t-sql/functions/left-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [LEN](https://learn.microsoft.com/sql/t-sql/functions/len-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [LOWER](https://learn.microsoft.com/sql/t-sql/functions/lower-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [LTRIM](https://learn.microsoft.com/sql/t-sql/functions/ltrim-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [NCHAR](https://learn.microsoft.com/sql/t-sql/functions/nchar-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [PATINDEX](https://learn.microsoft.com/sql/t-sql/functions/patindex-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [REPLACE](https://learn.microsoft.com/sql/t-sql/functions/replace-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [RIGHT](https://learn.microsoft.com/sql/t-sql/functions/right-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [RTRIM](https://learn.microsoft.com/sql/t-sql/functions/rtrim-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [STRING_AGG](https://learn.microsoft.com/en-us/sql/t-sql/functions/string-agg-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver17)
* [STUFF](https://learn.microsoft.com/sql/t-sql/functions/stuff-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [SUBSTRING](https://learn.microsoft.com/sql/t-sql/functions/substring-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [TRIM](https://learn.microsoft.com/sql/t-sql/functions/trim-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [UNICODE](https://learn.microsoft.com/sql/t-sql/functions/unicode-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [UPPER](https://learn.microsoft.com/sql/t-sql/functions/upper-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

## Security Functions

* [CURRENT_USER](https://learn.microsoft.com/sql/t-sql/functions/current-user-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [SESSION_USER](https://learn.microsoft.com/sql/t-sql/functions/session-user-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [SYSTEM_USER](https://learn.microsoft.com/sql/t-sql/functions/system-user-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [USER](https://learn.microsoft.com/sql/t-sql/functions/user-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [USER_NAME](https://learn.microsoft.com/sql/t-sql/functions/user-name-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

For the `USER_NAME` function, only the variant with no parameter value is supported. This returns the name of the current user.

## System Functions

* [@@ERROR](https://learn.microsoft.com/sql/t-sql/functions/error-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [@@IDENTITY](https://learn.microsoft.com/sql/t-sql/functions/identity-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [@@ROWCOUNT](https://learn.microsoft.com/sql/t-sql/functions/rowcount-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [ERROR_LINE](https://learn.microsoft.com/sql/t-sql/functions/error-line-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [ERROR_MESSAGE](https://learn.microsoft.com/sql/t-sql/functions/error-message-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [ERROR_NUMBER](https://learn.microsoft.com/sql/t-sql/functions/error-number-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [ERROR_PROCEDURE](https://learn.microsoft.com/sql/t-sql/functions/error-procedure-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [ERROR_SEVERITY](https://learn.microsoft.com/sql/t-sql/functions/error-severity-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [ERROR_STATE](https://learn.microsoft.com/sql/t-sql/functions/error-state-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [FORMATMESSAGE](https://learn.microsoft.com/sql/t-sql/functions/formatmessage-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [ISNULL](https://learn.microsoft.com/sql/t-sql/functions/isnull-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
* [NEWID](https://learn.microsoft.com/sql/t-sql/functions/newid-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

The `@@IDENTITY` function returns an [`EntityReference`](Data%20Types#entityreference-type) type value instead of the normal `int` type.

## Predicates

* [CONTAINS](https://learn.microsoft.com/sql/t-sql/queries/contains-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)

For the `CONTAINS` function, only simple `CONTAINS(column, 'word1 OR word2 OR word3')` usages are allowed. Multiple columns or
more complex search conditions are not supported. This pattern can be used on multi-select picklist ("Choices") fields to find
records that have one of a set of values selected, and will be translated to the FetchXML `containvalues` operator where possible.