# 3 Using Database and Storage Components

### This chapter covers

* Connecting .NET Aspire to an existing database instance using connection strings.
* Integrating SQL Server and consuming it with both raw SQL and Entity Framework.
* Working with other relational databases, including Oracle, PostgreSQL, and MySQL.
* Using NoSQL databases such as MongoDB and Azure Cosmos DB.
* Connecting to Azure Storage services like Table Storage and Blob Storage.

.NET Aspire can be integrated with any database types, including both SQL-based relational database management systems (RDBMS) and various categories of NoSQL databases, such as document stores, key-value stores, etc. All of this can be done via .NET Aspire integration libraries.

In this chapter, we will cover both database categories with examples showing a range of specific data storage technologies in both SQL and NoSQL areas. However, before we start, let's talk about connecting .NET Aspire to an existing database instance.

## 3.1 Connecting .NET Aspire to an existing database

Before we look at how to build database resources and let the .NET Aspire host manage them, we will look at how to connect Aspire instances to the existing resources. After all, you may already have a fully managed instance of a SQL Server, Oracle, or MongoDB database that you want to connect your system to.

Fortunately, the way to connect a distributed .NET Aspire application to an existing database is identical for any database type. All you need to do is add the following code to the distributed application builder inside the `Program.cs` file in the Aspire Host project:

```cs
var database = builder.AddConnectionString("database");
```

In this example, **database** is an arbitrary resource name. This value can be anything. However, it needs to point to an entry in the **ConnectionStrings** section of the application settings of the Aspire Host application. The value in the settings will be the actual connection string for the database. This is what such a section would look like in the `appsettings.json` file for the above example:

```cs
"ConnectionStrings": {
    "database": "<a valid SQL database connection string>"
}
```

Once it's registered in the host, the services inside the distributed applications will be able to resolve the right connection string by specifying the connection name, in the same way it uses any other resource name for service discovery purposes. The .NET Aspire service discovery mechanism will take care of this, and the services don't have to have the connection string configured in their own settings, as long as the variable created from the `AddConnectionString()` method is passed as a reference to all these services.

Let's now see how to use .NET Aspire integrations to host databases internally and fully manage their lifetime. We will talk about SQL-based databases first.

## 3.2 SQL Database components basics

At the time of writing, the following SQL-based relational database types are supported by .NET Aspire:

* SQL Server (including a bespoke Azure version)
* Oracle
* PostgreSQL
* MySQL

Any enterprise-grade application relies on data; therefore, it has data storage technologies integrated with it. SQL-based relational databases are the most popular category of databases used in these types of applications.

.NET Aspire integrations make it significantly easier to add an RDBMS to your application. For example, you no longer have to manage database connection strings yourself. The .NET Aspire service discovery mechanism will do it all for you!

Moreover, the integration libraries work both with and without the object-relational mapper, like Entity Framework. Therefore, you can use the SQL-based databases in the way that you prefer and are accustomed to.

In this chapter, we will go through all the main SQL integrations available with .NET Aspire. But before we talk about the individual SQL database types, we will talk about the general principles that all the RDBMS integrations follow.

In general, as we saw in the previous chapter, each Aspire integration is represented by two types of libraries:

* The host library that allows the container with the app to be hosted in a distributed .NET Aspire setup
* The consumer library that allows individual services to interact with the component

It's no different for SQL databases. Each of these has a library that is added to the .NET Aspire host project. The library allows the host to register, configure, and launch the resource with the database management system. This resource is typically a container when you run your system locally. However, it can also be configured in such a way that it deploys a persistent managed database instance when you deploy the system to production, so the data stored in the database doesn't disappear when the container orchestration system moves the containers around.

There are also client libraries for each of the database types. Those are the libraries that allow services to interact with databases by executing queries, inserting data, modifying data, etc.

As we briefly touched upon, some components have more than one client library to choose from, depending on your preferred approach to working with SQL inside C# code. For example, one client library will allow you to use an object-relational mapper, such as Entity Framework, while another library enables direct interaction via raw SQL.

## 3.3 Hosting an SQL Server component

Let's first look at the SQL Server component. To host a SQL Server container via Aspire components, we will need to add the following NuGet package to the Aspire host project:

**Aspire.Hosting.SqlServer**

Then, this is how we set this component up in the `Program.cs` file of the host project:

```cs
var sql = builder.AddSqlServer("sql").WithLifetime(ContainerLifetime.Persistent);
var sqldb = sql.AddDatabase("sqldb");

var apiService = builder
    .AddProject<Projects.AspireApp_ApiService>(
        "apiservice")
    .WaitFor(sqldb)
    .WithReference(sqldb);
```

Let's examine this code step-by-step. We first add a SQL server component. We assign the resource the name **sql**, but it can be any arbitrary name. There are several overrides of the `AddSqlServer()` method. This specific invocation will auto-generate the password for the **sa** user that is used as the default SQL Server admin. The port will be automatically assigned too.

We then create a database by executing the `AddDatabase()` method with the name of the new database as its parameter. What's important to know is that the behavior of this method changed from early versions of .NET Aspire. In version 8, it merely added a reference to a database and a connection string. The actual database had to be created separately. However, it will now create the actual database automatically by executing the SQL command appropriate to the database provider. In the SQL Server implementation, this would be the following command:

```cs
IF
(
    NOT EXISTS
    (
        SELECT 1
        FROM sys.databases
        WHERE name = @DatabaseName
    )
)
CREATE DATABASE [<database name>];
```

Since we called our database **sqldb** in the example above, **sqlbd** will be used as the value in the square brackets. But the database name can be completely arbitrary, as long as it adheres to the database naming rules.

What's important to remember is that the value we pass into the `AddDatabase()` method invocation is not just the database name. It's also the name which the database resource is known by, for the purposes of service discovery. We will cover this later.

Please note that we are also invoking the following method while registering the database:

```cs
WithLifetime(ContainerLifetime.Persistent)
```

Here's why this is important. By default, the SQL Server instance is registered as a Docker container. If we don't make the container lifetime persistent, a new container instance will be launched every time we run the orchestrated application. The old container instance will be destroyed, and so will all the data that the container contains. However, with the persistent lifetime, the old container will be reused.

On top of this, there are other methods that allow us to bind-mount the database container to a data volume on a file system. However, as a general rule, it's not the best idea to host databases inside Docker in production. While they provide a convenient way of setting up a database quickly in a development environment, it's much better to use a persistent managed database instance in production.

There is also a hybrid approach where the database server is hosted inside a container on a development environment while the system connects to a managed instance in production. We will cover this in Chapter 9, where we will cover the process of deploying .NET Aspire apps to production.

Let's now get back to our code example. We use the `WithReference()` method invocation to insert the database reference into any service that we want to interact with the database. We also use the `WaitFor()` invocation to make sure that the service that relies on the database is not started until the database is ready.

An example of this setup can be found in the code base available at the following address:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProjectWithEfSqlServer/AspireApp/AspireApp.AppHost>

If we launch this application, we will see both the SQL Server and the database reference shown in the dashboard, as shown in Figure 3.1.

##### Figure 3.1 SQL Server component hosted in .NET Aspire

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/03__image001.png)

Let's now look at other ways the database can be set up. In the following example, we are setting up our own password for the admin sa user:

```cs
var password = builder.AddParameter("password", secret: true);
var sql = builder.AddSqlServer("sql", password);
var sqldb = sql.AddDatabase("sqldb");
```

The password is then passed to the `AddSqlServer()` method. The value of the password is extracted via the `AddParameter()` method. This method will look for an entry in the Parameters section of the `appsettings.json` file. This is what it may look like:

```cs
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Aspire.Hosting.Dcp": "Warning"
    }
  },
  "Parameters": {
    "password": "P@$$w0rd"
  }
}
```

We can also pass a specific port number in the `AddSqlServer()` method invocation:

```cs
var sql = builder.AddSqlServer("sql", port: 3000);
var sqldb = sql.AddDatabase("sqldb");
```

This will ensure that the SQL Server is run on a specific port and not the one automatically assigned by the system.

We can also supply the database name to the `AddDatabase()` method:

```cs
var sql = builder.AddSqlServer("sql");
var sqldb = sql.AddDatabase("sqldb", "master");
```

In this example, the connection named **sqldb** references the **master** database.

This is how we add a SQL Server instance to our Aspire setup. Let's now look at how we can consume the instance.

### 3.3.1 Consuming an SQL Server integration

With SQL Server, we have two types of client libraries:

* A library that uses an SQL Client from ADO.NET
* An Entity Framework library

Let's first look at how to use the ADO.NET library, which is enabled by installing the following NuGet package:

**Aspire.Microsoft.Data.SqlClient**

Once we have this NuGet package, we can add the following line to the `Program.cs` file of the consuming project to register the SQL Server client dependencies:

```cs
builder.AddSqlServerClient("sqldb");
```

Please note that in this example, we are using the same name as we used when we registered the database resource in the host application. This means that the SQL Server connection string will be provided by the host. We don't need to construct our own connection string in the client app. However, if we ever want to supply our own connection string, we can use different overrides of this method.

This method adds an instance of the `SqlConnection` class to dependency injection (DI) with the appropriate connection string configured. This will allow us to execute raw SQL against the SQL Server instance from anywhere in our application code.

Let's see an example of how it's used. A simple example would be to use a database to contain weather forecast data similar to what's provided in the API service in the Aspire starter project. To do so, we will add the following block of code in the `Program.cs` file:

```cs
using (var scope = app.Services.CreateScope())
{
}
```

Inside this block, we will resolve the `SqlConnection` instance from the DI container and invoke the `Open()` method to open the connection:

```cs
var connection = scope.ServiceProvider.GetRequiredService<SqlConnection>();
connection.Open();
```

While we have both the SQL server instance and the database configured, we can still use the client to create a new database. This may be useful where each service has its own database (such as in implementation of domain-driven architecture) and the new database hasn't been provisioned by the original .NET Aspire setup. To demonstrate this capability, let's create another database and call it `WeatherDB`. We can create it if it doesn't exist already by running the following command:

```cs
var createDbCommand = new SqlCommand(@"
        IF NOT EXISTS (SELECT *
            FROM sys.databases
            WHERE name = 'WeatherDB')
        BEGIN
              CREATE DATABASE WeatherDB;
        END;", connection);
createDbCommand.ExecuteNonQuery();
```

Next, we will create a database table that will contain our weather forecast information if this table doesn't exist already:

```cs
var createTableCommand = new SqlCommand(@"
        USE WeatherDB;
        IF NOT EXISTS (SELECT *
            FROM sysobjects
            WHERE name='WeatherForecasts' and xtype='U')
        CREATE TABLE WeatherForecasts (
            Id INT PRIMARY KEY IDENTITY,
            Date DATE NOT NULL,
            TemperatureC INT NOT NULL,
            Summary NVARCHAR(100) NOT NULL
        )", connection);

createTableCommand.ExecuteNonQuery();
```

Please note the usage of `USE WeatherDB`, which is needed because our original connection string referenced the **master** database.

In the next step, we will check if the database table has any data:

```cs
var checkDataCommand =
    new SqlCommand(
        "SELECT COUNT(*) FROM WeatherForecasts",
        connection);
var count = (int)checkDataCommand
    .ExecuteScalar();
```

If there is no data, we will populate it, as Listing 3.1 shows.

##### Listing 3.1 Adding data to an SQL Server database

```cs
if (count == 0)
{
    foreach (var index in
        Enumerable.Range(1, 5))
    {
        var date = DateTime
            .Now.AddDays(index).Date;
        var temperatureC =
            Random.Shared.Next(-20, 55);
        var summary =
            summaries[Random.Shared.Next(
                summaries.Length)];

        var insertCommand =
            new SqlCommand(@"
                INSERT INTO WeatherForecasts
                (
                    Date,
                    TemperatureC,
                    Summary)
                VALUES (
                    @Date,
                    @TemperatureC,
                    @Summary)",
                connection);

        insertCommand
            .Parameters
                .AddWithValue("@Date", date);
        insertCommand
            .Parameters
                .AddWithValue(
                    "@TemperatureC", temperatureC);
        insertCommand
            .Parameters
                .AddWithValue(
                    "@Summary", summary);

        insertCommand.ExecuteNonQuery();
    }
}
```

Now, we can query the database and return the data from it in our API endpoint. Listing 3.2 shows how to do this.

##### Listing 3.2 Returning data from SQL Server via a GET endpoint

```cs
app.MapGet("/weatherforecast",
    ([FromServices] SqlConnection connection) =>
{
    connection.Open();

    var command = new SqlCommand(@"
    USE WeatherDB;
    SELECT
        Date,
        TemperatureC,
        Summary
    FROM WeatherForecasts", connection);
    var weatherForecasts = new List<WeatherForecast>();

    using (var reader = command.ExecuteReader())
    {
        while (reader.Read())
        {
            weatherForecasts.Add(new WeatherForecast
            {
                Date = DateOnly
                    .FromDateTime(reader.GetDateTime(0)),
                TemperatureC = reader.GetInt32(1),
                Summary = reader.GetString(2)
            });
        }

        return weatherForecasts.ToArray();
    }
});
```

The complete example is available at the following address:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/blob/main/AspireStarterProjectWithSqlServer/AspireApp/AspireApp.ApiService/Program.cs>

Let's now look at how the same can be achieved via the Entity Framework client library.

### 3.3.2 Using Entity Framework

The Entity Framework client library is represented by the following NuGet package:

**Aspire.Microsoft.EntityFrameworkCore.SqlServer**

Entity Framework represents a database abstraction by using an override of the `DbContext` class. Listing 3.3 shows an example of a `DbContext` that represents our weather forecast database:

##### Listing 3.3 DbContext implementation for weather data

```cs
using AspireApp.ApiService.Models;
using Microsoft.EntityFrameworkCore;

namespace AspireApp.ApiService;

public class WeatherDbContext : DbContext
{
    public WeatherDbContext(
        DbContextOptions<WeatherDbContext> options) : base(options)
    {
    }

    public DbSet<WeatherForecast> WeatherForecasts { get; set; }
}
```

Once we have the DB context, we can execute the following method inside the `Program.cs` file to register all the database dependencies:

```cs
builder.AddSqlServerDbContext<WeatherDbContext>("sqldb");
```

This method will register an instance of the `WeatherDbContext` class, which can then be resolved anywhere via the DI.

The same principles apply as before. Because we are referencing the **sqldb** connection name, we will use the connection string constructed by the Aspire host. However, we can customize the connection string via method overrides.

Listing 3.4 demonstrates what our initial database setup code looks like.

##### Listing 3.4 Adding data to the database via a DbContext

```cs
using (var scope = app.Services.CreateScope())
{
    var context = scope
        .ServiceProvider
        .GetRequiredService<WeatherDbContext>();

    context.Database.EnsureCreated();

    if (!context.WeatherForecasts.Any())
    {
        foreach (var index in Enumerable.Range(1, 5))
        {
            context.WeatherForecasts
            .Add(new WeatherForecast
            {
                Date = DateOnly
                    .FromDateTime(
                        DateTime.Now.AddDays(index)),
                TemperatureC =
                    Random.Shared.Next(-20, 55),
                Summary =
                    summaries[Random.Shared.Next(
                        summaries.Length)]
            });

            context.SaveChanges();
        }
    }
}
```

Please note the `EnsureCreated()` invocation on the `Database` property of the context object. Calling this method will automatically create the database if it doesn't exist already.

Of course, we don't always want to do this. In many cases, we would want to fine-tune the database-creation process, such as setting a specific collation. However, this demonstrates how simple it is to create a database via Entity Framework if we are happy with the default database configuration.

Finally, this is how we retrieve the data from the database in the API endpoint:

```cs
app.MapGet("/weatherforecast",
    ([FromServices] WeatherDbContext context) =>
{
    return context.WeatherForecasts.ToArray();
});
```

Please note the `ToArray()` invocation. This is a method that causes the underlying SQL query to execute. Once the results are returned by the query, they are converted into an array of `WeatherForecast` objects.

The complete setup of the above example is available via the following link:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/blob/main/AspireStarterProjectWithEfSqlServer/AspireApp/AspireApp.AppHost/Program.cs>

Before we explore other SQL database types, let's briefly look at the Azure version of SQL Server. .NET Aspire has its own host library for this and will create and manage an instance of it for you if you deploy your application to Azure.

### 3.3.3 Integrating with Azure SQL Server

While it's possible to connect .NET Aspire to an existing instance of an Azure SQL Server by using either the standard SQL Server hosting integration library or the generic `AddConnectionString()` method, it's usually easier to do it via the following NuGet package for the .NET Aspire host project:

**Aspire.Hosting.Azure.Sql**

Then, we would register the SQL Server instance in the start-up code of the host application by invoking the `AddAzureSqlServer()` method on the builder, as demonstrated in the following code snippet:

```cs
var sql = builder.AddAzureSqlServer("azure-sql");
var sqldb = sql.AddDatabase("sqldb");
```

Please note that, while we used a different method to register an SQL Server resource, we still used the same `AddDatabase()` method to register the database. This method is universal for adding any type of database when we use the official .NET Aspire integration libraries, whether it's with a SQL-based RDBMS provider or a NoSQL variety.

An interesting thing to note is that the `AddAzureSqlServer()` method doesn't add a Docker container if we run it locally. In fact, it will not even work locally if we configure it with the default settings.

However, if we deploy our application to Azure, it will automatically create a managed Azure SQL Server instance under the same resource group that the rest of the application is deployed in. This makes it the easiest way of integrating .NET Aspire with a SQL Server database if you intend to run it on Azure.

We can still configure our instance in such a way that the local development environment will be running the database in a Docker container, while Azure will use the managed Azure SQL Server instance. We will cover it all in Chapter 9.

The question you may be asking by now is, "What about the client libraries?". Well, the good news is that both the SQL Server client libraries we looked at previously will work with the Azure SQL Server integration as they do with the standard SQL Server integration. The same libraries will also work if our database reference was registered in the host app via the `AddConnectionString()` method. We just need to remember the following caveats:

* The connection string must point to a SQL Server database
* The name of the connection string was registered with needs to match the name the client is registered with.
* The connection string resource we registered in the host app must be passed as a reference to the service that will need to connect to the database

This concludes the steps needed to set up an SQL Server container in .NET Aspire. Let's now look at how to do it with other database types. As you will see shortly, most of the principles for registering other SQL-based databases are the same as the ones we already looked at; therefore, we will cover each database provider relatively briefly. We will be focusing on the unique implementation details of each provider.

## 3.4 Hosting an Oracle component

To host an Oracle database in Aspire, the NuGet package we would need to install in the host project is as follows:

**Aspire.Hosting.Oracle**

Then, this is how we create a database server container and the database reference:

```cs
var oracle = builder.AddOracle("oracle").WithLifetime(ContainerLifetime.Persistent);
var oracledb = oracle.AddDatabase("oracledb");
```

Once again, both these methods have overrides that allow us to customize the database configuration. If we use the default implementation without any additional parameters, like the one shown in the example above, it will launch an Oracle database inside a Docker container.

Please note that setting the persistent lifetime for our container is even more important with the Oracle database than any other database type, especially if we want to run and debug our application locally. The Oracle container takes a very long time to start. By "very long", I mean several minutes.

If we don't set the persistent lifetime for the container, we will have to endure the slow startup every time we launch our application. Otherwise, we will have to suffer only once – the first time we run it.

### 3.4.1 Oracle client integration

At the time of writing, the Oracle component only has an Entity Framework client library. This is the NuGet package we need to install in the service that will consume the database:

**Aspire.Oracle.EntityFrameworkCore**

Then, the following method can be executed inside the `Program.cs` file to register the DB context and connect it to the database:

```cs
builder.AddOracleDatabaseDbContext<WeatherDbContext>("oracledb");
```

Other than this, we would use the same Entity Framework and LINQ code we would use with other database types. While different Entity Framework database providers work differently behind the scenes, the top-level abstractions look the same.

Here's also a quick reminder, which applies to all other Aspire-specific client libraries for other database providers. Each client library will work with the databases that were registered via the `AddConnectionString()` method, as long as the database that the connection string points to matches the provider type for the client library. Therefore, the above registration code will still work if we connect to an existing Oracle database by using this method, as long as it is indeed a valid Oracle database.

## 3.5 Hosting a PostgreSQL component

PostgreSQL is an extremely popular open-source database technology. It's cloud-agnostic, which makes it deployable on any cloud provider, whether it's Azure, Azure Web Services, Google Cloud, or even a self-hosted server. The PostgreSQL component is enabled via the following NuGet package:

**Aspire.Hosting.PostgreSQL**

The following code is then used for creating the database server and the database reference:

```cs
var postgres = builder.AddPostgres("postgres")
    .WithLifetime(ContainerLifetime.Persistent);
var postgresdb = postgres.AddDatabase("postgresdb");
```

We used the same naming pattern as before:

* A provider-specific method to register the database server (in this case, `AddPostgres()`).
* The standard `AddDatabase()` method to add the database.

Now, let's look at the suitable clients to connect our services to this database.

### 3.5.1 PostgreSQL client integrations

As before, these methods are overridable.

The client services can consume PostgreSQL code via both Entity Framework and raw SQL. If we want to use raw SQL, we can install the following NuGet package:

**Aspire.Npgsql**

Then, we can execute the following code inside our `Program.cs` file:

```cs
builder.AddNpgsqlDataSource("postgresdb");
```

This code will register an instance of the `NpgsqlDataSource` class, which can then be inserted as a service dependency in the services where it's needed. If we used the same name in the parameter that we used when we registered the database reference in the host application, the right connection string would already be configured.

`NpgsqlDataSource` is a standard class for interacting with PostgreSQL databases. This class can create a database connection object, which is very similar in its usage to `SqlConnection` we looked at before. Listing 3.5 shows an example of how it can be used to populate the database with data.

##### Listing 3.5 Inserting data into a PostgreSQL database

```cs
using (var connection = dataSource.CreateConnection())
{
    connection.Open();

    foreach (var index in Enumerable.Range(1, 5))
    {
        var date =
            DateTime.Now.AddDays(index).Date;
        var temperatureC =
            Random.Shared.Next(-20, 55);
        var summary =
            summaries[Random.Shared.Next(
                summaries.Length)];

        var insertCommand = new NpgsqlCommand(@"
            INSERT INTO WeatherForecasts (
                Date,
                TemperatureC,
                Summary)
            VALUES (@Date,
                @TemperatureC,
                @Summary)", connection);

        insertCommand
            .Parameters.AddWithValue(
                "@Date", date);
        insertCommand
            .Parameters
                .AddWithValue(
                    "@TemperatureC", temperatureC);
        insertCommand
            .Parameters
                .AddWithValue("@Summary", summary);

        insertCommand.ExecuteNonQuery();
    }
}
```

An alternative way to interact with a PostgreSQL database is via Entity Framework, which is enabled via the following NuGet package:

**Aspire.Npgsql.EntityFrameworkCore.PostgreSQL**

The following invocation is then used in the application startup code to register the DB context:

```cs
builder.AddNpgsqlDbContext<WeatherDbContext>("postgresdb");
```

Then, we would use exactly the same syntax as we used in our SQL Server and Oracle examples to interact with our database. This is because Entity Framework is designed to abstract away provider-specific database interactions and replace them with the standard LINQ syntax.

## 3.6 Hosting a MySQL component

MySQL is another popular open-source database. While it's rarely used in enterprises, it's still one of the most popular database technologies on the web. It acts as the data backbone of WordPress websites, which the vast majority of websites have been built with.

To host a MySQL component, we would need to install the following NuGet package in the host application:

**Aspire.Hosting.MySql**

The process of adding the database server component and the database reference is similar to how it's done with other database types. Here's an example of such code:

```cs
var mysql = builder.AddMySql("mysql").WithLifetime(ContainerLifetime.Persistent);
var mysqldb = mysql.AddDatabase("mysqldb");
```

### 3.6.1 MySQL client integration

The MySQL client is represented by the following NuGet package:

```cs
Aspire.MySqlConnector
```

Once we install it, we can execute the following code to register appropriate dependencies in DI:

```cs
builder.AddMySqlDataSource("mysqldb");
```

This will register an instance of the `MySqlDataSource,` which we can then inject into any class where we want to facilitate database interaction. This class is very similar in its usage to `NpgsqlDataSource`. Listing 3.6 shows how it can be used to read data from a database.

##### Listing 3.6 Reading data from a MySQL database

```cs
using (var connection =
    dataSource.CreateConnection())
{
    connection.Open();

    var command = new MySqlCommand(@"
        SELECT
            Date,
            TemperatureC,
            Summary
        FROM WeatherForecasts", connection);

    using (var reader = command.ExecuteReader())
    {
        while (reader.Read())
        {
            weatherForecasts.Add(new WeatherForecast
            {
                Date =
                    DateOnly.FromDateTime(
                        reader.GetDateTime(0)),
                TemperatureC = reader.GetInt32(1),
                Summary = reader.GetString(2)
            });
        }
    }
}
```

As we saw in the examples, hosting SQL-based relational databases in .NET Aspire is easy. While we would use different libraries for different database types, the principles are largely the same.

The important things to remember are as follows:

* The way the `AddDatabase()` method works is different depending on the .NET Aspire version. While it will add the actual database in the current version of .NET Aspire, it used to merely add a connection string in the version 8 and it was up to the developer to set up the database itself.
* We can use any library to connect to the database hosted in Aspire, but only Aspire-specific NuGet packages will allow us to automatically resolve the connection string from the host.

These are the most fundamental concepts that you need to know to host a SQL-based RDMS inside your .NET Aspire application. Now, let's talk about NoSQL.

## 3.7 Introduction to NoSQL

**NoSQL** refers to any data storage technology that doesn't adhere to the traditional relational structure. Contrary to the term, some of these database technologies use the SQL language (or, at least, a language based on SQL). However, other than this, they don't consist of standard tables and relationships between them.

There are several types of NoSQL databases, which include the following:

* **Document store:** Store data as documents, often in formats like JSON or BSON (e.g., MongoDB, Couchbase, etc.).
* **Key-value store:** Store data as key-value pairs, similar to a dictionary (e.g., Redis, DynamoDB).
* **Graph databases:** Focus on relationships between data points, representing data as nodes and edges (e.g., Neo4j, ArangoDB).
* **Column-family store:** Organize data into columns and rows, but unlike relational databases, columns can vary between rows (e.g., Cassandra, HBase).

There isn't any single technology that unifies them, and even different databases of the same category work differently from each other.

Various NoSQL technologies exist because traditional relational databases are not always the most optimal solution to certain problems. For example, a key-value store is the best database choice for a distributed cache, where quick retrieval of data is the most important feature. Column-family databases are much better suited for data warehousing, where large volumes of data are stored. Graph databases are the most optimal for building complex connection maps, such as a friends and connections hierarchy on social media, mind maps, logistic and supply chain models, etc. Document stores work well in scenarios where complex data needs to be retrieved frequently and relationships between entities don't matter.

In this chapter, we will look at how various NoSQL and other storage components can be hosted in .NET Aspire by using its native libraries. We will include some Azure-specific examples, including Cosmos DB and two types of Azure Storage. However, we will also cover MongoDB, which is one of the most popular document storage technologies across different technology stacks.

## 3.8 Hosting a MongoDB component

If you want to see how all code samples presented in this section integrate into a complete application, such an application can be found via the following link:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProjectWithMongoDb/AspireApp>

Some of you may be new to MongoDB. Therefore, before we start, let's recap what MongoDB is. If you are already familiar with this database type, you can skip the next section.

### 3.8.1 Introduction to MongoDB

MongoDB is a NoSQL, open-source database designed for scalability, flexibility, and ease of development. It stores data in a flexible, JSON-like format called BSON (Binary JSON), allowing for more complex data structures than traditional relational databases.

Unlike SQL databases, MongoDB doesn't rely on tables and rows, but instead uses collections and documents, making it ideal for handling unstructured or semi-structured data. However, since it doesn't consist of tables, MongoDB doesn't have relationships and foreign key constraints either.

The main disadvantage of MongoDB is that it's hard to use in scenarios where tracking relationships between different entities is important. On the other hand, it can perform better than an SQL-based relational database in applications that require fast, iterative development, real-time analytics, or the ability to scale easily. Therefore, it's widely used in e-commerce platforms, social networks, and IoT applications.

Now, let's see how MongoDB can be hosted inside a .NET Aspire setup.

### 3.8.2 Hosting a MongoDB component

To host a MongoDB container in Aspire, we will need to add the following NuGet package to the Aspire host project:

**Aspire.Hosting.MongoDB**

Then, in the startup code of the host application represented by the `Program.cs` file, we will need to create a MongoDB server instance and a database reference, as the following example demonstrates:

```cs
var mongo = builder.AddMongoDB("mongo").WithLifetime(ContainerLifetime.Persistent);
var mongodb = mongo.AddDatabase("mongodb");
```

We can then add the database reference to any service that we want to connect to MongoDB by passing the database reference object as a parameter into the `WithReference()` method executed on that service reference. Here is a reminder of how it can be done:

```cs
var apiService = builder
    .AddProject<Projects.AspireApp_ApiService>(
        "apiservice")
    .WithReference(mongodb);
```

We can apply some additional configuration to the above objects, but these examples are sufficient to launch a MongoDB container inside a distributed Aspire app. Now, let's look at how we can interact with it from another service.

### 3.8.3 Working with a MongoDB client

If we want to interact with data stored in MongoDB from any other service hosted in Aspire, we need to add the following NuGet package reference to this service:

**Aspire.MongoDB.Driver**

The following code will need to be invoked in the `Program.cs` file to register all relevant MongoDB dependencies:

```cs
builder.AddMongoDBClient("mongodb");
```

The string value we pass into the `AddMongoDBClient()` method is the name of the database reference we registered in the host application. The connection string will be configured automatically by Aspire since we are using an Aspire-specific client library.

Then, to represent an individual BSON document stored in a MongoDB database, we would need a class with either an `Id` or `ObjectId` property as a string. This property will store a unique identifier for each document. For example, Listing 3.7 shows what the `WeatherForecast` class would look like if it were to represent a MongoDB document:

##### Listing 3.7 MongoDB-compatible data model

```cs
public class WeatherForecast
{
    public string Id { get; set; }

    public DateOnly Date { get; set; }

    public int TemperatureC { get; set; }

    public string? Summary { get; set; }

    [NotMapped]
    public int TemperatureF => 32 +
        (int)(TemperatureC / 0.5556);
}
```

Let's now see how this class can be used. To do so, we can create the following block inside the `Program.cs` file:

```cs
using (var scope = app.Services.CreateScope())
{
}
```

Next, we will resolve an implementation of the `IMongoClient` interface, which we previously registered by invoking the `AddMongoDBClient()` method. This object will then be used to create a database (if it doesn't exist) and create a database collection, which is a MongoDB equivalent of a database table. This is how it's all done:

```cs
var mongoClient = scope.ServiceProvider
    .GetRequiredService<IMongoClient>();

var database = mongoClient
    .GetDatabase("WeatherDB");
var collection = database
    .GetCollection<WeatherForecast>(
        "WeatherForecasts");
```

The next step would be to see if the collection is empty. If it is, we will populate it with the seed data. To check if it's empty, we count the documents by executing the following code:

```cs
var count = collection.CountDocuments(new BsonDocument());
```

Next, we will populate the collection if the document count is zero:

```cs
if (count == 0)
{
    var weatherForecasts =
        new List<WeatherForecast>();

    foreach (var index in
        Enumerable.Range(1, 5))
    {
        var date = DateOnly
            .FromDateTime(
                DateTime.Now.AddDays(index));
        var temperatureC =
            Random.Shared.Next(-20, 55);
        var summary =
            summaries[Random.Shared.Next(
                summaries.Length)];

        weatherForecasts.Add(new WeatherForecast
        {
            Id = Guid.NewGuid().ToString(),
            Date = date,
            TemperatureC = temperatureC,
            Summary = summary
        });
    }

    collection.InsertMany(weatherForecasts);
}
```

Finally, we would need to modify the API endpoint so it can retrieve the data from the MongoDB database, as Listing 3.8 demonstrates.

##### Listing 3.8 GET endpoint to return data from MongoDB

```cs
app.MapGet("/weatherforecast",
    ([FromServices] IMongoClient mongoClient) =>
{
    var database = mongoClient
        .GetDatabase("WeatherDB");
    var collection = database
        .GetCollection<WeatherForecast>(
            "WeatherForecasts");

    var weatherForecasts = collection.Find(
        new BsonDocument()).ToList();

    return weatherForecasts.ToArray();
});
```

We are using the standard MongoDB C# Driver, so we can do any other operations available with this client library. The `Aspire.MongoDB.Driver` package just provides an Aspire-specific wrapper for it.

## 3.9 Working with Azure Cosmos DB

The application we will be talking about next can be found via the following link:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProjectWithCosmosDB/AspireApp>

If you are new to Azure Cosmos DB, let's briefly talk about what it is.

### 3.9.1 Cosmos DB overview

Azure Cosmos DB is a globally distributed, multi-model NoSQL database service provided by Microsoft Azure. It is designed to provide high availability, scalability, and low-latency access to data across multiple regions. Cosmos DB is highly versatile, supporting various data models and APIs, making it suitable for a wide range of applications, including real-time analytics, web applications, and IoT systems.

Since Cosmos DB is globally distributed, it allows seamless data replication across multiple Azure regions, ensuring high availability and low-latency data access worldwide. It supports both active-active and active-passive data replication models.

Cosmos DB supports multiple data models under a single service, including the following:

* **Document-based data:** For JSON-like documents (e.g., MongoDB API).
* **Key-Value stores:** For high-speed access via key-value pairs.
* **Column-family data:** Based on wide-column stores (e.g., Cassandra API).
* **Graph data:** For storing and querying graph-based data structures (e.g., Gremlin API).

Cosmos DB is API-agnostic, allowing developers to choose different APIs depending on their use cases. Here are examples of the APIs available:

* **SQL API:** A SQL-like query language for querying JSON documents.
* **MongoDB API:** For applications using MongoDB as a backend.
* **Cassandra API:** For applications built on Cassandra.
* **Gremlin API:** For graph-based queries.
* **Table API:** For key-value data access, similar to Azure Table Storage.

While Cosmos DB requires Azure if we want to host it in the production environment, it comes with an emulator, which means that we can host an emulated version of it locally. .NET Aspire has a component that allows us to host an emulated instance of Cosmos DB in a Docker container. This is what we will look at next.

### 3.9.2 Hosting a Cosmos DB component

The Cosmos DB component is enabled by adding the following NuGet package to the Aspire host application:

**Aspire.Hosting.Azure.CosmosDB**

Once we added this package, this is how we can register the Cosmos DB component in our startup code inside the `Program.cs` file:

```cs
var cosmos = builder.AddAzureCosmosDB("cosmos");
```

The `AddAzureCosmosDB()` has overrides that allow us to connect to a real Cosmos DB instance hosted in Azure. However, we can also execute the following method to make it run in emulated mode, so no connection to Azure is necessary:

```cs
cosmos.RunAsEmulator();
```

If you are familiar with Cosmos DB, then please note that running it in emulated mode is not the same as running it in memory for testing purposes. Emulated Cosmos DB uses a technology called Azurite, which allows us to emulate Azure resources locally while supporting most of their core features. For example, while the in-memory emulation of Cosmos DB doesn't support transactions, the emulated Azurite version still does.

What we need to do next is pass the Cosmos DB component variable into the `WithReference()` method of the service we want to use it in, as shown in the following example:

```cs
var apiService = builder
   .AddProject<Projects.AspireApp_ApiService>(
       "apiservice")
   .WithReference(cosmos);
```

Next, we will look at how we can interact with the Cosmos DB component from another service hosted by Aspire.

### 3.9.3 Connecting to Cosmos DB

The Aspire-specific Cosmos DB client is managed via the following NuGet package:

**Aspire.Microsoft.Azure.Cosmos**

We can also interact with it via Entity Framework, which is enabled via the following NuGet package:

**Aspire.Microsoft.EntityFrameworkCore.Cosmos**

In the following example, we will use the standard client that will not rely on Entity Framework. However, the underlying principles will be the same.

If we are running the Cosmos DB container in the emulated mode, there is one important thing to watch out for that isn't very obvious. Perhaps, this issue will be fixed in the near future, but it is there at the time of writing.

The issue to watch out for is that the emulated Cosmos DB component may take a while to start. Even when the Aspire dashboard shows it as running with the green tick next to it, it may not be running yet. This means that any attempts to interact with it will result in an error.

To prevent the error from occurring, we will create a background service that will set up a Cosmos DB database and seed it with data as soon as the container is operational. We will do it in a background service so the application startup is not affected by it.

In our example, the API service application acts as the Cosmos DB client. Therefore, we will create the following class inside this application:

```cs
public class CosmosBootstrapper(
   CosmosClient cosmosClient,
   ILogger<CosmosBootstrapper> logger) :
   BackgroundService, IHealthCheck
{
   private bool _dbCreated;
   private bool _dbCreationFailed;
}
```

We are inserting an instance of the `CosmosClient` type into the constructor, which we will register later. This is the type that we will use for interactions with the Cosmos DB database.

Please note how it inherits from the `BackgroundService` base class and implements the `IHealthCheck` interface. This is done for the following reasons:

* The `BackgroundService` base class allows this type to be hosted by ASP.NET Core as a background service.
* The `IHealthCheck` interface allows us to use the logic inside this service to report on its health status, which we will discuss in **Chapter 6**. If the Cosmos DB connection has not yet been established, other services can find this out via the health check endpoint and act accordingly.

So, to implement this interface, we can add the following method:

```cs
public Task<HealthCheckResult> CheckHealthAsync(
    HealthCheckContext context,
    CancellationToken cancellationToken = default)
{
    if (_dbCreated)
        return Task.FromResult(HealthCheckResult.Healthy());

    if (_dbCreationFailed)
        return Task.FromResult(
            HealthCheckResult.Unhealthy("Database creation failed."));

    return Task.FromResult(
        HealthCheckResult.Degraded("Database creation is still in progress."));
}
```

We will have a singleton instance of this service, so it will be the same instance used by all classes in the application. If we then insert this class as a dependency into the health check endpoint, we will be able to invoke this method and return the health status of the service accordingly.

The health check status will be as follows:

* Healthy if the Cosmos DB connection is established
* Degraded if the connection has not yet been established
* Unhealthy if the Cosmos DB connection cannot be established and all attempts to establish it are exhausted

Now, we will add the following method, which will be automatically invoked by the framework when the background service starts:

```cs
protected async override Task
   ExecuteAsync(
       CancellationToken cancellationToken)
{
}
```

We will then add the following retry logic into this method and store it in the `retry` variable:

```cs
var retry = new ResiliencePipelineBuilder()
   .AddRetry(new()
   {
       Delay = TimeSpan.FromSeconds(5),
       MaxRetryAttempts = 10,
       BackoffType =
           DelayBackoffType.Constant,
       OnRetry = args =>
       {
           logger.LogWarning("""
               Issue during database creation after {AttemptDuration} on attempt {AttemptNumber}. Will retry in {RetryDelay}.
               Exception:
                   {ExceptionMessage}
                   {InnerExceptionMessage}
               """,
               args.Duration,
               args.AttemptNumber,
               args.RetryDelay,
               args.Outcome.Exception?.Message ??
                   "[none]",
               args.Outcome.Exception?
                   .InnerException?.Message ?? string.Empty);
           return ValueTask.CompletedTask;
       }
   })
   .Build();
```

This retry logic uses a popular **Polly** library, which is commonly used by .NET developers for configuring a retry policy. In this example, we retry 10 times while waiting five seconds between retries. Whenever the retry attempt is unsuccessful and we encounter an exception, we write about it in the logs.

Now, let's attach the following invocation to the retry policy:

```cs
await retry.ExecuteAsync(async ct =>
{

}, cancellationToken);

_dbCreationFailed = !_dbCreated;
```

Inside the curly brackets in the `ExecuteAsync()` invocation, we will insert the following code, which will create the database and a Cosmos DB container, the latter of which is equivalent to a database table:

```cs
var database = await cosmosClient
   .CreateDatabaseIfNotExistsAsync("weather");
var container = await database
   .Database.CreateContainerIfNotExistsAsync(
       "forecasts", "/id");
```

Then, we will insert the following code, which counts the existing items in the database:

```cs
var query = new QueryDefinition(
   "SELECT VALUE COUNT(1) FROM c");
var iterator = container
   .Container.GetItemQueryIterator<int>
       (query);
var count =
   (await iterator.ReadNextAsync())
       .FirstOrDefault();
```

If the database is empty, we will execute the following code to populate it with the seed data:

```cs
if (count == 0)
{
   var summaries = new[]
   {
       "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm",
       "Balmy", "Hot", "Sweltering", "Scorching"
   };

   var weatherForecasts =
       new List<WeatherForecast>();

   foreach (var index in
       Enumerable.Range(1, 5))
   {
       var date = DateOnly
           .FromDateTime(
               DateTime.Now.AddDays(index));
       var temperatureC =
           Random.Shared.Next(-20, 55);
       var summary = summaries[
           Random.Shared.Next(summaries.Length)];

       var weatherForecast = new WeatherForecast
       {
           id = Guid.NewGuid().ToString(),
           Date = date,
           TemperatureC = temperatureC,
           Summary = summary
       };

       weatherForecasts.Add(weatherForecast);
   }

   foreach (var weatherForecast in weatherForecasts)
   {
       await container.Container
           .CreateItemAsync(
               weatherForecast,
               new PartitionKey(weatherForecast.id));
   }
}
_dbCreated = true;
```

Now, we will need to register this service and continue the database setup.

### 3.9.4 Registering CosmosDB and the background service

To register the Cosmos DB client, the background service, and use it for a health check, we have the following code inside our `Program.cs` file:

```cs
builder.`("cosmos");
builder.Services.AddSingleton<
   CosmosBootstrapper>();
builder.Services.AddHealthChecks()
   .Add(new("cosmos", sp =>
       sp.GetRequiredService<CosmosBootstrapper>(),
       null, null));
builder.Services.AddHostedService(sp =>
   sp.GetRequiredService<CosmosBootstrapper>());
```

The `AddAzureCosmosClient()` invocation registers the Cosmos DB client, i.e., the `CosmosClient` object we previously talked about. The name we pass into this method is the same name we registered the service under in the host app. This will allow us to automatically construct the connection string.

The `AddSingleton()` registration of the `CosmosBootstrapper` type registers a single instance of this class and makes it available for both health checks and as a background service.

The `AddHealthChecks()` registration resolves the singleton `CosmosBootstrapper` instance and uses it for health checks. The fact that it implements the `IHealthCheck` allows the framework to automatically integrate it into the health check process and invoke the relevant method.

Finally, the `AddHostedService()` invocation registers and launches the `CosmosBootstrapper` instance as a service running asynchronously in the background.

Now, we are ready to interact with the data stored in Cosmos DB.

### 3.9.5 Returning data from an API endpoint

To pull the data from the Cosmos DB database, we have the endpoint shown in Listing 3.9.

##### Listing 3.9 Returning Cosmos DB data from a GET endpoint

```cs
app.MapGet("/weatherforecast",
   async ([FromServices]
       CosmosClient cosmosClient) =>
{
   var weatherForecasts =
       new List<WeatherForecast>();

   try
   {
       var database = cosmosClient
           .GetDatabase("weather");
       var container = database
           .GetContainer("forecasts");

       var query = new QueryDefinition(
           "SELECT * FROM c");
       var iterator = container
           .GetItemQueryIterator<
               WeatherForecast>(query);

       while (iterator.HasMoreResults)
       {
           var response = await iterator
               .ReadNextAsync();
           weatherForecasts.AddRange(response);
       }
   }
   catch { }

   return weatherForecasts.ToArray();
});
```

Please note how we silently catch exceptions. This is so that sending an HTTP request to this endpoint doesn't result in an error before the database is ready.

If we launch our application, we can go into the API service logs on the dashboard, as shown in Figure 3.2.

##### Figure 3.2 Viewing API service logs

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/03__image002.png)

Figure 3.3 shows how the unsuccessful attempts to connect to Cosmos DB are logged.

##### Figure 3.3 Cosmos DB connection retries

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/03__image003.png)

If you remember, we attempt to establish a connection up to 60 times while waiting five seconds between the attempts. Therefore, if there are fewer than 60 of these entries in the log and no new entries are appearing, we know that the connection is established.

This concludes our overview of integrating Cosmos DB with .NET Aspire.

## 3.10 Azure Table Storage integration

We will finish this chapter by looking into integrating our Aspire apps with Azure Storage. We will start by looking at Azure Table Storage and then move on to Blob Storage.

A sample of a complete Azure Table Storage application can be found via the following link:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProjectWithTableStorage/AspireApp>

If you are new to Azure Storage, here is a brief description of what it is.

Azure has a concept of a Storage Account. This is a type of Azure service dedicated to, you guessed it, data storage. Each storage account has a number of sub-services, which include the following:

* **Table Storage**, which is a type of NoSQL database that stores data in separate tables. These tables are flat and aren't related to each other. It's particularly useful for storing reference data.
* **Blob Storage**, which is equivalent to storing files in the cloud. We can store any files containing any data. BLOB is an acronym that stands for Binary Large Objects. Although we can store such data in an SQL database, Azure Blob Storage makes it much easier to do.
* **Queue Storage**, which is a service that allows services to exchange messages with each other by using queues. This service acts more like a message broker rather than a database type; therefore, we will cover it in the subsequent chapters.

So, let's look at how we can integrate .NET Aspire with Table Storage.

### 3.10.1 Hosting Azure Storage component

Because all Azure Storage services are accessible via a storage account, there is a common Aspire component that hosts them all. It's enabled by adding the following NuGet package to the Aspire host application project:

**Aspire.Hosting.Azure.Storage**

Then, if we want to host a storage account with Table Storage, we can add the following code to the `Program.cs` file:

```cs
var tables = builder.AddAzureStorage("storage")
   .RunAsEmulator()
   .AddTables("tables");
```

Please note that we are invoking the `RunAsEmulator()` method to run the tables in the emulated mode. Otherwise, we can use overrides of the `AddAzureStorage()` and `AddTables()` to connect the component to real instances of a storage account and Table Storage, respectively.

Then, as always, we will need to pass the Table Storage reference to the service that we want to use it in:

```cs
var apiService = builder.AddProject<
   Projects.AspireApp_ApiService>(
       "apiservice")
   .WithReference(tables);
```

Next, let's see how we can interact with Table Storage from another service hosted by Aspire.

### 3.10.2 Interacting with Azure Table Storage

A project that represents any Aspire-hosted service that needs to interact with Azure Table Storage needs to have the following NuGet package installed:

**Aspire.Azure.Data.Tables**

Then, to register the relevant dependency, we will need to add the following invocation to the `Program.cs` file:

```cs
builder.AddAzureTableClient("tables");
```

While dealing with Table Storage, the entity that represents a table entry needs to have some special columns. Therefore, if we want to work with weather forecast entities we looked at previously, the structure of the class we need to use is shown in Listing 3.10.

##### Listing 3.10 Azure Table Storage model

```cs
public class WeatherForecastEntity :
   ITableEntity
{
   public string PartitionKey { get; set; }
   public string RowKey { get; set; }
   public string Date { get; set; }
   public int TemperatureC { get; set; }
   public string Summary { get; set; }

   public ETag ETag { get; set; } = ETag.All;
   public DateTimeOffset? Timestamp { get; set; }
}
```

We will need two special columns that every tale in the Table Storage has that act as unique identifiers of each entity. Those are `PartitionKey` and `RowKey`. The former is needed because the data can be partitioned, which is needed if there is a lot of it. The latter represents a unique identifier of each row.

We also need to have `ETag` and `Timestamp`. The former helps us to manage concurrency, as several rows can be inserted simultaneously. The latter is the time when the row was inserted or updated.

Next, let's see how the table storage can be seeded with data. To do so, we will insert the following block into the `Program.cs` file:

```cs
using (var scope = app.Services.CreateScope())
{
}
```

Inside this block, we will add this code, which resolves an instance of the `TableServiceClient` type registered previously and uses this type to create a table if it doesn't exist already:

```cs
var tableServiceClient =
   scope.ServiceProvider
       .GetRequiredService<
           TableServiceClient>();

var tableClient = tableServiceClient
   .GetTableClient("weather");

await tableClient
   .CreateIfNotExistsAsync();
```

Next, we query the table to see if it's empty by executing the following code:

```cs
var queryResult = tableClient
   .QueryAsync<WeatherForecastEntity>(
       filter: $"PartitionKey eq 'weather'");
bool hasData = queryResult
   .ToBlockingEnumerable().Any();
```

Finally, if it's empty, we will execute the following code to populate it with the seed data:

```cs
if (!hasData)
{
   var weatherForecasts =
       new List<WeatherForecastEntity>();

   foreach (var index in
       Enumerable.Range(1, 5))
   {
       var date = DateOnly
           .FromDateTime(
               DateTime.Now.AddDays(index));
       var temperatureC =
           Random.Shared.Next(-20, 55);
       var summary = summaries[
           Random.Shared.Next(summaries.Length)];

       var weatherForecast =
           new WeatherForecastEntity
       {
           PartitionKey = "weather",
           RowKey = Guid.NewGuid().ToString(),
           Date = date.ToString(),
           TemperatureC = temperatureC,
           Summary = summary
       };

       weatherForecasts.Add(weatherForecast);
   }

   foreach (var weatherForecast in
       weatherForecasts)
   {
       await tableClient
           .AddEntityAsync(weatherForecast);
   }
}
```

Our table has now been populated. All we need to do is set up an API endpoint to retrieve data from it and return it in an HTTP response. Listing 3.11 demonstrates how we can do it.

##### Listing 3.11 Retrieving Azure Table Storage data via a GET request

```cs
app.MapGet("/weatherforecast",
   async (TableServiceClient tableServiceClient) =>
{
   var tableClient = tableServiceClient
       .GetTableClient("weather");

   var weatherForecasts =
       new List<WeatherForecastEntity>();

   var entities = tableClient
       .QueryAsync<WeatherForecastEntity>();

   await foreach (var entity in entities)
   {
       weatherForecasts.Add(entity);
   }

   return weatherForecasts.ToArray();
});
```

This completes the overview of how we can integrate .NET Aspire with Azure Table Storage. Let's look at Blob Storage next.

## 3.11 Integrating with Azure Blob Storage

A complete application sample that integrates Azure Blob Storage with Aspire can be found here:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProjectWithBlobStorage/AspireApp>

Blob Storage is part of an Azure storage account. Therefore, to host it, we will use the same NuGet package as we used for Table Storage, which is as follows:

**Aspire.Hosting.Azure.Storage**

Then, to host a Blob Storage instance in the emulated mode, we will have the following code in the `Program.cs` file of the host application project:

```cs
var blobs = builder
   .AddAzureStorage("storage")
   .RunAsEmulator()
   .AddBlobs("blobs");

var apiService = builder.AddProject<
   Projects.AspireApp_ApiService>(
       "apiservice")
   .WithReference(blobs);
```

Let's now see how we can interact with it.

### 3.11.1 Interacting with Azure Blob Storage

In the service that will interact with the data in the Blob Storage, the NuGet package we need to install is the following:

**Aspire.Azure.Storage.Blobs**

In our example, we will be storing data in a CSV file. To make it easier to work with this format, another NuGet package we will install is the following:

**CsvHelper**

Once we added both NuGet package references to the project file, we will need to insert the following code into the content of the `Program.cs` file:

```cs
builder.AddAzureBlobClient("blobs");
```

Then, as before, we will have the following block we will use to seed the storage with the initial data:

```cs
using (var scope = app.Services.CreateScope())
{
}
Inside this block, we will insert the following code:
var blobServiceClient =
   scope.ServiceProvider
       .GetRequiredService<BlobServiceClient>();

var containerClient = blobServiceClient
   .GetBlobContainerClient("weather");

// Create the container if it doesn't exist
await containerClient.CreateIfNotExistsAsync();

var blobClient = containerClient
   .GetBlobClient("weather-forecasts.csv");

// Check if the blob already exists
if (await blobClient.ExistsAsync())
{
   return;
}
```

This code performs the following:

1. Checks that a blob container called **weather** already exists. If not, the container is created.
2. Does the same for a file inside the container called **weather-forecasts.csv**. If a file with this name doesn't exist, it gets created.
3. If the file already exists, we just exit the sequence.

Next, we have the following code that populates a collection with weather forecasts:

```cs
var weatherForecasts =
   new List<WeatherForecast>();

foreach (var index in
   Enumerable.Range(1, 5))
{
   var date = DateOnly
       .FromDateTime(
           DateTime.Now.AddDays(index));
   var temperatureC =
       Random.Shared.Next(-20, 55);
   var summary = summaries[
       Random.Shared.Next(summaries.Length)];

   weatherForecasts.Add(new WeatherForecast
   {
       Date = date,
       TemperatureC = temperatureC,
       Summary = summary
   });
}
```

After this, we write this data into the CSV file by using the following code:

```cs
using (var memoryStream =
   new MemoryStream())
using (var writer =
   new StreamWriter(memoryStream,
       Encoding.UTF8))
using (var csv = new CsvWriter(writer,
   new CsvConfiguration(
       CultureInfo.InvariantCulture)))
{
   csv.WriteRecords(weatherForecasts);
   writer.Flush();

   // Upload the CSV to the blob
   memoryStream.Position = 0;
   await blobClient.UploadAsync(
       memoryStream, overwrite: true);
}
```

Finally, we will modify the API endpoint to read the data from the file and return it to the caller, as shown in Listing 3.12.

##### Listing 3.12 Retrieving data from a Blob container

```cs
app.MapGet("/weatherforecast", async (
   BlobServiceClient blobServiceClient) =>
{
   var containerClient = blobServiceClient
       .GetBlobContainerClient("weather");
   var blobClient = containerClient
       .GetBlobClient("weather-forecasts.csv");

   if (!await blobClient.ExistsAsync())
   {
       return new List<WeatherForecast>()
           .ToArray();
   }

   var weatherForecasts =
       new List<WeatherForecast>();

   // Download the CSV from the blob
   var downloadResponse =
       await blobClient.DownloadAsync();
   using (var stream =
       downloadResponse.Value.Content)
   using (var reader =
       new StreamReader(stream))
   using (var csv = new CsvReader(
       reader, CultureInfo.InvariantCulture))
   {
       weatherForecasts =
           csv.GetRecords<WeatherForecast>()
               .ToList();
   }

   return weatherForecasts.ToArray();
});
```

This concludes the overview of integrating Azure Blob Storage with .NET Aspire.

Aspire has other NoSQL components we haven't covered. Also, it can be integrated with any NoSQL database available as Docker containers. However, the overall principles of setting them up are broadly similar.

## 3.12 Summary

* The .NET Aspire ecosystem has integrations for four major SQL-based database types: SQL Server, Oracle, PostgreSQL, and MySQL.
* While all these integrations rely on different NuGet libraries for hosting inside Aspire, the setup syntax for these libraries is similar.
* When hosting libraries are used in conjunction with client libraries for registering database components, connection strings can be automatically generated by Aspire.
* All of the supported database integrations can be managed via Entity Framework, which is a relational object mapper that abstracts away SQL interactions in C# code.
* SQL Server, PostgreSQL, and MySQL integrations have client libraries that allow for database integrations with raw SQL.
* Oracle integration only works with Entity Framework.
* NoSQL doesn't refer to any specific data storage format. There are several different database types that are classed as NoSQL.
* Sometimes, NoSQL databases of the same type are set up differently.
* .NET Aspire natively supports integrations with popular NoSQL databases and Azure-native data storage services.
* Various Azure services can use emulators, so we don't have to connect our local development machine to a real Azure instance.
* We need to watch out for the slow initialization of the Cosmos DB component while using the Azure emulator.

