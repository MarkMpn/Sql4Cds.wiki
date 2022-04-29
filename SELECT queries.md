The supoprted syntax for SELECT queries is based on the [T-SQL](https://docs.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql?view=sql-server-ver15)
version. Rather than reproduce that documentation entirely, refer to the Microsoft documentation in the first instance.
This documentation serves to give a summary of the supported syntax and highlight any differences from the Microsoft version.

```
SELECT
	[ DISTINCT ]
	[ TOP ( { expression } ) [ PERCENT ] [ WITH TIES ] ]
	{
		*
		| { table_name | table_alias }.*
		| {
			[ { table_name | table_alias }. ] column_name
			| expression
			[ [ AS ] column_alias ]
		  }
		| column_alias = expression
		| @variable_name = expression
	} [ ,...n ]
	[ FROM { table_source } [ ,...n ] ]
	[ WHERE { search_condition } ]
	[ GROUP BY { group_by_expression } [ ,...n ] ]
	[ HAVING { search_condition } ]
```

## FROM clause

The `FROM` clause specifies where the data for the query comes from. This can be:

* `[ [ { instance_name }. ] dbo. ] { table_name } [ [ AS ] { alias_name } ]`  - the logical name of a Dataverse table.
  If `instance_name` is not specified, it will be loaded from the main instance SQL 4 CDS is connected to. In XrmToolBox, the instance name
  is the name of the connection shown in the Object Explorer pane. If this includes spaces or other special characters the
  name must be enclosed in square brackets, e.g. `[My Dev Instance].dbo.account`. If an alias name is given, this table
  must be referred to using that name in any other expressions. Otherwise it can be referred to using the main table name.
* `[ { instance_name }. ] metadata. { table_name } [ [ AS ] { alias_name } ]` - a metadata table. This can be one of:
  * `entity`
  * `attribute`
  * `relationship_1_n`
  * `relationship_n_1`
  * `relationship_n_n`
  * `globaloptionset`
  If an alias name is given, this table must be referred to using that name in any other expressions. Otherwise it can be referred
  to using the main table name.
* `{ table_source } [ LEFT OUTER | RIGHT OUTER | FULL OUTER | INNER ] JOIN { table_source } ON { join_condition }` - joins the results
  of two other data sources together using a condition.
* `{ table_source } CROSS JOIN { table_source }` - joins the results of two other data sources as a full cross product.
* `{ table_source } [ CROSS | OUTER ] APPLY { table_source } - evaluates a subquery from the second table source in context of each row
  from the first table source
* `( { select_query } ) [ AS ] { alias_name }` - evaluates another `SELECT` query and exposes the results using the specified alias name
  for use in this query
* `( VALUES { ( { value_expression } [ ,...n ] ) } [ ,...n ] ) [ AS ] { alias_name } ( { column_name } [ ,...n ] )` - uses a fixed set
  of values with the specified alias and column names.
* `{ table_source } [ ,...n ]` - equivalent to the `CROSS JOIN` of all the specified data sources