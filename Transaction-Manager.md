Effective transaction management is crucial for ensuring data integrity and consistency in your application. **Sqlist.NET** provides two primary ways to manage transactions: through the `IDbContext` and the `TransactionManager`. This section will guide you through using both approaches with dependency injection.

## Using IDbContext
The `IDbContext` interface provides direct methods for managing database transactions. This is ideal for scenarios where you need fine-grained control over the transaction lifecycle.

### Starting a Transaction
To begin a transaction, inject the `IDbContext` into your service or controller and call the `BeginTransaction` or `BeginTransactionAsync` method.

```csharp
public class YourService
{
    private readonly IDbContext _context;

    public YourService(IDbContext context)
    {
        _context = context;
    }

    public void PerformTransaction()
    {
        _context.BeginTransaction();
        // Perform your operations
        _context.CommitTransaction();
    }

    public async Task PerformTransactionAsync()
    {
        await _context.BeginTransactionAsync();
        // Perform your operations
        await _context.CommitTransactionAsync();
    }
}
```

### Rolling Back a Transaction
If you need to roll back the transaction, use the `RollbackTransaction` or `RollbackTransactionAsync` method.

```csharp
public void PerformTransactionWithRollback()
{
    _context.BeginTransaction();
    try
    {
        // Perform your operations
        _context.CommitTransaction();
    }
    catch
    {
        _context.RollbackTransaction();
        throw;
    }
}

public async Task PerformTransactionWithRollbackAsync()
{
    await _context.BeginTransactionAsync();
    try
    {
        // Perform your operations
        await _context.CommitTransactionAsync();
    }
    catch
    {
        await _context.RollbackTransactionAsync();
        throw;
    }
}
```

## Using TransactionManager
The `TransactionManager` class offers a high-level abstraction for transaction management. It internally uses the `IDbContext` to manage transactions, providing a more streamlined API.

### Starting a Transaction
Inject the `TransactionManager` into your service or controller and call the `Begin` or `BeginAsync` method.

```csharp
public class YourService
{
    private readonly TransactionManager _transactionManager;

    public YourService(TransactionManager transactionManager)
    {
        _transactionManager = transactionManager;
    }

    public void PerformTransaction()
    {
        _transactionManager.Begin();
        // Perform your operations
        _transactionManager.Commit();
    }

    public async Task PerformTransactionAsync()
    {
        await _transactionManager.BeginAsync();
        // Perform your operations
        await _transactionManager.CommitAsync();
    }
}
```

### Rolling Back a Transaction
If you need to roll back the transaction, use the `Rollback` or `RollbackAsync` method.

```csharp
public void PerformTransactionWithRollback()
{
    _transactionManager.Begin();
    try
    {
        // Perform your operations
        _transactionManager.Commit();
    }
    catch
    {
        _transactionManager.Rollback();
        throw;
    }
}

public async Task PerformTransactionWithRollbackAsync()
{
    await _transactionManager.BeginAsync();
    try
    {
        // Perform your operations
        await _transactionManager.CommitAsync();
    }
    catch
    {
        await _transactionManager.RollbackAsync();
        throw;
    }
}
```

## Choosing Between IDbContext and TransactionManager
Both `IDbContext` and `TransactionManager` provide robust transaction management capabilities. Here’s a quick comparison to help you decide which to use:

- **IDbContext:** Offers direct control over transactions. Use this when you need explicit transaction boundaries and detailed transaction management.
- **TransactionManager:** Provides a simplified API for managing transactions. Use this for streamlined transaction management, leveraging the underlying IDbContext.

By following these guidelines, you can effectively manage transactions in your application using **Sqlist.NET**, ensuring data integrity and consistency across your database operations.