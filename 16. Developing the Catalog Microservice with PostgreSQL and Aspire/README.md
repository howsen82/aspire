## Developing the Catalog Microservice with PostgreSQL and Aspire

In this chapter, you will develop the Catalog microservice with a PostgreSQL database, orchestrated using Aspire. You will begin by analyzing the Catalog domain, focusing on its domain models, use cases, REST APIs, and database requirements, before moving into the technical design, including the architecture, patterns, libraries, and folder organization that will shape the implementation.

With the design in place, you will build the microservice step by step. You will start with the `Product` domain entity and organize the project into `Models`, `Data`, `Services`, and `Endpoints` folders. You will then configure PostgreSQL as a backing service through Aspire, integrate **Entity Framework Core**, develop `ProductDbContext`, and set up database migrations and seeding. Finally, you will implement the Catalog application use cases and business service layer and expose REST API endpoints for **create, read, update, and delete** (**CRUD**) operations.

By the end of the chapter, you will have a maintainable Catalog microservice with clear separation of concerns, orchestrated infrastructure, and reliable PostgreSQL integration through Aspire.

In this chapter, we'll be covering the following topics:

* Domain analysis of the Catalog microservice
* Technical analysis of the Catalog microservice
* Setting up the Catalog microservice with Aspire orchestration
* Configuring PostgreSQL as the Catalog backing service
* Adding PostgreSQL to the AppHost
* Configuring the PostgreSQL client integration
* Creating the Catalog data layer
* Creating the Entity Framework Core migration
* Implementing the Product service layer
* Creating the Product endpoints
* Registering the Product endpoints
* Testing the endpoints

# Domain analysis of the Catalog microservice

The primary **domain model** for the Catalog microservice is the `Product` entity. A domain model represents the core business concepts that an application needs to understand and manage; here, that means a product and the information associated with it. The `Product` entity therefore includes attributes such as `id`, `name`, `description`, `price`, and `image URL`.

Alongside the entity itself, the domain should account for important business events. For example, when a product's price changes, the microservice can raise a product price change **integration event** so that other parts of the system can respond accordingly.

The main use cases for the Catalog microservice are standard **CRUD** operations: listing products, retrieving a product by ID, creating a product, updating it, and deleting it. The REST API endpoints are designed around these operations, providing the interface through which other parts of the application interact with the Catalog microservice.

The following figure shows the Catalog microservice with its PostgreSQL backing service and its place within the overall eShop microservices architecture.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_1.png)<br>
**Figure 6.1 – Architecture diagram showing Catalog and Basket microservices, PostgreSQL, Redis, RabbitMQ, and WebApp frontend**

With this broader context in place, we can look more closely at the domain elements that underpin the Catalog microservice. The domain elements include the product model, its use cases, the REST API endpoints through which those use cases are exposed, and the PostgreSQL database in which product data is stored.

The development process begins with the `Product` domain entity:

```cs
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = default!;
    public string Description { get; set; } = default!;
    public decimal Price { get; set; }
    public string ImageUrl { get; set; } = default!;
}
```

This class captures the core information required to represent a product in the Catalog. In addition to the entity itself, the domain should account for a product price change event, which can be used to trigger an integration event when a product's price is updated.

To work with these products, the Catalog microservice exposes REST API endpoints for the following CRUD operations:

1. Use `HTTP GET` on `/products` to list all products.
2. Use `HTTP GET` on `/products/{id}` to fetch a specific product.
3. Use `HTTP POST` on `/products` to create a new product.
4. Use `HTTP PUT` on `/products/{id}` to update a product.
5. Use `HTTP DELETE` on `/products/{id}` to remove a product.

The Catalog microservice stores its product data in a PostgreSQL relational database. You will use the Entity Framework Core **code-first approach** to map the domain model to the database schema and manage schema changes through migrations. The code-first approach keeps the database structure aligned with the application's domain entities as the microservice evolves.

With the domain model, use cases, API surface, and database requirements established, you can now turn to the technical analysis of the Catalog microservice, where you will examine the architecture, patterns, libraries, and project organization used to implement these requirements.

# Technical analysis of the Catalog microservice

In this section, you will examine the application architecture style and the patterns and libraries you will use throughout development. You can now decide how to structure the Catalog microservice in code.

## N-layer architecture pattern

For this implementation, you will use a classical **n-layer architecture**, an architectural approach that separates an application into logical layers, with each layer responsible for a specific set of concerns. The *n* indicates that the architecture can contain any number of layers; in our Catalog microservice, we will use four: domain, data access, business logic, and presentation.

* The **domain layer** stores and handles domain entities and domain events, representing the microservice's main domain.
* The **data access layer** manages interaction with the database or other storage systems, performing CRUD operations.
* The **business logic layer** processes the application's core business logic and rules, implementing business rules and acting as a bridge between the presentation and data access layers.
* The **presentation layer** displays data to users and captures user input as the front-end.

Splitting your code into these layers makes it easier to maintain and scale your microservices.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_2.png)<br>
**Figure 6.2 – Four-layer architecture of the Catalog microservice**

## Fundamental patterns and principles

We'll follow the "keep it simple" principle. We will keep the implementation deliberately simple rather than introducing additional architectural patterns unnecessarily. We'll rely on a small set of fundamental ASP.NET Core and Entity Framework Core patterns, together with Aspire integrations and orchestration:

* **Dependency injection in ASP.NET Core**, which supplies dependencies to classes rather than requiring them to create or hard-code those dependencies.

* **Minimal APIs and routing in ASP.NET Core**, which provide a lightweight way to define and handle HTTP endpoints.

* **The Entity Framework Core ORM pattern**, which abstracts database interactions and lets you work with database objects using high-level code.

To support this architecture, we will use Aspire hosting packages to orchestrate the distributed application and provision PostgreSQL, together with `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL` as the client integration that connects the Catalog microservice to PostgreSQL through Entity Framework Core.

With the architecture and supporting technologies in place, the next step is to organize the implementation so that each responsibility has a clear home in the codebase.

## Project folder structure

The Catalog microservice project will be organized into four main folders: `Models`, `Data`, `Services`, and `Endpoints`, each corresponding to a specific responsibility within the microservice architecture:

* The `Models` folder contains your domain entities and data Transfer objects (**DTOs**). For the Catalog microservice, you will create product domain models here.

* The `Data` folder includes the database context object, which in this case is `ProductDbContext`. This folder also contains database migrations, allowing you to manage schema changes over time.

* The `Services` folder is where you implement business logic. You will create the product service and any related business logic classes in this folder.

* The `Endpoints` folder contains the minimal API endpoints that interact with the service layer. Here, you will define `Product` endpoints and expose CRUD **HTTP** endpoints for your Catalog microservice.

  ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_3.png)<br>
  **Figure 6.3 – Solution explorer view showing the Catalog microservice organized into Models, Data, Services, and Endpoints folders**

The folder structure gives each layer a clear place in the codebase. With that organization defined, we can now create the Catalog microservice and connect it to the Aspire orchestration environment.

# Setting up the Catalog microservice with Aspire orchestration

In this section, you will create the Catalog microservice as an ASP.NET Core Web API and add it to the Aspire orchestration environment. You will then examine how the generated project is connected to `ServiceDefaults` and `AppHost`, run the distributed application, and verify that the Catalog service is available through the **Aspire dashboard**.

## Creating the Catalog Web API project

Let's start by creating the Catalog microservice project:

1. In Visual Studio, go to your solution (`eshop‑distributed`), right select the `services` folder to open the context menu.

2. Select **Add** | **New Project** from the menu.

3. From the **Add a new project** dialog, choose the **ASP.NET Core Web API** template to represent your microservice.

4. Select the **Next** button.

5. In the **Configure your new project** window, enter the project name as `Catalog`.

6. Select **Next** to continue to the **Additional information** screen.

   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_4.png)<br>
   **Figure 6.4 – Additional information screen**

7. In the **Additional information** window, leave most configurations at their defaults:
   * **Framework**: **.NET 10.0 (Long Term Support)**
   * **Authentication type**: **None**
   * **Configure for HTTPS**: **Checked**
   * **Enable container support**: **Unchecked**

   Make sure to check **Enlist in Aspire orchestration** at the bottom.

8. Select the **Create** button to generate the Catalog microservice project under the `services` folder

Once the project is created, open the Catalog project file by double clicking on it. You will see that Visual Studio has added a reference to the `ServiceDefaults` project.

```csproj
<ItemGroup>
<ProjectReference Include="..\ServiceDefaults\ServiceDefaults.csproj" />
</ItemGroup>
```

This reference gives the Catalog microservice access to the common configuration used across the distributed application, including service discovery and shared operational defaults.

Next, go to the `Program.cs` file of the Catalog microservice. You will see the typical ASP.NET Web API template, exposing a `"/weatherforecast"` endpoint with `MapGet`.

```cs
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();
// Add services to the container.
var app = builder.Build();
app.MapDefaultEndpoints();
// Configure the HTTP request pipeline.
app.UseHttpsRedirection();
var summaries = new[]
{
    "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm",
    "Balmy", "Hot", "Sweltering", "Scorching"
};
app.MapGet("/weatherforecast", () =>
{
    var forecast = Enumerable.Range(1, 5).Select(index =>
    new WeatherForecast
    (
        DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
        Random.Shared.Next(-20, 55),
        summaries[Random.Shared.Next(summaries.Length)]
    ))
    .ToArray();
    return forecast;
});
app.Run();
record WeatherForecast(DateOnly Date, int TemperatureC, string? Summary);
```

Because the project is integrated with Aspire, you will also see the following calls:

```cs
builder.AddServiceDefaults();
```

and:

```cs
app.MapDefaultEndpoints();
```

`AddServiceDefaults` applies the common service configuration, while `MapDefaultEndpoints` registers the standard endpoints provided through ServiceDefaults.

These two **extension methods** from Aspire `ServiceDefaults` ensure that the Catalog microservice has consistent features.

## Registering the Catalog project in AppHost

After understanding the `Program.cs` file of your Catalog microservice, you can move to the orchestrator part, which is the application host under the `Aspire` folder. Because you selected **Enlist in Aspire orchestration** when creating the Catalog project, the project is automatically added under your `AppHost` project for the Catalog microservice. Also, double-clicking the `AppHost` project shows that it automatically gets a reference from the Catalog microservice. All of this is handled by Aspire when enlisting your Catalog microservice during configuration.

If you open the `Program.cs` file in `AppHost`, you will see that your Catalog microservice is registered here with the name `"catalog"` so that it is discoverable by other microservices in the Aspire distributed architecture.

The following code in `AppHost`'s `Program.cs` demonstrates how the Catalog microservice project is added to the distributed application builder:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// add projects and cloud-native backing services here
builder.AddProject<Projects.Catalog>("catalog");
// add projects and cloud-native backing services here
builder.Build().Run();
```

The `AppHost` project file includes a project reference to the Catalog microservice:

```csproj
<ItemGroup>
<ProjectReference Include="..\Catalog\Catalog.csproj" />
</ItemGroup>
```

Let's now run the `AppHost` project. Running the AppHost project will start the distributed application, including one microservice, which is the Catalog microservice. Running the project opens your Aspire dashboard as well. In the **Resources** view, you can see the `catalog` project running. You can also see the endpoint for the service.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_5.png)<br>
**Figure 6.5 – Resources view showing the Catalog microservice endpoint**

If you open the service endpoint directly, the browser displays a *page**not**found* response because no endpoint is mapped to the root URL. To verify that the Catalog microservice is running correctly, append `/weatherforecast` to the service URL and navigate to that endpoint. The returned response confirms that the microservice is running successfully.

With the Catalog microservice now running under Aspire orchestration, you are ready to replace the default Web API functionality with the domain model and application logic needed for the Catalog service.

## Creating the Product domain model

As mentioned earlier in the chapter, to keep the Catalog microservice organized and maintainable, we use the classical *n*-layer architecture, and the first layer we will implement is the **domain layer**, which contains the domain entities and events that represent the core business concepts of the microservice.

Let's begin:

1. Open Visual Studio and navigate to the Catalog microservice project under the `services` folder.
2. Right-click the Catalog project and add a new folder (**Add** | **New Folder**) named `Models`.
3. In the `Models` folder, you will create your first domain model, which is the `Product` domain model. Add a new class file named `Product.cs`.
4. Define the `Product` domain entity class with the following members: `Integer Id`, `String Name`, `String Description`, `Decimal Price`, and `String ImageUrl`.

The following code defines the `Product` entity in the domain layer:

```cs
namespace Catalog.Models;
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = default!;
    public string Description { get; set; } = default!;
    public decimal Price { get; set; }
    public string ImageUrl { get; set; } = default!;
}
```

After adding the `Product` domain entity to the `Models` folder, you have completed the first layer of the architecture. The next step is to build the data layer. Before doing so, however, you need to configure the Catalog microservice's **backing service**: a **PostgreSQL** relational database. Because the data layer relies on Entity Framework Core for persistence, establishing this PostgreSQL connection in Aspire first ensures that your `ProductDbContext` has a target database to bind to.

# Configuring PostgreSQL as the Catalog backing service

In this section, you will configure PostgreSQL as the backing service for the Catalog microservice using Aspire. Before setting it up, it is useful to understand the two types of Aspire integrations involved.

Aspire provides two main types of integrations for activating and connecting backing services from your microservices: **hosting integrations** and **client integrations**.

Hosting integrations are added to the AppHost project and define resources such as databases, caches, and message queues within your distributed application that Aspire provisions or references. Client integrations, on the other hand, are added to consumer projects, such as the Catalog Web API, and configure those projects to connect to and use the resources defined by the AppHost.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_6.png)<br>
**Figure 6.6 – Hosting versus client integrations**

For the Catalog microservice, we will use `Aspire.Hosting.PostgreSQL` (**hosting integration**) in the `AppHost` project to configure the PostgreSQL resource and `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL` (**client integration**) in the Catalog project to connect to it through Entity Framework Core.

While hosting and client integrations complement each other, they are not tightly coupled. The hosting integration makes resource configuration, including connection strings, available to projects that reference the resource, while the client integration uses that configuration to establish the connection from the consuming application.

For example, the following code configures a Redis container named `cache` in the AppHost project through a hosting integration:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Hosting integration call:
var cache = builder.AddRedis("cache");
// This sets up a Redis container named "cache"
```

The corresponding client integration in a .NET project can then use the resource name to connect to the distributed cache. The following figure illustrates how the hosting integration in the AppHost and the client integration in the consuming project work together.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_7.png)<br>
**Figure 6.7 – Hosting and client integrations in Aspire, showing how configuration flows from the AppHost to a consuming project**

With this distinction in mind, you can now configure PostgreSQL as the backing service for the Catalog microservice. This involves the following steps:

1. In **Solution Explorer**, right-click on **Dependencies** in your `AppHost` project.
2. Select **Add Aspire package** from the context menu.
3. In the Aspire wizard that pops up, search for `Aspire.Hosting.PostgreSQL`.
4. Select **Install**
5. Similarly, in the Catalog microservice Web API project, install the `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL` NuGet package as your client integration.
6. Register the client integration in your `Program.cs` file to activate your `CatalogDbContext`.
7. Develop your data layer in the Catalog microservice using the `DbContext` object to retrieve and manage data from the PostgreSQL database.

With Aspire, backing services such as databases, caches, and message queues can be declared and orchestrated as part of the distributed application. The `AppHost` project provides an **infrastructure-as-code** approach in which you define the required services, while Aspire manages their provisioning and orchestration.

With the integration model established, you are now ready to add PostgreSQL as the backing service for the Catalog microservice in the `AppHost` project.

# Adding PostgreSQL to the AppHost

To add PostgreSQL as a backing service for your Catalog microservice, you will use Aspire's infrastructure as code approach to provision and configure a PostgreSQL container directly from your `AppHost` project. This process involves installing the necessary Aspire hosting packages, updating your project file, and defining the backing service in your AppHost's `Program.cs`.

To add PostgreSQL to your `AppHost` project, you need to do the following:

1. Right-click the **Dependencies** node under your `AppHost` project in **Solution Explorer**.
2. Select the **Add Aspire package** option to filter and display only the hosting integrations available for your AppHost project.

   If the list takes too long to load, try repeating the process(right-click on **Dependencies** and select on the **Add Aspire package** option).
3. In the **NuGet Package Manager**, search for `Aspire hosting PostgreSQL` or paste `Aspire.Hosting.PostgreSQL` into the search bar to locate the required NuGet package.

   You will see a list of available hosting integrations, including `Aspire.Hosting.PostgreSQL` for PostgreSQL support in Aspire.

The following figure shows the **NuGet Package Manager** with the search filter applied for Aspire hosting integrations.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_8.png)<br>
**Figure 6.8 – NuGet Package Manager displaying hosting integration packages, including Aspire.Hosting.PostgreSQL, Redis, SqlServer, and others**

3. After locating `Aspire.Hosting.PostgreSQL`, select it and install it under your `AppHost` project.
4. Once the package is installed, double-click your `AppHost` project file to confirm that `Aspire.Hosting.PostgreSQL` is listed as a package reference.

The following code block shows the relevant section of the `AppHost` project file with the PostgreSQL package reference included:

```csproj
<ItemGroup><PackageReference Include="Aspire.Hosting.PostgreSQL" Version="13.0.0" />
</ItemGroup>
<ItemGroup>
<ProjectReference Include="..\Catalog\Catalog.csproj" />
</ItemGroup>
```

After confirming the package installation, open the `Program.cs` file under your `AppHost` project. Here, you will define your backing services and projects.

The initial `Program.cs` file contains a placeholder for backing services and adds the Catalog project:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Backing Services
builder.AddProject<Projects.Catalog>("catalog");
builder.Build().Run();
```

## Connecting the Catalog microservice to PostgreSQL

You will now update this file to define your PostgreSQL container and database as backing services, and then connect your Catalog microservice to these services.

First, add a section for backing services and another for projects to keep your configuration organized. You will activate your backing services before creating and connecting your projects.

Begin by creating the PostgreSQL resource:

```cs
var postgres = builder
    .AddPostgres("postgres")
    .WithPgAdmin()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

In the code, the `AddPostgres` method tells Aspire to spin up a PostgreSQL container named `postgres`. The `WithPgAdmin` extension method adds the optional `pgAdmin` UI tool for managing your PostgreSQL instance. The `WithDataVolume` method ensures that a Docker volume is created for data persistence. The `WithLifetime(ContainerLifetime.Persistent)` method sets the container's lifetime to persistent, so data is retained across container restarts and the container remains running even if you close or restart your solution.

With the PostgreSQL resource defined, make it available to the Catalog microservice. Create a database named `catalogdb` within the PostgreSQL container:

```cs
var catalogDb = postgres.AddDatabase("catalogdb");
```

After defining your backing services, you will add your Catalog microservice project and connect it to the backing database using the `WithReference` and `WaitFor` extension methods:

```cs
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WaitFor(catalogDb);
```

Here, `WithReference(catalogDb)` injects the connection string for the `catalogDB` database into your Catalog microservice, and `WaitFor(catalogDb)` ensures that the Catalog microservice waits for the PostgreSQL database to be ready before starting.

The complete `AppHostProgram.cs` file now looks like this:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Backing Services
var postgres = builder
    .AddPostgres("postgres")
    .WithPgAdmin()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var catalogDb = postgres.AddDatabase("catalogdb");
// Projects
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WaitFor(catalogDb);
builder.Build().Run();
```

This configuration enables you to provision a PostgreSQL container and database as backing services and connect your Catalog microservice to them using Aspire's infrastructure as code approach.

Several important points need to be reiterated about how Aspire handles backing service references for your Catalog microservice. The line `var catalogDb = postgres.AddDatabase("catalogdb");` creates the PostgreSQL database automatically when the PostgreSQL server becomes ready. It also defines a database resource and provides the connection information that the Catalog microservice needs. The `.WithReference(catalogDb)` extension method makes this connection information available to the Catalog microservice through an environment variable, ensuring that it receives the correct connection string for `catalogdb`. The `.WaitFor(catalogDb)` extension method ensures that the PostgreSQL database resource is ready before the Catalog microservice starts, helping to prevent startup race conditions.

## Running and inspecting the backing service

Before running the AppHost project to activate and spin up the backing services (PostgreSQL database and PG admin), make sure Docker Desktop is running on your machine.

Once Docker Desktop is started, you can right-click the `AppHost` project, set it as the **startup project**, and run it to initialize your distributed environment.

When you run the AppHost project, your backing services and the Catalog microservice are started together in the distributed environment. The **Aspire dashboard** displays the resources in the distributed application, including the PostgreSQL container, `catalogdb`, pgAdmin, and the Catalog microservice.

Once everything is running, the Catalog microservice receives the injected environment variable for the CatalogDB connection string. This environment variable contains the host, port, username, password, and database name for connecting to the PostgreSQL instance.

The following code in your `AppHostProgram.cs` file is responsible for injecting the CatalogDB connection string as an environment variable into the Catalog microservice:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Backing Services
var postgres = builder
    .AddPostgres("postgres")
    .WithPgAdmin()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var catalogDb = postgres.AddDatabase("catalogdb");
// Projects
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WaitFor(catalogDb);
builder.Build().Run();
```

This setup allows the Catalog microservice to communicate with and retrieve data from the PostgreSQL container using the injected connection string.

You can verify the environment variables by opening the Catalog microservice in Visual Studio, navigating to the **Environment variables** section, and inspecting the CatalogDB connection string using the **text visualizer**. This confirms that the connection string is correctly injected.

To further inspect your distributed environment, open the **Aspire dashboard** and select the **endpoint** for PG admin. This launches the PG admin UI running in a container within your distributed environment.

In the UI, you can expand the **Servers** option in PG admin to see that the PostgreSQL container is created successfully. However, if you expand **Databases**, you should now see the `catalogdb` database because Aspire creates it automatically when the PostgreSQL server becomes ready. The database is initially empty; Entity Framework Core migrations will create and update the application schema, which we will cover in the next steps.

# Configuring the PostgreSQL client integration

The next step is to focus on client integration for the Catalog microservice, allowing it to connect to the PostgreSQL database using Entity Framework Core. First, you will need to install the necessary `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL` package in your Catalog microservice project to enable this integration. This package enables you to easily register your Entity Framework Core DB context with Aspire integrations, automatically utilizing environment variables for connection strings and providing optional built-in resilience and logging features that align with Aspire's service defaults.

You can search for the `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL` package in the **NuGet Package Manager** and install it into your Catalog microservice project.

The following screenshot shows the **NuGet Package Manager** with the `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL` package selected for installation.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_9.png)<br>
**Figure 6.9 – NuGet Package Manager with Aspire.Npgsql.EntityFrameworkCore.PostgreSQL selected for installation**

After installing the package, you can verify its presence in your Catalog project file. The `.csproj` file should now include a `PackageReference` for `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL` with the correct version.

The following code shows the updated `Catalog.csproj` file with the package reference:

```csproj
<Project Sdk="Microsoft.NET.Sdk.Web">
<PropertyGroup><TargetFramework>net10.0</TargetFramework>
<Nullable>enable</Nullable>
<ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
<ItemGroup><PackageReference Include="Aspire.Npgsql.EntityFrameworkCore.PostgreSQL" Version="13.0.0" />
</ItemGroup>
<ItemGroup>
<ProjectReference Include="..\ServiceDefaults\ServiceDefaults.csproj" />
</ItemGroup>
</Project>
```

This package provides extension methods to register your DB context with Aspire, automatically fetching the connection string for CatalogDB and connecting it to your `ProductDbContext`. It also registers `ProductDbContext` in ASP.NET Core's dependency injection container, allowing you to inject and use it for CRUD operations at the database level.

Before registering `ProductDbContext` in `Program.cs`, first create the Catalog data layer and the `ProductDbContext` class. We will return to the registration step immediately afterward.

# Creating the Catalog data layer

According to the n-layer architecture, you have already developed the `Models` folder and `Product` domain model. Now, you will need to create a `Data` folder and add the `ProductDbContext` class to interact with the PostgreSQL database.

First, let's create the `ProductDbContext` class:

1. Open Visual Studio and go to the `Catalog` microservice project.
2. Right-click the project and select **Add** | **New Folder**. Name the folder `Data`.
3. Now, right-click the `Data` folder and select **Add** | **Class**. Name the class `ProductDbContext`.

We define the `ProductDbContext` class as follows, inheriting from `DbContext` and exposing `DbSet<Product>` for CRUD operations:

```cs
using Catalog.Models;
using Microsoft.EntityFrameworkCore;
namespace Catalog.Data;
public class ProductDbContext : DbContext
{
    public ProductDbContext(DbContextOptions<ProductDbContext> options)
    : base(options) { }
    public DbSet<Product> Products => Set<Product>();
}
```

`ProductDbContext` inherits from Entity Framework Core's DbContext and exposes a `DbSet<Product>` named `Products`. Through this context, the application can query and persist `Product` entities in PostgreSQL.

After developing the `ProductDbContext`, you are ready to register it in your Catalog microservice project and use it for database operations.

To make the required namespaces available throughout the Catalog microservice, add a new C# class file named `GlobalUsings.cs` to the root of the Catalog project. Open the file, delete any default boilerplate, and add the global `using` statements needed across your project. For example:

```cs
global using Catalog.Models;
global using Microsoft.EntityFrameworkCore;
```

Defining these shared namespaces here eliminates the need to repeat the same `using` statements at the top of every individual file.

To configure the global usings and register `ProductDbContext`, follow these steps:

4. In the Catalog project, add a `GlobalUsings.cs` file if one does not already exist.
5. Add the `Catalog.Data` namespace to `GlobalUsings.cs`.
6. Move the `Microsoft.EntityFrameworkCore` using statement from `ProductDbContext.cs` to `GlobalUsings.cs`.

Before moving the namespace imports, `ProductDbContext.cs` includes the following `using` statements:

```cs
using Catalog.Models;
using Microsoft.EntityFrameworkCore;
```

Create or update `GlobalUsings.cs` with the following namespaces:

```cs
global using Catalog.Models;
global using Microsoft.EntityFrameworkCore;
global using Catalog.Data;
```

Now, return to `Program.cs` and register `ProductDbContext` after `AddServiceDefaults()` using the following line:

```cs
builder.AddNpgsqlDbContext<ProductDbContext>(connectionName: "catalogdb");
```

This line registers `ProductDbContext` and connects it to the `CatalogDb` using the environment variable connection setting. When you reference CatalogDb in `Program.cs`, the connection string is injected as an environment variable, such as:

```cs
ConnectionStrings__catalogdb
Host = localhost; Port = 58927; Username = postgres; Password = (zNZ~UvXD~63jnkMhsP2gH; Database = catalogdb
```

This setup ensures that `ProductDbContext` is registered and ready to perform CRUD operations over the database.

Aspire orchestration injects shared configuration and service discovery through `ServiceDefaults` and environment variables.

The Catalog project requires two NuGet packages for its data layer: the Aspire PostgreSQL client integration package for connecting `ProductDbContext` to `catalogdb`, and the Entity Framework Core tools package for creating and managing migrations. The relevant package references in `Catalog.csproj` are as follows::

```cs
<PackageReference Include="Aspire.Npgsql.EntityFrameworkCore.PostgreSQL" Version="13.0.0" /><PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="10.0.0">
<PrivateAssets>all</PrivateAssets>
<IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
</PackageReference>
```

With `ProductDbContext` registered, you are now ready to create the Catalog database schema using Entity Framework Core migrations.

# Creating the Entity Framework Core migration

To generate the initial migration for your Entity Framework Core setup in Visual Studio, you need to use the **Package Manager Console** (can search for it using the **Search** bar). This allows you to scaffold the migration files that define how your database schema should be created or updated.

1. Open the **Package Manager Console** window in Visual Studio.

2. Right-click the `Catalog` microservice project and select **Set as Startup Project**. This ensures that migration commands target the correct project.

3. In the **Package Manager Console**, set the **Default Project** dropdown to `services\Catalog`.

4. Run the following command to create the initial migration and specify the output directory for the migration files:

   ```ps1
   Add-Migration InitialCreate -OutputDir Data/Migrations -Project Catalog
   ```

   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_10.png)<br>
   **Figure 6.10 – Package Manger Console with default project set to services/Catalog and command to create initial migration**

This command creates a new migration named `InitialCreate` in the `Data/Migrations` folder of your Catalog microservice project.

After running the command, you will see output indicating that the build started and succeeded, and the migration files are generated.

**EF Core** generates the migration from the `ProductDbContext` model you created earlier.

Once the migration is created, you will find a new folder named `Migrations` under the `Data` directory. Inside, you will see a migration class (for example, `20250210104238_InitialCreate.cs`) that contains the logic for creating and dropping the `Products` table.

The `Up` method in the migration class defines the schema for the `Products` table:

```cs
protected override void Up(MigrationBuilder migrationBuilder)
{
    migrationBuilder.CreateTable(
        name: "Products",
        columns: table => new
        {
            Id = table.Column<int>(type: "integer", nullable: false)
            .Annotation("Npgsql:ValueGenerationStrategy",
                NpgsqlValueGenerationStrategy.IdentityByDefaultColumn),
            Name = table.Column<string>(type: "text", nullable: false),
            Description = table.Column<string>(type: "text", nullable: false),
            Price = table.Column<decimal>(type: "numeric", nullable: false),
            ImageUrl = table.Column<string>(type: "text", nullable: false)
        },
        constraints: table =>
        {
            table.PrimaryKey("PK_Products", x => x.Id);
        });
}
```

The `Down` method provides the logic to drop the `Products` table if you need to revert the migration:

```cs
protected override void Down(MigrationBuilder migrationBuilder)
{
    migrationBuilder.DropTable(
    name: "Products");
}
```

## Applying migrations and seeding data

You now have two options for applying this migration and creating the database schema in your PostgreSQL container.

The first is to run the following command in the **Package Manager Console** to apply the migration and create the database schema and `Products` table:

```ps1
Update-Database
```

This approach is manual and suitable for one-time or local development use.

The other method is more automated. Instead of running migration commands manually, you can configure your Catalog microservice to automatically apply migrations at application startup. This is the preferred approach for distributed environments, ensuring your database schema is always up to date when the microservice runs.

To automate Entity Framework Core migrations and seed your PostgreSQL database at application startup, create an extension method and a data seeder class in your Catalog microservice.

1. Right-click the `Data` folder in your Catalog project, select **Add**, then **New Item**, and create a new C# class named `Extensions.cs`.

2. In `Extensions.cs`, define a static class and add a static extension method called `UseMigration` for the `WebApplication` type. This method will handle both migration and seeding logic.

   The following is the code for creating the `Extensions` class and the `UseMigration` extension method:

   ```cs
   namespace Catalog.Data;
   public static class Extensions
   {
       public static void UseMigration(this WebApplication app)
       {
           using var scope = app.Services.CreateScope();
           var context = scope.ServiceProvider.GetRequiredService<ProductDbContext>();
           context.Database.Migrate();
           DataSeeder.Seed(context);
       }
   }
   ```

3. Next, implement a `DataSeeder` class within the same file (or separately, as preferred). This class provides a static `Seed` method that checks whether any products exist in the database and, if not, adds a predefined set of products.

   The following code defines the `DataSeeder` class and its methods:

   ```cs
   public class DataSeeder
   {
       public static void Seed(ProductDbContext dbContext)
       {
           if (dbContext.Products.Any())
           return;
           dbContext.Products.AddRange(Products);
           dbContext.SaveChanges();
       }
       public static IEnumerable<Product> Products =>
        [
           new Product { Name = "Solar Powered Flashlight", Description = "A fantastic product for outdoor adventures.", Price = 19.99M, ImageUrl = "https://example.com/flashlight.jpg" },
           new Product { Name = "Hiking Poles", Description = "Ideal for camping and hiking trips", Price = 29.99M, ImageUrl = "https://example.com/hikingpoles.jpg" },
           new Product { Name = "Outdoor Rain Jacket", Description = "This product will keep you warm and dry.", Price = 49.99M, ImageUrl = "https://example.com/rainjacket.jpg" },
           new Product { Name = "Survival Kit", Description = "A must-have for any outdoor adventurer!", Price = 39.99M, ImageUrl = "https://example.com/survivalkit.jpg" },
           new Product { Name = "Outdoor Backpack", Description = "This backpack is perfect for carrying your gear.", Price = 59.99M, ImageUrl = "https://example.com/backpack.jpg" },
           new Product { Name = "Camping Cookware", Description = "This cookware set is ideal for cooking outdoors.", Price = 24.99M, ImageUrl = "https://example.com/cookware.jpg" },
   ```

   ```cs
           new Product { Name = "Camping Stove", Description = "This stove is perfect for cooking outdoors.", Price = 34.99M, ImageUrl = "https://example.com/stove.jpg" },
           new Product { Name = "Camping Lantern", Description = "This lantern is perfect for lighting your campsite.", Price = 14.99M, ImageUrl = "https://example.com/lantern.jpg" },
           new Product { Name = "Camping Tent", Description = "This tent is perfect for camping trips.", Price = 99.99M, ImageUrl = "https://example.com/tent.jpg" }
       ];
   }
   ```

4. To activate the migration and seeding logic, call the `UseMigration` extension method in your `Program.cs` file, after configuring the HTTP request pipeline.

   The following code shows where to add the `UseMigration` call in `Program.cs`:

   ```cs
   var builder = WebApplication.CreateBuilder(args);
   // Add services to the container.
   builder.AddServiceDefaults();
   builder.AddNpgsqlDbContext<ProductDbContext>(connectionName: "catalogdb");
   var app = builder.Build();
   // Configure the HTTP request pipeline.
   app.MapDefaultEndpoints();
   app.UseMigration();
   app.UseHttpsRedirection();
   ```

   By adding `app.UseMigration();` after mapping default endpoints, you ensure that migrations are applied and the database is seeded with initial data every time the Catalog microservice starts.

The **Solution Explorer** in Visual Studio shows the new `Extensions.cs` file under the `Data` folder, alongside your migrations and `ProductDbContext` class.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_11.png)<br>
**Figure 6.11 – Solution Explorer structure**

To automate database migration and seeding on application startup, you use an extension method in Visual Studio that calls the `context.Database.Migrate()` method. This method is synchronous and will attempt to connect to your PostgreSQL database every time the Catalog microservice starts. Because the Catalog project waits for the PostgreSQL database resource to become ready before it starts, the migration can run against an available database rather than relying on a restart after an initial connection failure.

You are encouraged to use hosted or background services for migration operations in production scenarios, and to wrap migration logic in an environment check (such as `if (app.Environment.IsDevelopment())`) to restrict auto-migration to development environments. For simplicity and testing purposes, in this example, the migration is triggered unconditionally at startup.

## Verifying migrations, seeding, and persistence

To verify the setup, you build the entire solution (right-click the solution and select on **Build Solution**) and then run the distributed application using Aspire. Make sure Docker Desktop is running before you start the AppHost project. If you want to debug the migration process, you can set a breakpoint in the `UseMigration` method, but here you simply observe the application's behavior.

When you run the AppHost project, Aspire starts the backing services in dependency order. Because Catalog waits for `catalogdb`, it starts after the PostgreSQL database resource is ready. You can monitor this startup sequence in the **AppHost dashboard**.

If the Catalog microservice cannot connect to the database for another reason, the **AppHost dashboard** can show the service in a failed state, as in the following example.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_12.png)<br>
**Figure 6.12 – AppHost dashboard showing an example Catalog microservice database connection failure**

By selecting the **error indicator** (**1**), you will be able to access the structured logs, which show an error message indicating that a connection to the `'catalogdb'` database could not be established.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_13.png)<br>
**Figure 6.13 – Structured logs in AppHost showing a database connection error for the Catalog microservice**

With the AppHost dependency configured as shown earlier, Aspire starts the Catalog microservice after the PostgreSQL database resource is ready. The migration and seeding commands can then run during application startup. If you want to restrict migration to development environments, you can wrap the call in an environment check:

```cs
if (app.Environment.IsDevelopment())
app.UseMigration();
```

The `ServiceDefaults` project provides shared logging, health checks, telemetry, and resilience defaults for the Catalog microservice. Startup ordering for the database dependency is controlled by AppHost through `WaitFor(catalogDb)`.

Once the migration and seeding complete successfully, the Catalog microservice starts up without errors, and your database is ready for use.

When your application starts, it applies the pending migration and creates the `Products` table by running the `Up` method in your migration. This ensures that the required database schema changes are applied at startup. You can see the Catalog microservice applying these migrations in the application logs.

Additionally, `insert` commands are executed to seed the database with initial data during application startup. This seeding operation populates your tables with default entries so your application has data to work with immediately.

To verify the results, return to the **Resources** view and open **pgAdmin** by clicking its endpoint. **pGAdmin** is the management tool for the PostgreSQL database.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_14.png)<br>
**Figure 6.14 – The pgAdmin dashboard interface with options to add a new server or configure pgAdmin**

If you expand `Servers`, you will see the PostgreSQL database container. Expanding **Databases** you will see that the `catalogdb` database has been created successfully as a result of your application's startup process.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_15.png)<br>
**Figure 6.15 – The catalogdb database is visible under the Databases node in pgAdmin, confirming its creation**

Next, if you expand `catalogdb`, then navigate to `Schemas` | `public` | `Tables`. Here, you will find the `Products` table, which was created by the migration. Right-click on the `Products` option, select **Scripts**, and run a **SELECT** script to view its contents. This confirms that the data seeding operation has completed successfully.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_16.png)<br>
**Figure 6.16 – The Products table in pgAdmin displays nine seeded rows with columns Id, Name, Description, Price, and ImageUrl**

You will see nine rows in the `Products` table, indicating that the seeding process inserted the expected data at application startup. You will also notice the `__EFMigrationsHistory` table, which tracks which migrations have been applied.

If you stop your application and restart it, the Catalog microservice will check the migrations history table on startup. Since the migrations have already been applied, it will not attempt to re-apply them. You can confirm this by checking the structured logs for the Catalog microservice, where you will see that no new migrations are executed if they already exist.

This persistence across application restarts is achieved by configuring your PostgreSQL container in `AppHost` with a data volume and setting the container lifetime to persistent. The following code in your `AppHost Program.cs` file demonstrates these settings:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Backing Services
var postgres = builder
    .AddPostgres("postgres")
    .WithPgAdmin()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var catalogDb = postgres.AddDatabase("catalogdb");
// Projects
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WaitFor(catalogDb);
builder.Build().Run();
```

By using a data volume and persistent lifetime, your database schema and data remain intact even if you stop and restart your solution. This setup ensures that your Entity Framework Core migrations are applied automatically, your seeded data is present in the PostgreSQL database, and the restart behavior is reliable and graceful.

# Implementing the Product service layer

With the PostgreSQL database, migrations, and seeded data now persisting across application restarts, the Catalog data layer is ready. The next step is to build the service and endpoint layers that expose product operations through the Catalog microservice.

## Creating the Catalog service layer

As you might recall, the Catalog project is organized into four main folders: `Models`, `Data`, `Services`, and `Endpoints`.

With the `Models` and `Data` layers already in place, the next step is to add the service layer for the Catalog microservice before moving to the HTTP endpoints. The service layer will contain the operations used to retrieve, create, update, and delete products through `ProductDbContext`.

To implement the business logic for your Catalog microservice, we'll need to first create a `Services` folder. To do that, right select on the Catalog microservice and go to **Add** | **New Folder**. Name the folder `Services`. Then, create a `ProductService` class inside this `Services` folder. We will write the business logic inside this class.

The following code creates an empty `ProductService` class in the `Catalog.Services` namespace:

```cs
namespace Catalog.Services;
public class ProductService
{
}
```

You inject `ProductDbContext` into the `ProductService` class using primary constructor syntax, which allows you to access the database context for CRUD operations:

```cs
namespace Catalog.Services;
public class ProductService(ProductDbContext dbContext)
{
}
```

To implement the create operation for products, add an asynchronous method that takes a `Product` entity as a parameter, adds it to the database, and saves the changes asynchronously:

```cs
namespace Catalog.Services;
public class ProductService(ProductDbContext dbContext)
{
    public async Task CreateProductAsync(Product product)
    {
        dbContext.Products.Add(product);
        await dbContext.SaveChangesAsync();
    }
}
```

We will expand this `ProductService` class with additional methods for updating, deleting, and retrieving products as you build out the Catalog microservice use cases.

To implement the update operation, add an `UpdateProductAsync` method that takes two `Product` parameters: the existing `Product` entity from the database (`updatedProduct`) and the new values (`inputProduct`). Update the properties of the existing entity with the new values, then call the update and save methods on the `DbContext`:

```cs
public async Task UpdateProductAsync(Product updatedProduct, Product inputProduct)
{
    // update product with new values
    updatedProduct.Name = inputProduct.Name;
    updatedProduct.Description = inputProduct.Description;
    updatedProduct.ImageUrl = inputProduct.ImageUrl;
    updatedProduct.Price = inputProduct.Price;
    dbContext.Products.Update(updatedProduct);
    await dbContext.SaveChangesAsync();
}
```

This approach allows you to keep your business logic in the services layer, separate from your data access and API endpoint logic.

To implement product queries using the `ProductDbContext` object, we will add methods to the `ProductService` class that handle retrieving products from the database. Begin by defining the `GetProductsAsync` method at the top of the `ProductService` class.

The following code defines the `GetProductsAsync` method, which loads all rows from the `Products` table and returns them as an `IEnumerable<Product>`:

```cs
public async Task<IEnumerable<Product>> GetProductsAsync()
{
    return await dbContext.Products.ToListAsync();
}
```

This method uses Entity Framework Core to asynchronously retrieve all products from the database.

Next, add the `GetProductByIdAsync` method to retrieve a single product by its primary key. This method accepts an integer id as a parameter and uses the `FindAsync` method for primary key lookups:

```cs
public async Task<Product?> GetProductByIdAsync(int id)
{
    return await dbContext.Products.FindAsync(id);
}
```

If the product exists, this method returns the product; otherwise, it returns null. You will use this lookup whenever an endpoint needs to work with an existing product.

Finally, we add the `DeleteProductAsync` method. It accepts an existing `Product` entity, removes it from the `Products` set, and saves the change:

```cs
public async Task DeleteProductAsync(Product deletedProduct)
{
    dbContext.Products.Remove(deletedProduct);
    await dbContext.SaveChangesAsync();
}
```

When you later implement the update and delete endpoints, first call `GetProductByIdAsync` to retrieve the existing tracked entity. If no product is found, the endpoint can return `404 Not Found` without calling `UpdateProductAsync` or `DeleteProductAsync`.

With these additions, your `ProductService` class now includes methods for reading (`GetProductsAsync` and `GetProductByIdAsync`), creating (`CreateProductAsync`), updating (`UpdateProductAsync`), and deleting (`DeleteProductAsync`) products. All business-related operations for products are encapsulated within this service class.

After implementing these methods, right-click the solution (`eshop‑distributed`) and build the entire solution to confirm that the build succeeds.

## Registering ProductService with dependency injection

We now need to register the `ProductService` class with the ASP.NET Core dependency injection container in the Catalog microservice before we can use it. To do this, open the Catalog project's `Program.cs` file and navigate to the section labeled **Add services to the container**.

To register your `ProductService` class with the ASP.NET Core dependency injection container, you need to add it to the services collection in your `Program.cs file`. Registering the service ensures that a new instance of `ProductService` is created for each HTTP request, following the scoped lifetime pattern commonly used in dependency injection.

The following code registers `ProductService` as a scoped service immediately after registering your `ProductDbContext`:

```cs
builder.Services.AddScoped<ProductService>();
```

This line tells the dependency injection container to instantiate `ProductService` once per HTTP request and dispose of it at the end of the request. The `ProductService` class itself injects `ProductDbContext`, which is also registered in the container. This means that when `ProductService` is created, `ProductDbContext` is automatically provided as a dependency.

The relevant section of `Program.cs`, where both `ProductDbContext` and `ProductService` are registered is as follows:

```cs
using Catalog.Services;
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<ProductDbContext>(connectionName: "catalogdb");
builder.Services.AddScoped<ProductService>();
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
app.UseMigration();
app.UseHttpsRedirection();
var summaries = new[]
{
    "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm", "Balmy",
    "Hot", "Sweltering", "Scorching"
};
app.MapGet("/weatherforecast", () =>
{
    var forecast = Enumerable.Range(1, 5).Select(index =>
    new WeatherForecast
     (
        DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
        Random.Shared.Next(-20, 55),
        summaries[Random.Shared.Next(summaries.Length)]
    ))
    .ToArray();
    return forecast;
});
```

You should move any using statements for `Catalog.Services` to your global usings file (`GlobalUsings.cs`) for clarity and maintainability.

Now that we have registered our `ProductService` successfully, we can inject it into our endpoint handlers to implement the business logic for your Catalog microservice.

# Creating the Product endpoints

The Catalog project uses minimal APIs to expose the product operations implemented in ProductService. To keep the endpoint definitions separate from the service and data layers, create an `Endpoints` folder in the Catalog project. In **Solution Explorer**, right-click the Catalog project and select **Add** | **New Folder**. Name the folder `Endpoints`. Then, create a `ProductEndpoints.cs` file inside this folder.

Begin by defining `ProductEndpoints` as a static class:

```cs
namespace Catalog.Endpoints
{
    public static class ProductEndpoints
    {
    }
}
```

Next, add a static extension method called `MapProductEndpoints` that registers all product-related endpoints with the application's HTTP request pipeline. Define a `MapProductEndpoints` as an extension method on `IEndpointRouteBuilder`:

```cs
public static void MapProductEndpoints(this IEndpointRouteBuilder app)
{
}
```

Within this method, use the `MapGroup` method to group all endpoints under the `"/products"` route.

```cs
var group = app.MapGroup("/products");
```

This creates a route group with `/products` as the common prefix. Any endpoint you define through `group` will therefore be exposed under the `/products` route. You can now add the CRUD endpoints to this group.

## Retrieving all products

We'll start by implementing the `GET` operation to retrieve all products. Inject `ProductService` to handle the business logic, and use the `GetProductsAsync` method to fetch the data. Return a `200 OK response` with the list of products.

```cs
// GET all
group.MapGet("/", async (ProductService service) =>
{
    var products = await service.GetProductsAsync();
    return Results.Ok(products);
})
.WithName("GetAllProducts")
.Produces<List<Product>>(StatusCodes.Status200OK);
```

This configuration names the endpoint "`GetAllProducts`" and specifies that it produce a list of `Product` objects with a 200 OK status code. When a request is sent to `GET /products/`, ASP.NET Core resolves `ProductService` from the dependency injection container. The service retrieves the products from the database, and the endpoint returns them with a `200 OK` response.

## Retrieving a product by ID

Here, we define the `GET` endpoint for retrieving a product by its ID, using the `ProductService` to fetch the product and returning either the product or a `404 Not Found` result:

```cs
// GET by ID
group.MapGet("/{id}", async (int id, ProductService service) =>
{
    var product = await service.GetProductByIdAsync(id);
    if (product is null) return Results.NotFound();
    return Results.Ok(product);
})
.WithName("GetProductById")
.Produces<Product>(StatusCodes.Status200OK)
.Produces(StatusCodes.Status404NotFound);
```

The `{id}` segment captures the product ID from the request URL. `GetProductByIdAsync` searches for the corresponding product. If no product is found, the endpoint returns `404 Not Found`; otherwise, it returns the product with `200 OK`.

## Creating a product

After defining the `GET by ID` operation, we'll add the `POST` endpoint to create a new product. This endpoint receives the product information from the request body, injects the `ProductService`, and calls the `CreateProductAsync` method. The response returns a `201 Created` status with the location of the new product and the product data:

```cs
// POST (Create)
group.MapPost("/", async (Product product, ProductService service) =>
{
    await service.CreateProductAsync(product);
    return Results.Created($"/products/{product.Id}", product);
})
    .WithName("CreateProduct")
    .Produces<Product>(StatusCodes.Status201Created);
```

The product information is supplied in the request body and bound to a `Product` object. `CreateProductAsync` adds the product to the database and saves the changes. The endpoint then returns `201 Created`, together with the location of the newly created product.

## Updating a product

We then implement the HTTP `PUT` operation to update an existing product. This endpoint requires the product ID as a route parameter and the updated product data in the request body. To handle the business logic, the endpoint uses the injected `ProductService.`

```cs
// PUT (Update)
group.MapPut("/{id}", async (int id, Product inputProduct, ProductService service) =>
{
    var updatedProduct = await service.GetProductByIdAsync(id);
    if (updatedProduct is null) return Results.NotFound();
    await service.UpdateProductAsync(updatedProduct, inputProduct);
    return Results.NoContent();
})
    .WithName("UpdateProduct")
    .Produces(StatusCodes.Status404NotFound)
    .Produces(StatusCodes.Status204NoContent);
```

Before updating the product, the endpoint retrieves the existing entity using `GetProductByIdAsync`. If the product does not exist, it returns `404 Not Found`. Otherwise, the existing entity and the new values are passed to `UpdateProductAsync`. A successful update returns `204 No Content`.

## Deleting a product

Lastly, we're going to expose the HTTP `DELETE` endpoint:

```cs
// DELETE
group.MapDelete("/{id}", async (
    int id,
    ProductService service) =>
{
    var deletedProduct =
        await service.GetProductByIdAsync(id);
    if (deletedProduct is null)
        return Results.NotFound();
    await service.DeleteProductAsync(deletedProduct);
    return Results.NoContent();
})
    .WithName("DeleteProduct")
    .Produces(StatusCodes.Status404NotFound)
    .Produces(StatusCodes.Status204NoContent);
```

The HTTP `DELETE` operation is exposed using the `MapDelete` method, mapped to the `/products/{id}` endpoint. In this method, you retrieve the product by ID from the database, then call `service.DeleteProductAsync` with the entity to remove it from the DB context and save the changes. The endpoint returns a `204 No Content` response to indicate successful deletion.

With this, your `ProductEndpoints` class now exposes all CRUD operations for the `Product` entity, completing the presentation layer for your Catalog microservice.

Defining the endpoints is not enough; you must also add them to the Catalog microservice's HTTP request pipeline.

# Registering the Product endpoints

To make the `Product` endpoints available, open the Catalog microservice's `Program.cs` file and add a call to the `MapProductEndpoints` extension method. This method is defined in the `Catalog.Endpoints` namespace and registers the product routes with the application.

Before adding the call in `Program.cs`, recall how the extension method is defined in `ProductEndpoints.cs`:

```cs
namespace Catalog.Endpoints;
public static class ProductEndpoints
{
    public static void MapProductEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/products");
        // GET all
        group.MapGet("/", async (ProductService service) =>
        {
            var products = await service.GetProductsAsync();
            return Results.Ok(products);
        })
        .WithName("GetAllProducts")
        .Produces<List<Product>>(StatusCodes.Status200OK);
        // GET by ID
        group.MapGet("/{id}", async (int id, ProductService service) =>
        {
            var product = await service.GetProductByIdAsync(id);
            if (product is null) return Results.NotFound();
            return Results.Ok(product);
        })
        .WithName("GetProductById")
        .Produces<Product>(StatusCodes.Status200OK)
        .Produces(StatusCodes.Status404NotFound);
        // POST (Create)
        group.MapPost("/", async (Product product, ProductService service) =>
        {
            await service.CreateProductAsync(product);
            return Results.Created($"/products/{product.Id}", product);
        })
        .WithName("CreateProduct")
        .Produces<Product>(StatusCodes.Status201Created);
        // PUT (Update)
        group.MapPut("/{id}", async (int id, Product inputProduct, ProductService service) =>
        {
            var updatedProduct = await service.GetProductByIdAsync(id);
            if (updatedProduct is null) return Results.NotFound();
            await service.UpdateProductAsync(updatedProduct, inputProduct);
            return Results.NoContent();
        })
        .WithName("UpdateProduct")
        .Produces(StatusCodes.Status404NotFound)
        .Produces(StatusCodes.Status204NoContent);
        // DELETE
        group.MapDelete("/{id}", async (int id, ProductService service) =>
        {
            var deletedProduct = await service.GetProductByIdAsync(id);
            if (deletedProduct is null) return Results.NotFound();
            await service.DeleteProductAsync(deletedProduct);
            return Results.NoContent();
        })
        .WithName("DeleteProduct")
        .Produces(StatusCodes.Status404NotFound)
        .Produces(StatusCodes.Status204NoContent);
    }
}
```

The `MapProductEndpoints` method groups all product-related endpoints under the `/products` route and registers handlers for the `GET`, `POST`, `PUT`, and `DELETE` operations.

To complete the registration, we need to add a call to `MapProductEndpoints` in your `Program.cs` file, ensuring that all `Product` endpoints are exposed as part of your Catalog microservice's HTTP **API**.

To configure the HTTP request pipeline for your Catalog microservice, you need to add the appropriate extension methods in your `Program.cs` file. This ensures that your `Product` endpoints are exposed and accessible.

The following code in `Program.cs` demonstrates how to set up the request pipeline, including the addition of the `MapProductEndpoints` extension method:

```cs
using Catalog.Endpoints;
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<ProductDbContext>(connectionName: "catalogdb");
builder.Services.AddScoped<ProductService>();
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
app.UseMigration();
app.MapProductEndpoints();
app.UseHttpsRedirection();
app.Run();
```

By calling `app.MapProductEndpoints();`, you expose all product-related endpoints for your Catalog microservice. This method groups the endpoints under the `/products` route and registers handlers for `GET`, `POST`, `PUT`, and `DELETE` operations.

You should also remove any obsolete or default endpoints that are no longer relevant to your Catalog microservice. For example, you can delete the `WeatherForecast` endpoint and its related code to keep your `Program.cs` file clear and concise.

To do this, select and remove the following code block from `Program.cs`:

```cs
var summaries = new[]
{
    "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm", "Balmy",
    "Hot", "Sweltering", "Scorching"
};
app.MapGet("/weatherforecast", () =>
{
    var forecast = Enumerable.Range(1, 5).Select(index =>
    new WeatherForecast
    (
        DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
        Random.Shared.Next(-20, 55),
        summaries[Random.Shared.Next(summaries.Length)]
    ))
    .ToArray();
    return forecast;
});
record WeatherForecast(DateOnly Date, int TemperatureC, string? Summary)
{
    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
}
```

After removing the `WeatherForecast` code, your `Program.cs` should look like this:

```cs
using Catalog.Endpoints;
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<ProductDbContext>(connectionName: "catalogdb");
builder.Services.AddScoped<ProductService>();
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
app.UseMigration();
app.MapProductEndpoints();
app.UseHttpsRedirection();
app.Run();
```

This streamlined setup ensures that only your Catalog microservice endpoints are exposed and that the HTTP request pipeline is configured according to your requirements.

You are now ready to test your Catalog microservice endpoints using the configured HTTP pipeline.

# Testing the endpoints

To enable testing and development of your Catalog microservice endpoints, we will use the `Catalog.http` file provided by ASP.NET Web API out-of-the-box. This file allows you to define and invoke HTTP requests directly within Visual Studio, making it easy to interact with your endpoints during development. You can access `Catalog.http` from **Solution Explorer** by expanding the Catalog project and opening the file directly.

## Preparing Catalog.http and starting the application

We will begin by defining the Catalog host address at the top of the `Catalog.http` file. This address is set to the endpoint you copy from the Aspire dashboard, ensuring that your requests target the correct running instance of the Catalog microservice. To get the endpoint for the Catalog microservice, right-click on **AppHost**, go to **Set as Startup Project**, and run the application once you confirm Docker Desktop is running. Copy the Catalog microservice endpoint.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_17.png)<br>
**Figure 6.17 – Copy the Catalog microservice endpoint**

The following code sets the Catalog host address to the local HTTPS endpoint:

```cs
@Catalog_HostAddress = http://localhost:5188
```

Replace the default weather forecast endpoint with your copied endpoint, as your Catalog microservice no longer exposes any weather-related endpoints. Instead, you focus on product-related endpoints.

To align with your `Product` endpoints, you update the Catalog host address to include the `/products` route, which matches the endpoint group defined in your `ProductEndpoints` class.

The updated Catalog host address is shown below:

```cs
@Catalog_HostAddress = https://localhost:7234/products
```

With the host address configured, replace the default `WeatherForecast` request with the product requests used in this exercise. The completed `Catalog.http` file can contain the following requests:

```http
GET {{Catalog_HostAddress}}/
Accept: application/json
###
GET {{Catalog_HostAddress}}/1
Accept: application/json
###
POST {{Catalog_HostAddress}}/
Content-Type: application/json
{
    "id": 10,
    "name": "NEW Swn Flashlight",
    "description": "A NEW swn product for outdoor enthusiasts",
    "price": 59.99,
    "imageUrl": "product10.png"
}
###
PUT {{Catalog_HostAddress}}/10
Content-Type: application/json
{
    "name": "UPDATED Swn Flashlight",
    "description": "An UPDATED swn product for outdoor enthusiasts",
    "price": 19.99,
    "imageUrl": "product10.png"
}
###
DELETE {{Catalog_HostAddress}}/10
Content-Type: application/json
```

With `Catalog.http` prepared, run the distributed application before sending the requests:

1. Right-click the **AppHost** project in **Solution Explorer**.
2. Set it as the startup project.
3. Start Docker Desktop.
4. Run the application.

When the **Aspire dashboard** opens, verify that the PostgreSQL container, **pgAdmin**, **catalogdb**, and the **Catalog project** are all running. The dashboard also shows the endpoint for the Catalog project, which should match the host address you configured in `Catalog.http`.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_18.png)<br>
**Figure 6.18 – AppHost dashboard showing running containers for postgres, postgres-pgadmin, the catalogdb database, and the catalog project, with their respective endpoints and statuses.**

## Testing and debugging product retrieval

To retrieve all products, send an HTTP `GET` request using the `Catalog.http` file. Select **Send request** next to the `GET` method to list all products:

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_6_19.png)<br>
**Figure 6.19 – Selecting "Send request" retrieves list of all products**

A successful request returns `200 OK` and the nine products inserted during database seeding. This confirms that the `GET` endpoint can retrieve the seeded Catalog data and return it as **JSON**.

Next, debug the `GET by ID` endpoint. In `ProductEndpoints`.cs, place a breakpoint on the first executable line inside the handler: `var product = await service.GetProductByIdAsync(id);`. The surrounding endpoint code is shown here:

```cs
// GET by ID
group.MapGet("/{id}", async (int id, ProductService service) =>
{
    var product = await service.GetProductByIdAsync(id);
    if (product is null) return Results.NotFound();
    return Results.Ok(product);
})
    .WithName("GetProductById")
    .Produces<Product>(StatusCodes.Status200OK)
    .Produces(StatusCodes.Status404NotFound);
```

With the breakpoint set, send the `GET by ID` request already defined in `Catalog.http` for product ID 1:

```http
GET {{Catalog_HostAddress}}/1
Accept: application/json
```

When you select **Send request**, execution pauses at the breakpoint. Confirm that id is 1, then step through `GetProductByIdAsync` to observe the lookup. Continue execution to complete the request; the response should return `200 OK` with the product whose ID is 1.

## Testing create, update, and delete operations

Next, debug product creation. In the `MapPost` handler, place a breakpoint on `await service.CreateProductAsync(product);`:

```cs
// POST (Create)
group.MapPost("/", async (Product product, ProductService service) =>
{
    await service.CreateProductAsync(product);
    return Results.Created($"/products/{product.Id}", product);
})
    .WithName("CreateProduct")
    .Produces<Product>(StatusCodes.Status201Created);
```

Send the `POST` request already defined in `Catalog.http`. When execution pauses, inspect the product object and confirm that the values from the JSON request body have been bound correctly.

Continue execution and step into `CreateProductAsync` if you want to observe the product being added to `ProductDbContext` and saved to PostgreSQL.

After the request completes, send the `GET‑all` request again. The response should now include the newly created product with ID 10.

If the request remains paused at a breakpoint for longer than the HTTP client's configured 20-second timeout, the `Catalog.http` request can report that it timed out. In the demonstration, this occurs while debugging the `POST` operation.

A client timeout does not necessarily mean that the database operation failed. If execution later continues and the insert completes, resending the same `POST` request with ID 10 attempts to insert the same primary key again, and PostgreSQL returns a duplicate-key error.

Before retrying a timed-out create request, check the current state by sending a `GET` request. If product 10 is already present, continue with the update test instead of posting it again.

Next, to test the update operation, send the `PUT` request in `Catalog.http` for product ID 10.

A successful update returns a `204 No Content` response. You can confirm the update by sending a `GET` request for all products and checking that the name and description have been updated.

Next, send the `DELETE` request for product ID 10.

A successful deletion returns `204 No Content`. Send the `GET‑all` request once more and confirm that product 10 has been removed, returning the Catalog to the original nine seeded products.

You can also monitor all operations from the Aspire dashboard. The dashboard provides access to structured logs, which help you identify exceptions and see which commands were executed. You can also view traces for each CRUD operation, including `GET`, `GET BY ID`, `POST`, `PUT`, and `DELETE`.

Open **Structured logs** for the Catalog resource to inspect the database commands and any errors generated while the requests run. Then, open **Traces** to view the `GET`, `GET‑by‑ID`, `POST`, `PUT`, and `DELETE` requests and their durations.

You have now verified the Catalog microservice end to end: `Catalog.http` sends the requests, the minimal API endpoints route them through `ProductService`, PostgreSQL persists the changes, and the Aspire dashboard provides logs and traces for troubleshooting.

# Summary

In this chapter, we developed the Catalog microservice from its domain and technical design through to a working implementation. We began by identifying the `Product` domain model and the CRUD operations the service needs to support, then organized the project using an n-layer structure with `Models`, `Data`, `Services`, and `Endpoints` folders. We also saw how Aspire separates hosting integrations in AppHost from client integrations in the consuming microservice.

We then configured PostgreSQL as the Catalog backing service, connected the Catalog project to it through Entity Framework Core, created `ProductDbContext`, and generated the initial migration. We automated migration and data seeding at application startup and configured a persistent PostgreSQL data volume so that the database schema, migration history, and seeded product data survive application restarts.

With the data layer in place, we implemented `ProductService` to encapsulate the operations for retrieving, creating, updating, and deleting products. We registered this service with ASP.NET Core dependency injection and then exposed those operations through minimal API endpoints grouped under `/products`. Finally, we used `Catalog.http` to exercise the `GET`, `POST`, `PUT`, and `DELETE` endpoints and used the Aspire dashboard, structured logs, and traces to observe and troubleshoot the requests.

At this point, the Catalog microservice can persist product data in PostgreSQL and expose it through a clear service and API layer. In the next chapter, we will build the Basket microservice, using Redis as a **distributed cache** for shopping-cart data. We will also connect the Basket microservice to the Catalog microservice so that basket operations can work with up-to-date product information, extending the distributed application from an independently functioning Catalog service to collaborating microservices.

