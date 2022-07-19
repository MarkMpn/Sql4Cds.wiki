As well as running individual queries, SQL 4 CDS can also handle scripts containing multiple queries which are executed sequentially,
and control-of-flow statements to execute queries in a loop or only when specific conditions are met.

The supported control-of-flow statements are:

* [BEGIN...END](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/begin-end-transact-sql?view=sql-server-ver16)
* [BREAK](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/break-transact-sql?view=sql-server-ver16)
* [CONTINUE](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/continue-transact-sql?view=sql-server-ver16)
* [GOTO](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/goto-transact-sql?view=sql-server-ver16)
* [IF...ELSE](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/if-else-transact-sql?view=sql-server-ver16)
* [WAITFOR](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/waitfor-transact-sql?view=sql-server-ver16)
* [WHILE](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/while-transact-sql?view=sql-server-ver16)