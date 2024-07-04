**Sqlist.NET** provides a powerful and flexible Fluent API for building SQL queries in **.NET**. This API allows you to construct SQL statements programmatically using **C#** methods, ensuring type safety and reducing the risk of SQL injection attacks. The API revolves around the `ISqlBuilderFactory` and `ISqlBuilder` interfaces.

### ISqlBuilderFactory
The `ISqlBuilderFactory` interface is used to create instances of `ISqlBuilder`. You typically inject this interface into your classes using dependency injection.

## ISqlBuilder
The ISqlBuilder interface provides methods for constructing various parts of SQL statements. Here's a brief overview of some of the key methods available:

### Core Properties

- `Encloser Encloser { get; set; }`
- `string? TableName { get; set; }`

### Core Methods

1. **Appending Conditions**
   - `AppendAnd(string condition)`
   - `AppendAndNot(string condition)`
   - `AppendCondition(string condition)`
   - `AppendOr(string condition)`
   - `AppendOrNot(string condition)`

2. **Setting Fields and Values**
   - `RegisterFields(string field, bool reformat = true)`
   - `RegisterFields(string[] fields)`
   - `RegisterValues(object[] row)`
   - `RegisterValues(object[][] rows)`
   - `RegisterPairFields(string[] fields)`
   - `RegisterPairFields((string, string) pair)`
   - `RegisterPairFields(Dictionary<string, string> pairs)`

3. **Joins**
   - `InnerJoin(string table, string? condition = null)`
   - `InnerJoin(string table, Action<IConditionalClause> condition)`
   - `LeftJoin(string table, string? condition = null)`
   - `LeftJoin(string table, Action<IConditionalClause> condition)`
   - `RightJoin(string table, string? condition = null)`
   - `RightJoin(string table, Action<IConditionalClause> condition)`
   - `FullJoin(string table, string? condition = null)`
   - `FullJoin(string alias, string condition, Action<ISqlBuilder> configureSql)`
   - `Join(string stmt)`
   - `Join(string type, string entity, string? condition = null)`
   - `Join(string type, string entity, Action<IConditionalClause> condition)`
   - `Join(string type, string alias, string condition, Action<ISqlBuilder> configureSql)`

4. **Conditional Clauses**
   - `Where(Action<IConditionalClause> condition)`
   - `Where(string condition)`
   - `WhereNotExists(Action<ISqlBuilder> sql)`
   - `WhereNotExists(string stmt)`

5. **Grouping and Ordering**
   - `GroupBy(string field)`
   - `GroupBy(string[] fields)`
   - `Having(string condition)`
   - `OrderBy(string field)`
   - `OrderBy(string[] fields)`
   - `Limit(string value)`
   - `Offset(string value)`

6. **Bulk Operations**
   - `RegisterBulkValues(int cols, int rows, int gapSize = 0, Action<int, string[]>? configure = null)`

7. **Set Operations**
   - `RegisterExceptQuery(Func<ISqlBuilder, string> query, bool all = false)`
   - `RegisterIntersectQuery(Func<ISqlBuilder, string> query, bool all = false)`
   - `RegisterUnionDistinctQuery(Func<ISqlBuilder, string> query)`
   - `RegisterUnionQuery(Func<ISqlBuilder, string> query, bool all = false)`

8. **Window Functions**
   - `Window(string alias, string content)`

9. **CTEs (Common Table Expressions)**
   - `With(string name, Func<ISqlBuilder, string> body)`
   - `With(string name, string[] fields, Func<ISqlBuilder, string> body)`
   - `RecursiveWith(string name, Func<ISqlBuilder, string> body)`
   - `RecursiveWith(string name, string[] fields, Func<ISqlBuilder, string> body)`
   - `WithData(string name, string[] fields, int rows)`
   - `RegisterWith(string name, string[] fields, string body, bool recursive = false)`

10. **Conversion Methods**
    - `Cast(string field, string type)`
    
11. **Clearing Methods**
    - `Clear()`
    - `ClearFields()`

12. **Result Generation**
    - `string ToBulkUpdate(string alias)`
    - `string ToDelete(bool cascade = false)`
    - `string ToInsert(Action<ISqlBuilder>? select = null)`
    - `string ToSelect()`
    - `string ToUpdate()`

## Example Usage

#### Simple Select Statement
```csharp
var sql = sqlBuilderFactory.Sql();

sql.TableName = "products";
sql.Where("category = 'Electronics'");
sql.OrderBy("name");

var statement = sql.ToSelect();
var products = await db.RetrieveAsync<Product>(statement);
```

#### Insert Statement with Values
```csharp
var sql = sqlBuilderFactory.Sql("customers");
sql.RegisterFields(new[] { "first_name", "last_name", "email" });
sql.RegisterValues(new[] { "@FirstName", "@LastName", "@Email" });

var statement = sql.ToInsert();
await db.ExecuteAsync(statement, new
{
    FirstName = "John",
    LastName = "Doe",
    Email = "john.doe@example.com"
});
```

#### Update Statement
```csharp
var sql = sqlBuilderFactory.Sql("customers");
sql.RegisterPairFields(["first_name", "last_name", "email"]);

var statement = sql.ToUpdate();
await db.ExecuteAsync(statement, new
{
    first_name = "John",
    last_name = "Doe",
    email = "john.doe@example.com"
});
```

#### Delete Statement
```csharp
var sql = sqlBuilderFactory.Sql("customers");
sql.Where("last_name = @LastName");

var statement = sql.ToDelete();
await db.ExecuteAsync(statement, new { LastName = "Doe" });
```

#### Select Statement with Join
```csharp
var sql = sqlBuilderFactory.Sql("orders");

sql.RegisterFields(["orders.id", "customers.name"]);
sql.InnerJoin("customers", "orders.customer_id = customers.id");
sql.Where("order_date >= @Date");

var statement = sql.ToSelect();
await db.ExecuteAsync(statement, new { Date = "2023-01-01" });
```

#### Select Statement with Schema and Table
```csharp
var sql = sqlBuilderFactory.Sql("sales", "orders");

sql.RegisterFields(["id", "order_date", "total_amount"]);
sql.Where("customer_id = @Id");

var statement = sql.ToSelect();
var orders = await db.RetrieveAsync<Order>(statement, new { Id = 12345 });
```

#### Select Statement with Complex Conditions
```csharp
var sql = sqlBuilderFactory.Sql("employees");

sql.RegisterFields(["first_name", "last_name", "department"]);
sql.Where("department = @Department");
sql.AppendAnd("status = @Status");
sql.AppendOr("hire_date > @Date");

var statement = sql.ToSelect();
var employees = await db.RetrieveAsync<Employee>(statement, new
{
    Department = "IT",
    Status = "Active",
    Date = "2022-01-01"
});
```

## Summary

The `ISqlBuilder` interface provides a comprehensive set of methods to construct SQL queries dynamically. By utilizing these methods, developers can build complex queries with conditions, joins, grouping, and ordering, among other features, in a programmatic and type-safe manner.