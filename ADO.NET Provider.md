The ]MarkMpn.Sql4Cds.Engine NuGet package](https://www.nuget.org/packages/MarkMpn.Sql4Cds.Engine) allows you to include SQL 4 CDS
functionality in your own .NET applications. This is exposed using an ADO.NET provider which you can access using the
`Sql4CdsConnection` class.

## Connection String

You can create a connection using a
[standard XRM connection string](https://docs.microsoft.com/en-us/power-apps/developer/data-platform/xrm-tooling/use-connection-strings-xrm-tooling-connect?WT.mc_id=DX-MVP-5004203):

```csharp
using (var con = new Sql4CdsConnection("AuthType=ClientSecret;url=https://contosotest.crm.dynamics.com;ClientId={AppId};ClientSecret={ClientSecret}"))
using (var cmd = con.CreateCommand())
{
	cmd.CommandText = "SELECT name FROM account";

	using (var reader = cmd.ExecuteReader())
	{
		// ...
	}
}
```

## IOrganizationService

If you already have an `IOrganizationService` instance you can use that instead:

```csharp
using (var con = new Sql4CdsConnection(svc))
// ...
```

When you restore the package using .NET Framework, it will expect an `IOrganizationService` from the `Microsoft.CrmSdk.XrmTooling.CoreAssembly`
package. If you use .NET Core it will use the `Microsoft.PowerPlatform.Dataverse.Client` version instead.

## Multiple Connections

To execute a query that spans multiple instances, pass each one to the connection constructor:

```csharp
using (var con = new Sql4CdsConnection(svc1, svc2))
// ...
```

Queries will use the first instance (`svc1` in this example) by default. Other instances can be referenced by the unique name of the organization.

## Parameters

Parameters can be added to the query as:

```csharp
using (var con = new Sql4CdsConnection(connectionString))
using (var cmd = con.CreateCommand())
{
	cmd.CommandText = "INSERT INTO account (name) VALUES (@name)";

	var nameParam = cmd.CreateParameter();
	nameParam.Name = "@name";
	nameParam.Value =  "My New Account";
	cmd.Parameters.Add(nameParam);

	// Add the new account
	cmd.ExecuteNonQuery();
}
```