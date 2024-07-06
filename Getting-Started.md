### Prerequisites

- .NET SDK (version 8.0 or later)
- PostgreSQL (if using the PostgreSQL integration)

### Installation

1. Add the core package:
You can install the latest version of the **Sqlist.NET** packages from [NuGet][nuget], or using the following command with the .NET CLI:
```
dotnet add package Sqlist.NET
```

Or run the following command to install the **Sqlist.NET** NuGet package in the Package Manager Console:
```
PM> Install-Package Sqlist.NET
```

2. Add the provider-specific package:
Install the packages by following the same approach as explained above.
```
dotnet add package Sqlist.NET.PostgreSQL
```

### Quick Start Guide

1. Configure the Connection:

```csharp
using Sqlist.NET.Extensions;

var builder = WebApplication.CreateBuilder(args);

builder.Services
       .AddSqlist()
       .ForPostgreSQL(options =>
       {
           options.SetConnectionString(builder.Configuration.GetConnectionString("Default"));
       });
```

2. Define the connection string in your `appsettings.json` or any supported configuration source.
```json
{
    "ConnectionStrings": {
        "Default": "<CONNECTION_STRING>"
    }
}
```

3. Define an Entity:

```csharp
using System.ComponentModel.DataAnnotations.Schema;

public class User
{
    [Column("id")]
    public int Id { get; set; }

    [Column("name")]
    public string Name { get; set; }
}
```
4. Define the `IDBContext` in the constructor of your data access class:

```csharp
public class DbManager(IDbContext db)
{
    ...
}
```

5. Perform a select operation:

```csharp
public Task<User?> SelectUserAsync(string email, CancellationToken cancellationToken)
{
    var sql = "SELECT id, name FROM users where role = @email";
    return db.FirstOrDefaultAsync<User>(sql, new { email }, cancellationToken: cancellationToken);
}
```

[nuget]: https://www.nuget.org/packages/Sqlist.NET/