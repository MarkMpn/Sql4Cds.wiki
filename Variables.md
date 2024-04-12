Variables can be declared and set in SQL 4 CDS as described in the
[T-SQL documentation](https://learn.microsoft.com/sql/t-sql/language-elements/variables-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16).
Specifically you can use [DECLARE](https://learn.microsoft.com/sql/t-sql/language-elements/declare-local-variable-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
to create a variable, set its value using [SET](https://learn.microsoft.com/sql/t-sql/language-elements/set-local-variable-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16)
or [SELECT](https://learn.microsoft.com/sql/t-sql/language-elements/select-local-variable-transact-sql?WT.mc_id=DX-MVP-5004203&view=sql-server-ver16),
and then use the variable in a subsequent [expression](Expressions).

Variables can also be provided as parameters using the [ADO.NET Provider](ADO.NET%20Provider).