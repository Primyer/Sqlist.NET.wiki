In **Sqlist.NET**, object mapping refers to the process of converting query results from the database into CLI type objects. To take full advantage of the ORM's capabilities, it’s essential to properly define your model classes. This section outlines the best practices for defining model classes to ensure efficient and accurate data deserialization.

## Defining Model Classes
### Basic Properties
For basic property types (e.g., integers, strings), simply define the properties in your model class. **Sqlist.NET** will automatically map these properties to the corresponding database columns.

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

### JSON Fields
To map properties that store JSON data in the database, use the `[Json]` attribute. This attribute tells **Sqlist.NET** to deserialize the JSON string from the database into the specified property type.

```csharp
public class User
{
    public int Id { get; set; }

    [Json]
    public Address HomeAddress { get; set; }
}

public class Address
{
    public string Street { get; set; }
    public string City { get; set; }
}
```

### Enumeration Fields
For properties that represent enumeration values, use the `[Enumeration]` attribute. This attribute allows **Sqlist.NET** to map enumeration values from the database into the specified enumeration type.

```csharp
public class User
{
    public int Id { get; set; }

    [Enumeration]
    public Gender Gender { get; set; }
}

public class Gender : Enumeration
{
    public static readonly Gender Male = new(1, "Male");
    public static readonly Gender Female = new(2, "Female");

    private Gender(int value, string displayName) : base(value, displayName) { }
}
```

### Ignoring Properties
If you have properties in your model class that should not be mapped to database columns, use the `[NotMapped]` attribute. This attribute tells **Sqlist.NET** to ignore the specified property during the mapping process.

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; }

    [NotMapped]
    public string ComputedValue => $"{Name} (ID: {Id})";
}
```

### Custom Column Names
If a property’s name does not match the corresponding database column name, use the `[Column]` attribute to specify the exact column name.

```csharp
public class User
{
    public int Id { get; set; }

    [Column("full_name")]
    public string Name { get; set; }
}
```

## Example Model Class
Combining all the attributes, here is an example of a comprehensive model class definition:

```csharp
public class User
{
    public int Id { get; set; }

    [Column("full_name")]
    public string Name { get; set; }

    [Json]
    public Address HomeAddress { get; set; }

    [Enumeration]
    public Gender Gender { get; set; }

    [NotMapped]
    public string DisplayName => $"{Name} ({Gender})";
}

public class Address
{
    public string Street { get; set; }
    public string City { get; set; }
}

public class Gender : Enumeration
{
    public static readonly Gender Male = new(1, "Male");
    public static readonly Gender Female = new(2, "Female");

    private Gender(int value, string displayName) : base(value, displayName) { }
}
```

## Best Practices
- **Use Attributes Judiciously:** Only use attributes where necessary to maintain clarity and reduce complexity.
- **Keep Models Clean:** Focus on properties that directly map to database columns or computed values. Avoid adding business logic to model classes.
- **Consistent Naming:** Ensure property names and column names (if specified) are consistent and descriptive.

By following these guidelines, developers can define model classes that efficiently leverage **Sqlist.NET**'s powerful object mapping capabilities, ensuring smooth and accurate data interactions.

