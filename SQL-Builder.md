**Sqlist.NET** provides a powerful and flexible Fluent API for building SQL queries in **.NET**. This API allows you to construct SQL statements programmatically using **C#** methods, ensuring type safety and reducing the risk of SQL injection attacks. The API revolves around the `ISqlBuilderFactory` and `ISqlBuilder` interfaces.

### ISqlBuilderFactory
The `ISqlBuilderFactory` interface is used to create instances of `ISqlBuilder`. You typically inject this interface into your classes using dependency injection.

## ISqlBuilder
The ISqlBuilder interface provides methods for constructing various parts of SQL statements. Here's a brief overview of some of the key methods available:

### Core Properties

- `Encloser Encloser { get; set; }`
- `string? TableName { get; set; }`

### Core Methods

1. **Setting Fields and Values**
   - `void RegisterFields(string field, bool reformat = true)`
   - `void RegisterFields(string[] fields)`
   - `void RegisterValues(object[] row)`
   - `void RegisterValues(object[][] rows)`
   - `void RegisterPairFields(string[] fields)`
   - `void RegisterPairFields((string, string) pair)`
   - `void RegisterPairFields(Dictionary<string, string> pairs)`
   - `void RegisterReturningFields(params string[] fields)`

2. **Joins**
   - `void InnerJoin(string table, string? condition = null)`
   - `void InnerJoin(string table, Action<IConditionalClause> condition)`
   - `void InnerJoin(string alias, string condition, Action<ISqlBuilder> configureSql)`
   - `void LeftJoin(string table, string? condition = null)`
   - `void LeftJoin(string table, Action<IConditionalClause> condition)`
   - `void LeftJoin(string alias, string condition, Action<ISqlBuilder> configureSql)`
   - `void RightJoin(string table, string? condition = null)`
   - `void RightJoin(string table, Action<IConditionalClause> condition)`
   - `void RightJoin(string alias, string condition, Action<ISqlBuilder> configureSql)`
   - `void FullJoin(string table, string? condition = null)`
   - `void FullJoin(string alias, string condition, Action<ISqlBuilder> configureSql)`
   - `void Join(string stmt)`
   - `void Join(string type, string entity, string? condition = null)`
   - `void Join(string type, string entity, Action<IConditionalClause> condition)`
   - `void Join(string type, string alias, string condition, Action<ISqlBuilder> configureSql)`

3. **Conditional Clauses**
   - `void Where(Action<IConditionalClause> condition)`
   - `void Where(string condition)`
   - `void WhereNotExists(Action<ISqlBuilder> sql)`
   - `void WhereNotExists(string stmt)`
   - `void AppendAnd(string condition)`
   - `void AppendAndNot(string condition)`
   - `void AppendCondition(string condition)`
   - `void AppendOr(string condition)`
   - `void AppendOrNot(string condition)`

4. **Grouping and Ordering**
   - `void GroupBy(string field)`
   - `void GroupBy(string[] fields)`
   - `void Having(string condition)`
   - `void OrderBy(string field)`
   - `void OrderBy(string[] fields)`
   - `void Limit(string value)`
   - `void Offset(string value)`

5. **Bulk Operations**
   - `void RegisterBulkValues(int cols, int rows, int gapSize = 0, Action<int, string[]>? configure = null)`

6. **Set Operations**
   - `void RegisterExceptQuery(Func<ISqlBuilder, string> query, bool all = false)`
   - `void RegisterIntersectQuery(Func<ISqlBuilder, string> query, bool all = false)`
   - `void RegisterUnionDistinctQuery(Func<ISqlBuilder, string> query)`
   - `void RegisterUnionQuery(Func<ISqlBuilder, string> query, bool all = false)`

7. **Window Functions**
   - `void Window(string alias, string content)`

8. **CTEs (Common Table Expressions)**
   - `void With(string name, Func<ISqlBuilder, string> body)`
   - `void With(string name, string[] fields, Func<ISqlBuilder, string> body)`
   - `void RecursiveWith(string name, Func<ISqlBuilder, string> body)`
   - `void RecursiveWith(string name, string[] fields, Func<ISqlBuilder, string> body)`
   - `void WithData(string name, string[] fields, int rows)`
   - `void RegisterWith(string name, string[] fields, string body, bool recursive = false)`

9. **Conversion Methods**
    - `string Cast(string field, string type)`

10. **Clearing Methods**
    - `void Clear()`
    - `void ClearFields()`

11. **Result Generation**
    - `string ToBulkUpdate(string alias)`
    - `string ToDelete(bool cascade = false)`
    - `string ToInsert(Action<ISqlBuilder>? select = null)`
    - `string ToSelect()`
    - `string ToUpdate()`

12. **Source Table**
    - `void From(string entity)`

<br>

## Example Usage

* **Simple Select Statement**
```csharp
var sql = sqlBuilderFactory.Sql();

sql.TableName = "products";
sql.Where("category = 'Electronics'");
sql.OrderBy("name");

var statement = sql.ToSelect();
var products = await db.RetrieveAsync<Product>(statement);
```

* **Insert Statement with Values**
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

* **Update Statement**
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

* **Delete Statement**
```csharp
var sql = sqlBuilderFactory.Sql("customers");
sql.Where("last_name = @LastName");

var statement = sql.ToDelete();
await db.ExecuteAsync(statement, new { LastName = "Doe" });
```

* **Select Statement with Join**
```csharp
var sql = sqlBuilderFactory.Sql("orders");

sql.RegisterFields(["orders.id", "customers.name"]);
sql.InnerJoin("customers", "orders.customer_id = customers.id");
sql.Where("order_date >= @Date");

var statement = sql.ToSelect();
await db.ExecuteAsync(statement, new { Date = "2023-01-01" });
```

* **Select Statement with Schema and Table**
```csharp
var sql = sqlBuilderFactory.Sql("sales", "orders");

sql.RegisterFields(["id", "order_date", "total_amount"]);
sql.Where("customer_id = @Id");

var statement = sql.ToSelect();
var orders = await db.RetrieveAsync<Order>(statement, new { Id = 12345 });
```

* **Select Statement with Complex Conditions**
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

## Advanced Use Cases
### CTEs (Common Table Expressions)
Here are some examples demonstrating advanced use cases with CTEs and more complex SQL operations using **Sqlist.NET**.

* **Fetching Hierarchical Data with Recursive CTE**
```csharp
public class Department
{
    public int Id { get; set; }
    public int ParentId { get; set; }
    public string Name { get; set; }
}
```
```csharp
var sql = Db.Sql("DepartmentHierarchy");

sql.RecursiveWith("DepartmentHierarchy", new[] { "Id", "ParentId", "Name" }, sub =>
{
    sub.TableName = "Departments";
    sub.RegisterFields("Id", "ParentId", "Name");
    sub.Where("ParentId = 0 AND @departmentId = 0");
    sub.AppendOr("Id = @departmentId");

    sub.RegisterUnionAllQuery(qry =>
    {
        qry.TableName = "Departments";
        qry.RegisterFields("Id", "ParentId", "Name");
        qry.InnerJoin("DepartmentHierarchy", "DepartmentHierarchy.Id = Departments.ParentId");
        return qry.ToSelect();
    });

    return sub.ToSelect();
});

sql.RegisterFields("Id", "ParentId", "Name");
var stmt = sql.ToSelect();

return await Db.Query().RetrieveAsync<Department>(stmt, new { departmentId });
```
* **Combining Multiple CTEs for Complex Query**
```csharp
public class ComplexResult
{
    public string Field1 { get; set; }
    public string FieldA { get; set; }
}
```
```csharp
var sql = Db.Sql("ComplexResult");

sql.With("FirstCTE", sub =>
{
    sub.TableName = "Table1";
    sub.RegisterFields("Field1", "Field2");
    sub.Where("Condition1 = @param1");
    return sub.ToSelect();
});

sql.With("SecondCTE", sub =>
{
    sub.TableName = "Table2";
    sub.RegisterFields("FieldA", "FieldB");
    sub.Where("Condition2 = @param2");
    return sub.ToSelect();
});

sql.RegisterFields("FirstCTE.Field1", "SecondCTE.FieldA");
sql.InnerJoin("SecondCTE", "FirstCTE.Field2 = SecondCTE.FieldB");

var stmt = sql.ToSelect();
return await Db.Query().RetrieveAsync<ComplexResult>(stmt, new { param1, param2 });
```

## Summary

The `ISqlBuilder` interface provides a comprehensive set of methods to construct SQL queries dynamically. By utilizing these methods, developers can build complex queries with conditions, joins, grouping, and ordering, among other features, in a programmatic and type-safe manner.