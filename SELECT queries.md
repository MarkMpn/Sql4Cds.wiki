The supported syntax for SELECT queries is based on the [T-SQL](https://docs.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql?view=sql-server-ver15)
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
	[ OPTION ( { query_hint } [ ,...n ] ) ]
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
* `[ [ { instance_name }. ] dbo. ] { function_name } ( [ parameter [ ,...n ] ] )` - a call to a Dataverse message using Table Valued Function
  syntax. If `instance_name` is not specified the message will be executed in the main instance SQL 4 CDS is connected to. Values for any
  parameters for the function must be included within the parentheses.
* `{ table_source } [ LEFT OUTER | RIGHT OUTER | FULL OUTER | INNER ] JOIN { table_source } ON { join_condition }` - joins the results
  of two other data sources together using a condition.
* `{ table_source } CROSS JOIN { table_source }` - joins the results of two other data sources as a full cross product.
* `{ table_source } [ CROSS | OUTER ] APPLY { table_source }` - evaluates a subquery from the second table source in context of each row
  from the first table source
* `( { select_query } ) [ AS ] { alias_name }` - evaluates another `SELECT` query and exposes the results using the specified alias name
  for use in this query
* `( VALUES { ( { value_expression } [ ,...n ] ) } [ ,...n ] ) [ AS ] { alias_name } ( { column_name } [ ,...n ] )` - uses a fixed set
  of values with the specified alias and column names.
* `{ table_source } [ ,...n ]` - equivalent to the `CROSS JOIN` of all the specified data sources

### Examples

#### Single table

```sql
SELECT name
FROM account
```

#### Aliased table

```sql
SELECT a.name
FROM account AS a
```

#### Joined tables

```sql
SELECT a.name, c.fullname
FROM account AS a
	 INNER JOIN contact AS c
	 ON a.accountid = c.parentcustomerid
```

#### Cross-instance joins

```sql
SELECT dev.name, uat.name
FROM [Dev Instance].dbo.account AS dev
	 INNER JOIN [UAT Instance].dbo.account AS uat
	 ON dev.accountid = uat.accountid
AND dev.name <> uat.name
```

#### Apply

```sql
SELECT a.name, latest_contact.fullname
FROM account AS a
	 OUTER APPLY (
		  SELECT TOP 1 fullname
		  FROM contact
		  WHERE parentcustomerid = a.accountid
		  ORDER BY createdon DESC
	 ) AS latest_contact
```

#### Query derived table

```sql
SELECT a.name, u.fullname
FROM account AS a
	 INNER JOIN (
		SELECT systemuserid, fullname
		FROM systemuser
		WHERE isdisabled = 0
	 ) AS u
	 ON a.ownerid = u.systemuserid
```

#### Inline table

```sql
SELECT a.industrycode, COALESCE(a.industrycodename, oldcodes.name)
FROM account AS a
	LEFT OUTER JOIN (VALUES (100, 'Old industry name')) AS oldcodes (code, name)
	ON a.industrycode = oldcodes.code
```

#### Table valued function

```sql
SELECT * FROM WhoAmI()
```

#### Table valued function with parameters

```sql
SELECT *
FROM RetrieveRecordChangeHistory(CREATELOOKUP('account', '3cd7989a-7c51-4fb8-bb87-4f4f466a3e12'))
```

#### Using Outer Apply to execute function for multiple records

```sql
SELECT contact.contactid,
       audit.createdon,
       JSON_VALUE(audit.oldvalues, '$.firstname'),
       JSON_VALUE(audit.newvalues, '$.firstname')
FROM   contact CROSS APPLY (SELECT *
                            FROM   RetrieveRecordChangeHistory(contact.contactid)) AS audit
WHERE  contact.contactid = '3cd7989a-7c51-4fb8-bb87-4f4f466a3e12'
       AND JSON_PATH_EXISTS(audit.newvalues, '$.firstname') = 1
```