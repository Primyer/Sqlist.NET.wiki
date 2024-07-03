The `ISqlBuilder` interface in the Sqlist.NET library is designed to facilitate the construction and execution of SQL queries in a flexible and programmatic way. Below is a guide on how to use its various methods to build SQL queries.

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

### Creating a User
```csharp
var sql = Db.Sql(Users);

sql.RegisterFields(new[] { "Name", "Nickname", "Email", "EmailConfirmed", "DialCode", "PhoneNumber", "PhoneConfirmed", "Password", "Level" });
sql.RegisterValues(new[] { "@Name", "@Nickname", "@Email", "@EmailConfirmed", "@DialCode", "@PhoneNumber", "@PhoneConfirmed", "@Password", "@Level" });
sql.RegisterReturningFields();

var stmt = sql.ToInsert();
return Db.Query().FirstOrDefaultAsync<UserBase>(stmt, new
{
    user.Name,
    user.Nickname,
    Email = user.Email?.Trim().ToLower(),
    user.EmailConfirmed,
    user.DialCode,
    user.PhoneNumber,
    user.PhoneConfirmed,
    user.Password,
    user.Level
});
```

### Finding a User by ID
```csharp
var sql = Db.Sql(Users);
sql.Where($"`Id` = @id");

var stmt = sql.ToSelect();
return Db.Query().SingleOrDefaultAsync<UserBase>(stmt, new { id });
```

### Updating a User's Email Confirmation Status
```csharp
var sql = Db.Sql(Users);
sql.RegisterPairFields(("EmailConfirmed", "@verified"));
sql.Where($"`Id` = @usrId");

var stmt = sql.ToUpdate();
return Db.Query().ExecuteAsync(stmt, new { usrId, verified });
```

### Joining Tables and Using CTEs
```csharp
var sql = Db.Sql("RoleCTE");
sql.With("RoleCTE", sub =>
{
    sub.TableName = Roles;
    sub.RegisterFields("UserId", "array_agg(`Code`) as `Roles`");
    sub.InnerJoin(UsrRoles, "`RoleId` = `Id`");
    sub.Where("`Level` = @level");
    sub.GroupBy("UserId");

    return sub.ToSelect();
});

sql.RegisterFields("Users.*");
sql.InnerJoin(Users, "`UserId` = `Id`");
sql.Where("`Roles` @> @roles");

var stmt = sql.ToSelect();
return Db.Query().RetrieveAsync<UserBase>(stmt, new { level, roles });
```

## Summary

The `ISqlBuilder` interface provides a comprehensive set of methods to construct SQL queries dynamically. By utilizing these methods, developers can build complex queries with conditions, joins, grouping, and ordering, among other features, in a programmatic and type-safe manner.