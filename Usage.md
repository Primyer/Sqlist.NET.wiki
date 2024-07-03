# Database Interaction Strategies:
### Choosing Between IDbContext and DbQuery

**Sqlist.NET** provides two points of command execution, `IDbContext` and `DbQuery`. In database interaction scenarios, the choice between using `IDbContext` and `DbQuery` revolves around how connections are managed and reused:

- **IDbContext**: This implementation encapsulates a pattern where each database command (`DbCommand`) manages its own `DbConnection`. This approach ensures that each command execution is isolated, utilizing a fresh connection instance. It's beneficial in scenarios where operations require independent transactional boundaries or when there's a need to avoid sharing state across different commands.

- **DbQuery**: Contrarily, DbQuery optimizes resource usage by reusing a single `DbConnection` instance throughout sequential operations. This design allows multiple commands to share the same connection, enabling efficient management of resources and potentially promoting a cohesive transactional context across related operations. It's advantageous in scenarios where maintaining state or sharing context across multiple database commands is necessary.


Once you've injected the `IDbContext` into your class, you're ready to start executing your commands with either approach, since `IDbContext` is also the standard `DbQuery` provider. To follow the second approach, all you need to do is the following:
```csharp
var query = db.Query();

await db.ExecuteAsync("<SQL>"); // Utilizes a fresh connection.
await query.ExecuteAsync("<SQL>"); // Uses a shared connection.
```
<br>

# Data Access Methods

- **ExecuteReader / ExecuteReaderAsync**<br>
Executes a SQL query that returns a data reader for iterating through result sets.

```csharp
var sql = "SELECT id, name FROM users WHERE role = 'Admin'";

using (var reader = await db.Query().ExecuteReaderAsync(sql))
{
    while (await reader.ReadAsync())
    {
        var id = reader.GetInt32(0);
        var name = reader.GetString(1);

        // Other logic here
    }
}
```
<br>

- **Execute / ExecuteAsync**<br>
Executes non-query SQL statements against the database.

```csharp
var name = "Mohammed";
var sql = "UPDATE users SET name = @name";

await db.Query().ExecuteAsync(sql, new { name });
```
<br>

- **ExecuteScalar / ExecuteScalarAsync**<br>
Executes a SQL query that returns a single value.

```csharp
var sql = "SELECT name FROM user WHERE id = @id";
var obj = await db.Query().ExecuteScalarAsync(sql, new { id = 1 });
```
<br>

- **Retrieve / RetrieveAsync**<br>
Retrieves a sequence of data from the database.<br>
Here's where the object mapping starts.

```csharp
using System.ComponentModel.DataAnnotations.Schema;

public class User
{
    [Column("id")]
    public int Id { get; set; }

    [Column("name")]
    public string? Name { get; set; }
}
```
```csharp
var sql = "SELECT id, name FROM users";

IEnumerable<User> users = await db.Query().RetrieveAsync<User>(sql);
```
<br>

- **FirstOrDefault / FirstOrDefaultAsync**<br>
Retrieves the first element of a result set or default value if no result is found.

```csharp
var sql = "SELECT id, name FROM users WHERE id = @id";

User user = await db.Query().FirstOrDefaultAsync(sql, new { id = 1 });
```
<br>

- **SingleOrDefault / SingleOrDefaultAsync**<br>
Retrieves a single element from a result set or default value if no result is found.

```csharp
var sql = "SELECT id, name FROM users WHERE id = @id";

User user = await db.Query().SingleOrDefaultAsync(sql, new { id = 1 });
```
<br>

- **RetrieveJson / RetrieveJsonAsync**<br>
Retrieves a sequence of JSON data from the database and serialization the result accordingly.

```csharp
var sql = "SELECT json_build_object('Id', id, 'Name', name) FROM users";

IEnumerable<User> user = await db.Query().RetrieveJsonAsync<User>(sql);
```
<br>

- **Json / JsonAsync**<br>
Retrieves and serializes the first element of a result set or default value if no result is found.

```csharp
var sql = "SELECT json_build_object('Id', id, 'Name', name) FROM users";

User user = await db.Query().JsonAsync<User>(sql);
```