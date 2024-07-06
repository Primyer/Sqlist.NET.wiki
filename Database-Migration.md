This documentation will guide you through using `Sqlist.NET` for database migrations. We will cover creating and evolving a database schema through multiple versions, explain the philosophy behind manual migrations, and outline the setup for SQL scripts and service registration in .NET. Finally, we will provide instructions on using the `dotnet-sqlist` tool for executing migrations.

## Philosophy Behind Manual Migrations

Manual migrations in `Sqlist.NET` are designed to provide greater control and flexibility over the database schema changes. This approach allows developers to:

- **Precisely Define Schema Changes**: Each change is explicitly defined, ensuring there are no unintended modifications.
- **Maintain Consistent Documentation**: The migration history is clear and well-documented, making it easier to review and audit.
- **Handle Complex Scenarios**: Manual migrations can accommodate complex schema changes that automatic tools might struggle with.
- **Ensure Predictability**: By manually crafting migration scripts, developers can predict and manage the impact of changes more effectively.

## Roadmap Definition Rules

The roadmap definitions in `Sqlist.NET` provide a structured way to manage database schema changes. Here are the key components:

1. **Versioning**: Each roadmap file represents a specific version of the database schema.
2. **Guidelines**: These are YAML-based and include create, update, delete, and transfer operations.
3. **SQL Scripts**: SQL scripts are stored in the `Scripts` folder (default) and executed as part of the migration process.
4. **Embedded Resources**: Both roadmap files and SQL scripts should be included as embedded resources in your project to ensure they are accessible during migrations.

### YAML Properties and Options

- **version**: Defines the version of the migration phase.
- **title**: A brief title describing the phase.
- **description**: An optional detailed description of the phase.
- **guidelines**: Contains the instructions for schema changes.
  - **create**: Lists tables to be created and their columns.
  - **update**: Lists tables to be updated and specifies column changes.
  - **delete**: Lists tables or columns to be deleted.
  - **transfer**: Defines data transfers and includes an SQL script for data migration.

### Guidelines for Creating Tables
The definition for creating a table consists of a pair of a table name and a collection of columns. There are two ways of defining a column:
- **Column name-type name pairs:**
```yaml
guidelines:
  create:
    users:
      - id: int
```
- **Column name paired with an object of metadata options:**
```yaml
guidelines:
  create:
    users:
      - id:
        type: serial
        is_sequence: true
```
Here's the list of the available column metadata options:
- **type** `string`: Specifies the type of the column.
- **value** `any`: Specifies the default value for the column, which is used during data transfer for `null` values.
- **is_enum** `boolean`: Indicates whether the type specified is an **enum** type.
- **is_sequence** `boolean`: Indicates whether the column is sequential.
- **sequence_name** `string`; Sepcifies the name of the sequence.
- **inherits** `string`: Specifies the name of the inherited table in case the corresponding table inherits another one, to follow the related sequence.
<br>

Note that these migrations are executed in the same order, as they were defined in your roadmap. However, further on the way, when you have many versions, you might face a situation where you need to define a new table that an already existing one will start referencing. In such cases, you can use the `before` property to specify which table should the one you're defining be executed before, for example:
```yaml
version: 1.0
title: <YOUR_TITLE>
description: <YOUR_DESCRIPTION>

guidelines:
  create:
    users:
      - id: { type: serial, is_sequence: true }
      - name: varchar (64)
      - username: varhcar (128)
      - password: varchar (255)
```

```yaml
version: 2.0
title: <YOUR_TITLE>
description: <YOUR_DESCRIPTION>

guidelines:
  create:
    roles:
      before: users # The name of the anchor table

      # When you use table properties you have to define the columns within the "columns" property
      columns:
        - id: { type: serial, is_sequence: true }
        - name: varchar (64)

    # Add the new column to the "users" table, which depends on the above setup
    users:
      - role: int
```

### Guidelines for Updating Tables
Updating columns is quite similar to creating them, all you have to do is provide the pair of a column name and an object that includes the changed options. The options for this section are the same as the ones for the **create** guideline. The only difference here is that the column definitions are provided as a YAML dictionary instead of a list of pairs. Here's an example:
```yaml
guidelines:
  update:
    users:
      password:
        column_name: password_hash
        type: text
```
For the scenarios where you need to change the name of a table, you have to delete and redefine the table with the new name. Check the deletion guidelines below for more information.

### Guidelines for Deleting Tables
Deleting a table is rather simpler. All you need to do is to either define the table with any empty list, indicating that the whole table should be deleted, or define which particular columns should be deleted individually.
* Deleting a table
```yaml
guidelines:
  delete:
    users: []
```

* Deleting specific columns
```yaml
guidelines:
  delete:
    users: [role, created_at]
```

### Guidelines for Data Transfer
This section of the roadmap allows developers to handle complex data transfer scenarios, where a newly defined table or an updated version of an existing one requires a transformed version of specific data or any kind of scenarios that aren't supported by regular methods. Here, all you need to do is define a *name-type* dictionary for your transfer's target table; along with a custom SQL script that collects and/or transforms data to its expected shape and form, like in the example below:
```yaml
guidelines:
  transfer:
    users:
      columns:
        id: int
        name: varchar (64)
        created_at: timestamp without time zone

      script: |
        SELECT id, name, created_at
        FROM old_users
        WHERE <SOME_CONDITION>
```

## Example Roadmap Scenario

We'll demonstrate a simple scenario with three versions of the schema definitions. This scenario includes the creation of tables and adding relationships between them.

### Version 1: Initial Setup

**Schema Definition (V1)**
```yaml
version: "1.0.0"
title: Initial migration map.
description: The initial migration map defining the first version of the schema structure.

guidelines:
  create:
    users:
      - id: { type: bigserial, is_sequence: true }
      - username: varchar (50)
      - email: varchar (100)
      - password_hash: varchar (256)
```

**SQL Script: create_users_table.sql**
```sql
CREATE TABLE Users (
  id BIGSERIAL PRIMARY KEY,
  username VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL UNIQUE,
  password_hash VARCHAR(256) NOT NULL
);
```

### Version 2: Add Roles and User-Roles Relationship

**Schema Definition (V2)**
```yaml
version: "1.1.0"
title: Add roles and user-roles relationship.
description: Adding Roles and UserRoles tables to manage user roles.

guidelines:
  create:
    roles:
      - id: { type: bigserial, is_sequence: true }
      - name: varchar (50)
    user_roles:
      - user_id: bigint
      - role_id: bigint
```

**SQL Script: create_roles_table.sql**
```sql
CREATE TABLE Roles (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(50) NOT NULL UNIQUE
);
```

**SQL Script: create_user_roles_table.sql**
```sql
CREATE TABLE UserRoles (
  user_id BIGINT NOT NULL,
  role_id BIGINT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (role_id) REFERENCES roles(id)
);
```

### Version 3: Add CreatedAt Timestamp to Users

**Schema Definition (V3)**
```yaml
version: "1.2.0"
title: Add Created-At timestamp to Users.
description: Adding Created-At timestamp column to Users table.

guidelines:
  create:
    users:
      - created_at: { type: timestamp without time zone, default: "CURRENT_TIMESTAMP" }
```

**SQL Script: add_created_at_to_users.sql**
```sql
ALTER TABLE users
ADD COLUMN created_id TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
```

### SQL Scripts Setup

In `Sqlist.NET`, the SQL scripts for migrations are managed as `.sql` files within the `Scripts` folder. These scripts are executed as part of the migration process based on the defined roadmap.

For example, the script `create_users_table.sql` defined in Version 1 is responsible for creating the `Users` table. This separation helps maintain a clean and organized codebase, where SQL scripts are managed independently from the application logic. 

However, SQL scripts are not bound to follow the exact versioning as they're defined in your roadmap. You can even have all your SQL scripts for the latest version of your database, all defined in a single `.sql` file. Yet, if you decide to go with the separation approach, you should be aware that SQL scripts are executed in the same order they were found as embedded resources. Therefore, it might be convenient to follow a fixed naming format for your files to ensure correct execution order.

## Service Registration

To integrate `Sqlist.NET` with your .NET application, you'll need to configure the services and specify the migration settings. Here's an example setup:

**Service Registration in .NET**
```csharp
builder.Services
       .AddSqlist()
       .ForPostgreSQL(options =>
       {
           var connectionString = builder.Configuration.GetConnectionString("Default") ?? string.Empty;
           options.SetConnectionString(connectionString);
       })
       .AddSqlistMigration();
```

The `AddSqlistMigration()` extension method can take an optional `Action<MigrationOptionsBuilder>` parameter to further customize the migration setup. The `MigrationOptionsBuilder` allows setting custom paths and assemblies for the migration scripts and roadmap files.

## Using dotnet-sqlist Tool

`Sqlist.NET` provides a dedicated .NET tool called `dotnet-sqlist` to execute migrations without setting up a separate application. Follow these steps to install and use the tool:

### Installation

**Global Installation**
```sh
dotnet tool install -g dotnet-sqlist
```

**Local Installation**
```sh
dotnet new tool-manifest # if you are setting up this repo for the first time
dotnet tool install dotnet-sqlist
```

### Usage

To run migrations, use the `migrate` command. Here are some examples:

**Execute Migrations**
```sh
dotnet sqlist migrate --project path/to/your/project.csproj --to-version 3.0
```

The `migrate` command enables you to specify the project containing your migration setup, along with the target framework, configuration, runtime, and migration versions, among other options. This approach is particularly advantageous for complex projects with multiple assemblies, such as those in micro-service architectures. It eliminates the need for creating a dedicated migration application for each assembly by embedding the migration setup directly within each one.

## Conclusion

By following the steps outlined in this documentation, you can effectively manage your database schema using `Sqlist.NET`. This approach offers significant advantages in control, flexibility, and documentation, making it a robust choice for database migrations.