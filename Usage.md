## Database Interaction Strategies
In Sqlist.NET, data access methods are encapsulated within the `IQueryStore` interface, which provides a robust set of functionalities for interacting with your database. These methods allow for a variety of operations, from executing raw SQL queries to retrieving and mapping data to objects.

Each method in `IQueryStore` offers both synchronous and asynchronous variants, enabling you to choose the approach that best fits your application's performance and responsiveness requirements. Whether you need to execute a command, retrieve data, or work with JSON, these methods cover a wide range of database interaction needs.

Below is a detailed guide to using these methods, highlighting their usage scenarios and providing example code snippets for each.

### Choosing Between IDbContext and DbQuery

**Sqlist.NET** provides two standard implementations of `IQueryStore`; these are `IDbContext` and `DbQuery`. In database interaction scenarios, the choice between using `IDbContext` and `DbQuery` revolves around how connections are managed and reused:

- **IDbContext**: This implementation encapsulates a pattern where each database command (`DbCommand`) manages its own `DbConnection`. This approach ensures that each command execution is isolated, utilizing a fresh connection instance. It's beneficial in scenarios where operations require independent transactional boundaries or when there's a need to avoid sharing states across different commands.

- **DbQuery**: Contrarily, DbQuery optimizes resource usage by reusing a single `DbConnection` instance throughout sequential operations. This design allows multiple commands to share the same connection, enabling efficient management of resources and potentially promoting a cohesive transactional context across related operations. It's advantageous in scenarios where maintaining state or sharing context across multiple database commands is necessary.<br><br>

Once you've injected the `IDbContext` into your class, you're ready to start executing your commands with either approach, since `IDbContext` is also the standard `DbQuery` provider. To follow the second approach, all you need to do is the following:
```csharp
var query = db.Query();

await db.ExecuteAsync("<SQL>"); // Utilizes a fresh connection.
await query.ExecuteAsync("<SQL>"); // Uses a shared connection.
```
<br>

## Parameters
#### Shared parameters
- **sql `string`:** The SQL statement to run against the data source. (**required**)
- **prms `object?`:** The parameters associated with the given statement. (Default: `null`)<br>
The query parameters can be one of the following types:
  - Anonymous Type
  - `IDictionary<string, object>`
  - `BulkParameters`: See [Bulk Operations](https://github.com/Primyer/Sqlist.NET/wiki/Usage/) for more information.
- **timeout `int?`:** The wait time before terminating the attempt to execute a command and generating an error. (Default: `null`)
- **type `CommandType?`:** The type that indicates how the SQL statement is interpreted. (Default: `null`)
- **cancellationToken `CancellationToken`:** The token to monitor for cancellation request. (Default: `default`)

#### Sequence data alteration
- **altr `Action<T>?`**: The generic type parameter `T` is the same as the one assigned to the method. This parameter allows modifying the generated models within the mapping process. (Default: `null`)
<br>

## Methods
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