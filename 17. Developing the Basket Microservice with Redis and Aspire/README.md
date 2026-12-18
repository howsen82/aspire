## Developing the Basket Microservice with Redis and Aspire

In the previous chapter, we developed the Catalog microservice with PostgreSQL and Aspire, establishing the product data and **APIs** that other services can consume. In this chapter, we will build the Basket microservice, using Redis as a distributed cache and Aspire to orchestrate the service and its backing infrastructure.

We will begin by analyzing the Basket domain, focusing on its domain models, use cases, **REST** APIs, and data-storage requirements, before moving into the technical design, including the architecture, patterns, libraries, and project organization that will shape the implementation. We will then create the `ShoppingCart` and `ShoppingCartItem` domain models and organize the project into `Models`, `Services`, and `Endpoints` folders.

With the structure in place, we will configure Redis as a backing service through Aspire, connect the Basket microservice to Redis using `StackExchange.Redis` and `IDistributedCache`, and implement the Basket service and minimal API endpoints for retrieving, creating or updating, and deleting shopping carts. Finally, we will test the basket operations and inspect the stored shopping-cart data in Redis.

By the end of the chapter, you will have a functional Basket microservice backed by Redis, integrated with the Catalog microservice, and orchestrated through Aspire, with clear separation between domain models, business logic, and API endpoints.

In this chapter, we'll be covering the following topics:

* Domain analysis of the Basket microservice
* Technical analysis of the Basket microservice
* Creating the Basket microservice project with Aspire
* Creating the Basket domain models
* Integrating Redis as a distributed cache with Aspire
* Developing the Basket service class caching logic
* Developing the Basket API endpoints with ASP.NET Core Minimal APIs
* Registering the Basket endpoints
* Testing the Basket microservice operations with Redis

# Domain analysis of the Basket microservice

As mentioned, in this chapter, we'll develop the Basket microservice using Redis as a distributed cache, orchestrated with Aspire. We'll begin by analyzing the Basket microservice domain, focusing on its core entities, use cases, REST API endpoints, and data storage approach.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_1.png)<br>
**Figure 7.1 – Architecture diagram showing WebApp, Catalog, and Basket microservices, with Basket connected to Redis and highlighted in red**

## Domain models

The primary domain models of the Basket microservice are `ShoppingCart` and `ShoppingCartItem`. The `ShoppingCart` entity includes the user name, a list of shopping cart items, and total price.

```cs
public class ShoppingCart
{
    public string UserName { get; set; } = default!;
    public List<ShoppingCartItem> Items { get; set; } = new();
    public decimal TotalPrice => Items.Sum(x => x.Price * x.Quantity);
}
```

The `ShoppingCartItem` entity includes the quantity, color, product ID, price, and product name.

```cs
public class ShoppingCartItem
{
    public int Quantity { get; set; }
    public string Color { get; set; } = default!;
    public int ProductId { get; set; }
    // will come from Catalog microservice
    public decimal Price { get; set; }
    public string ProductName { get; set; } = default!;
}
```

The `ShoppingCartItem'sprice` and `product` name come from the `Catalog` microservice.

## Application use cases

The main use cases of the Basket microservice are as follows:

* `GetBasket`
* `UpdateBasket` (create or update, upsert)
* `DeleteBasket`
* `UpdateBasketItemProductPrices`

In this chapter, we will focus on implementing the Basket **CRUD** operations. The communication-related logic, including calling the Catalog microservice to retrieve the latest product information and update basket item prices, will be implemented in *[Chapter 8](https://subscription.packtpub.com/book/programming/9781808492778/8)*, where we introduce synchronous communication between the Basket and Catalog microservices.

Before we update the shopping cart, let's call the Catalog microservice's `GetProductById` endpoint synchronously to get the latest product information and set the price and product name when adding an item.

## REST API endpoints

To support these use cases, the Basket microservice exposes the following REST API endpoints:

* HTTP `GET/basket/{userName}` to fetch a specific basket
* HTTP `POST/basket` to create or update a basket (upsert with Redis)
* HTTP `DELETE/basket/{userName}` to remove a basket

## Data storage

Basket data is stored in a Redis distributed cache. Unlike the Catalog microservice, which persists product information in PostgreSQL, the Basket microservice uses Redis to provide fast access to shopping cart state. Later in the chapter, we'll configure Redis through Aspire and access it from the Basket service using the `IDistributedCache` interface.

With the domain models, use cases, API surface, and data storage approach established, we can now turn to the technical design of the Basket microservice.

# Technical analysis of the Basket microservice

The technical design determines how the Basket domain requirements will be translated into code. We'll keep the implementation deliberately simple, use established ASP.NET Core patterns, integrate Redis through Aspire, and organize the project so that domain models, business logic, API endpoints, and external service communication have clear responsibilities.

## Fundamental patterns and principles

To guide the development of the Basket microservice, we will follow the **KISS** principle (keep it simple, stupid) principle and avoid introducing unnecessary architectural patterns. Instead, we will focus on integration and orchestration with Aspire while implementing the required use cases directly.

We will still rely on fundamental ASP.NET Core patterns, including dependency injection and minimal APIs and routing, together with data-access abstractions for interacting with Redis.

Redis will serve as the **distributed cache** for the Basket microservice. Aspire will provide the hosting integration needed to define and orchestrate the Redis resource. The Basket project will use the Redis client integration to connect to that resource through `IDistributedCache`. We'll configure both integrations in detail when we build the Redis backing service later in the chapter.

## Project folder structure

With the overall technical approach established, the next step is to organize the Basket microservice so that each responsibility has a clear place in the codebase.

The Basket microservice is organized into several key folders: `Models`, `Services`, `Endpoints`, and `ApiClients`:

* The `Models` folder contains the domain entities, including `ShoppingCart` and `ShoppingCartItem`.
* The `Services` folder contains the business logic for managing basket operations and interacting with Redis.
* The `Endpoints` folder contains the minimal **API** endpoints that expose Basket functionality to client applications and delegate business operations to the service layer.
* The `ApiClients` folder contains **HTTP** client objects used for synchronous communication with the Catalog microservice.
  ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_2.png)<br>
**Figure 7.2 – Visual Studio Solution Explorer showing the Basket microservice folder structure, with folders for ApiClients, Endpoints, EventHandlers, Models, and Services**

With the project organization defined, you are ready to create the Basket microservice and add it to the Aspire orchestration environment.

# Creating the Basket microservice project with Aspire

We will now use Visual Studio to create the Basket microservice as a new ASP.NET Core Web API project and add it to the Aspire orchestration environment.

1. Open Visual Studio and locate the `services` folder in your solution. Right-click the `services` folder to open the context menu.
2. Select **Add** | **New Project** from the menu.
3. From the **Add a new project** dialog, choose the **ASP.NET Core Web API** template to represent your microservice.
4. Select the **Next** button.
5. In the **Configure your new project** window, enter the project name as `Basket`.
6. Select **Next** to continue to the **Additional information** screen.
7. In the **Additional information** window, leave most configurations at their defaults:

   Make sure to check **Enlist in Aspire orchestration** at the bottom.

   * **Framework**: **.NET 10.0 (Long Term Support)**
   * **Authentication type**: **None**
   * **Configure for HTTPS**: **Checked**
   * **Enable container support**: **Unchecked**
8. Select the **Create** button to generate the Basket microservice project under the `services` folder.

We have successfully added the Basket microservice.

Next, let's examine how Aspire integrates and orchestrates the Basket microservice within the distributed application.

Start by opening the `Program.cs` file in the `AppHost` project. When you enlist the Basket microservice in Aspire orchestration, Aspire automatically adds the following line:

```cs
builder.AddProject<Projects.Basket>("basket");
```

This registers the Basket microservice with the distributed application so that Aspire can start and manage it as part of the overall application environment.

Next, double-click the Basket microservice project file (`Basket.csproj)`. You will see that Aspire has also added a reference to the `ServiceDefaults` project:

```csproj
<ItemGroup>
<ProjectReference Include="..\ServiceDefaults\ServiceDefaults.csproj" />
</ItemGroup>
```

This reference gives the Basket microservice access to the shared configuration and cross-cutting defaults defined in ServiceDefaults.

If you open `Program.cs` in the Basket microservice, you will see that Aspire has added `builder.AddServiceDefaults()` and `app.MapDefaultEndpoints()` to apply the shared configuration provided by the `ServiceDefaults` project.

The following code in `Program.cs` demonstrates these default configurations:

```cs
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();
// Add services to the container.
var app = builder.Build();
app.MapDefaultEndpoints();
// Configure the HTTP request pipeline.
app.UseHttpsRedirection();
```

This is the standard approach used by Aspire to apply common configuration and cross-cutting concerns to projects that participate in the distributed application.

As you develop the Basket microservice, organize the statements in `Program.cs` according to their purpose. Keep `builder.AddServiceDefaults()` together with the other service registrations before `builder.Build()`. After building the application, keep `app.MapDefaultEndpoints()` with the other endpoint mappings and HTTP request pipeline configuration.

With the Basket microservice registered and its default configuration in place, you can run the distributed application and verify that Aspire is orchestrating the new service:

9. Right-click the `AppHost` project and set it as the startup project.
10. Make sure Docker Desktop is running.
11. Run the Aspire application.

You can confirm that the Basket microservice is running from the Aspire dashboard; you will see the `basket` project as a resource in the distributed application, as shown in the following figure:

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_3.png)<br>
**Figure 7.3 – Basket microservice in Resources view**

With the Basket microservice running under Aspire orchestration, the next step is to implement its domain models.

# Creating the Basket domain models

To implement the shopping cart domain entity models in your basket microservice, begin by organizing your project in Visual Studio.

1. Locate the `services` folder and open the Basket microservice project.

2. Right-click the `Basket` project and add a new folder named `Models` to represent your domain models.

3. Add a new class file named `ShoppingCart.cs` to the `Models` folder.

   The following code defines the `ShoppingCart` domain entity with its members:

   ```cs
   namespace Basket.Models;
   public class ShoppingCart
   {
       public string UserName { get; set; } = default!;
       public List<ShoppingCartItem> Items { get; set; } = new();
       public decimal TotalPrice => Items.Sum(x => x.Price * x.Quantity);
   }
   ```

   The properties serve the following purposes:

   * `UserName` identifies the user who owns the basket and will be used as the key in the Redis distributed cache.
   * `Items` contains a list of `ShoppingCartItem` objects, each representing a product in the basket.
   * `TotalPrice` calculates the total basket price by multiplying the price of each item by its quantity and summing the results.

4. Next, add another class file named `ShoppingCartItem.cs` to the `Models` folder.

   The following code defines the `ShoppingCartItem` entity and its members:

   ```cs
   namespace Basket.Models;
   public class ShoppingCartItem
   {
       public int Quantity { get; set; }
       public string Color { get; set; } = default!;
       public int ProductId { get; set; }
       // will comes from catalog microservice
       public decimal Price { get; set; }
       public string ProductName { get; set; } = default!;
   }
   ```

   The properties serve the following purposes:

   * `Quantity` indicates how many units of the product are in the cart.
   * `Color` stores the selected color of the product.
   * `ProductId` references the product's ID from the Catalog microservice.
   * `Price` is retrieved from the Catalog microservice through synchronous communication so that the Basket microservice can use the latest product price when updating the basket.
   * `ProductName` stores the product name in the basket so it can be displayed without retrieving the same information from the Catalog microservice each time.

With these steps, you have completed the domain layer by developing the `ShoppingCart` and `ShoppingCartItem` entities under the `Models` folder. The next step is to configure the backing service that will store basket data.

# Integrating Redis as a distributed cache with Aspire

The Basket microservice uses Redis as a distributed cache, with Aspire handling the provisioning and orchestration of the Redis resource.

To enable distributed caching for your Basket microservice, you need to integrate Redis using Aspire's **infrastructure-as-code** approach. The integration takes place in two stages. First, you will add Redis as a backing service in the AppHost project and connect it to the Basket microservice. You will then configure the Basket project to access Redis through the Aspire Redis client integration.

## Connecting the Basket microservice to Redis using StackExchange.Redis

Let's begin by opening Visual Studio and navigating to the `AppHost` project under the `aspire` folder. The next steps involve installing the Redis Nuget package to activate Redis as a distributed cache:

1. Right-click the **Dependencies** node under the `AppHost` project.
2. Select **Add Aspire package**
3. Search for `Aspire hosting Redis` in the NuGet Package Manager.
4. Select the **Aspire.Hosting.Redis** package from the list of available Aspire hosting integration packages.
5. Install the **Aspire.Hosting.Redis** Nuget package into the `AppHost` project.

This process ensures that the Redis container can be orchestrated and managed by Aspire with minimal configuration.

After installing the package, you can confirm that the package's presence in your project file. The following code block shows the updated `.csproj` file for the `AppHost` project with the Redis package reference included:

```csproj
<PackageReference Include="Aspire.Hosting.Redis" Version="13.0.0" />
```

Now, open the `Program.cs` file in the `AppHost` project to define Redis as a backing service. You will add the Redis container resource and configure its persistence and monitoring options.

The initial version of the `Program.cs` file, before adding Redis, contains the existing PostgreSQL backing service and the Catalog and Basket projects:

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
builder.AddProject<Projects.Basket>("basket");
builder.Build().Run();
```

To add Redis as a backing service, define a Redis resource named `cache` under the backing services section:

```cs
var cache = builder
    .AddRedis("cache")
    .WithRedisInsight()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

Here, `AddRedis("cache")` adds the Redis resource to the distributed application. `WithRedisInsight()` enables Redis Insight for inspecting and monitoring Redis data, while `WithDataVolume()` and `WithLifetime(ContainerLifetime.Persistent)` configure persistent storage and container lifetime so that the Redis data can persist across application restarts.

To connect your Basket microservice to the cache, you add the project reference and wait for the cache to be ready. This is done using the `WithReference(cache)` and `WaitFor(cache)` methods:

```cs
var basket = builder
    .AddProject<Projects.Basket>("basket")
    .WithReference(cache)
    .WaitFor(cache);
```

The `WithReference(cache)` method injects environment variables and connection information for Redis into the Basket microservice. This eliminates the need for a separate Docker file or manual IP configuration, as Aspire automatically provides environment variables containing the Redis host, port, and password. The `WaitFor(cache)` ensures that the Redis resource is ready before the Basket project starts.

After configuring these settings, set your startup project to AppHost and run the application. Make sure Docker Desktop is running in the background to activate the newly added backing services, which include both the cache and cache-insight containers.

You can confirm that the cache and cache-insight resources are running by checking the **Resources** tab in the **AppHost** dashboard.

The following figure shows the AppHost dashboard with the cache and cache-insight containers running, along with other services and projects in the distributed environment.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_4.png)<br>
**Figure 7.4 – AppHost dashboard showing the running cache, cache-insight, PostgreSQL, and application project resources in the Aspire distributed environment**

If you select the `basket` project in the AppHost dashboard and scroll down, you can browse the environment variables and confirm that connection information for the `cache` resource (`ConnectionStrings__cache)` has been added.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_5.png)<br>
**Figure 7.5 – Environment variables**

Opening this in **text visualizer** will show that the Redis container is injected successfully as a distributed cache using the reference keyword.

As a result, you have completed the hosting integration, added a Redis container, and enabled your basket microservice to consume the Redis container as a distributed cache.

## Redis client integration

You are now ready to perform the **client integration** for your Basket microservice, connecting it to the Redis cache. The client integration requires installing the correct package, registering it in your project, and configuring your application to use Redis as a distributed cache.

1. In **Solution Explorer**, right-click on the **Dependencies** node of the Basket microservice and select the **Add Aspire package** button.

2. In the package selection dialog, filter and select the `Aspire.StackExchange.Redis.DistributedCaching` package. Be sure to choose the distributed caching package, not any other similarly named package.

3. Install this package into the Basket microservice project.

After installing the package, you can confirm its presence by opening the Basket microservice's project file. The following code in your `.csproj` file will show the package reference:

```csproj
<PackageReference Include="Aspire.StackExchange.Redis.DistributedCaching" Version="13.0.0" />
```

This package sets up the `StackExchange.Redis` client library according to Aspire standards, automatically using environment variables from the `AppHost`.

Next, configure your `Program.cs` file in the Basket microservice to register the Redis client. Go to the section where you add services to the dependency injection container. After the call to `AddServiceDefaults()`, add the following line to register the distributed cache:

```cs
builder.AddRedisDistributedCache(connectionName: "cache");
```

This line instructs the Basket microservice to connect to the cache resource declared in the `AppHost` project. The connection name `cache` matches the Redis container configuration in AppHost's `Program.cs`, ensuring the correct resource is consumed.

Aspire will look for the environment variable `ConnectionStrings__cache` in the Basket microservice and configure the client object using this connection information. This approach eliminates the need to manually manage Docker container Ips, ports, or custom application settings for secrets, as Aspire handles all of this for you.

The Redis container declared as `cache` in the AppHost's `Program.cs` file:

```cs
var cache = builder
    .AddRedis("cache")
    .WithRedisInsight()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

With this registration complete, you are now ready to inject the `IDistributedCache` interface into your service classes for use in your business logic.

The following diagram illustrates how the Basket microservice integrates with Redis using Aspire, showing the flow from hosting integrations to client integrations and the relevant package and configuration:

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_6.png)<br>
**Figure 7.6 – Architecture diagram showing AppHost hosting integrations, Redis, Aspire.Hosting.Redis, Aspire.StackExchange.Redis.DistributedCaching, and the Basket microservice with builder.AddRedisDistributedCache(connectionName: "cache")**

Now that the Basket microservice is connected to Redis, the next step is to implement the business logic that reads, updates, and deletes basket data.

# Developing the Basket service class with caching logic

In this section, you will implement the business logic for your Basket microservice by creating a service class that interacts with Redis through the injected **IDistributedCache** interface. This class will reside in the `Services` folder and encapsulate all caching operations for basket management.

1. Open Visual Studio and navigate to the Basket microservice project.
2. Right-click the project, and add a new folder named `Services`.
3. Inside the `Services` folder, add a new class named `BasketService.cs`.

The following code defines the `BasketService` class, which uses a *primary constructor* to inject the `IDistributedCache` dependency:

```cs
using Basket.Models;
using Microsoft.Extensions.Caching.Distributed;
using System.Text.Json;
namespace Basket.Services;
public class BasketService(IDistributedCache cache)
{
    public async Task<ShoppingCart?> GetBasket(string userName)
    {
        var basket = await cache.GetStringAsync(userName);
        return string.IsNullOrEmpty(basket) ? null : JsonSerializer.Deserialize<ShoppingCart>(basket);
    }
    public async Task UpdateBasket(ShoppingCart basket)
    {
        await cache.SetStringAsync(basket.UserName, JsonSerializer.Serialize(basket));
    }
    public async Task DeleteBasket(string userName)
    {
        await cache.RemoveAsync(userName);
    }
}
```

This class provides three main methods:

* `GetBasket`: Retrieves the basket for a given username from Redis, deserializing the JSON string into a `ShoppingCart` object if it exists.

* `UpdateBasket`: Performs an **upsert** operation by serializing the `ShoppingCart` object and storing it in Redis under the username key.

* `DeleteBasket`: Removes the basket entry for the specified username from Redis.

To simplify the use of namespaces across your project, you should add global `using` statements. In the Basket microservice project, add a new class named `GlobalUsings.cs`, and add the following global `using` statements to this file:

```cs
global using Basket.Models;
global using Basket.Services;
```

Save the file and return to `BasketService.cs` to remove the now-redundant `using` statements for `Basket.Models` and `Basket.Services`.

After implementing the `BasketService` class, you need to register it with the ASP.NET Core dependency injection container so it can be injected into your endpoint classes.

1. Open `Program.cs` in the Basket microservice project.
2. Locate the section where services are added to the container.
3. After the line registering the distributed cache, add the following line to register the `BasketService` with a scoped lifetime:

   ```cs
   builder.Services.AddScoped<BasketService>();
   ```

Registering the service with a *scoped lifetime* ensures that each incoming request receives a fresh instance of `BasketService`, which is the recommended practice for handling business logic in ASP .NET Core applications.

You are now ready to inject your basket service classes into a folder called `Endpoints` to handle your business logic.

# Developing the Basket API endpoints with ASP.NET Core Minimal APIs

To develop Basket API endpoints with ASP .NET Core Minimal APIs, begin by organizing your presentation layer. In Visual Studio, navigate to the Basket microservice project, right-click, and add a new folder named `Endpoints`. This folder will represent your presentation layer.

Inside the `Endpoints` folder, create a new class named `BasketEndpoints.cs`. We'll define this as a static class and implement an **extension method** for mapping the Basket endpoints:

```cs
namespace Basket.Endpoints
{
    public static class BasketEndpoints
    {
    }
}
```

Next, add a static extension method called `MapBasketEndpoints` to the `BasketEndpoints` class. This method extends `IEndpointRouteBuilder` and is responsible for mapping your basket endpoints:

```cs
public static void MapBasketEndpoints(this IEndpointRouteBuilder app)
{
    var group = app.MapGroup("basket");
    group.MapGet("/{userName}", async (string userName, BasketService service) =>
    {
        var shoppingCart = await service.GetBasket(userName);
        if (shoppingCart is null)
        {
            return Results.NotFound();
        }
        return Results.Ok(shoppingCart);
    })
    .WithName("GetBasket")
    .Produces<ShoppingCart>(StatusCodes.Status200OK)
    .Produces(StatusCodes.Status404NotFound);
```

```cs
    group.MapPost("/", async (ShoppingCart shoppingCart, BasketService service) =>
    {
        await service.UpdateBasket(shoppingCart);
        return Results.CreatedAtRoute("GetBasket", new { userName = shoppingCart.UserName }, shoppingCart);
    })
    .WithName("UpdateBasket")
    .Produces<ShoppingCart>(StatusCodes.Status201Created);
    group.MapDelete("/{userName}", async (string userName, BasketService service) =>
    {
        await service.DeleteBasket(userName);
        return Results.NoContent();
    })
    .WithName("DeleteBasket")
    .Produces(StatusCodes.Status204NoContent);
}
```

The `MapBasketEndpoints` method groups all basket-related endpoints under the `"basket"` route. It exposes three main HTTP operations:

* `GET/basket/{userName}`: Retrieves the shopping cart for a given user. If the cart does not exist, it returns a `404 Not Found` response; otherwise, it returns a `200 OK` response with the shopping cart as **JSON**.

* `POST/basket`: Accepts a shopping cart as a JSON body and updates or creates the basket in Redis using the `UpdateBasket` method. This operation returns a `201 Created` response with the updated shopping cart.

* `DELETE``/basket/{userName}`: Deletes the basket for the specified user and returns a `204 No Content` response.

Together, these endpoints form the HTTP interface for the basket operations implemented in `BasketService`.

With the endpoints defined, the final step is to register them with the application so that ASP.NET Core can expose the routes.

# Registering the Basket endpoints

To complete the registration of your Basket endpoints in the HTTP pipeline, you need to update the `Program.cs` file of the Basket microservice so that your HTTP `GET`, `POST`, and `DELETE` routes are mapped and exposed properly.

Open `Program.cs` in the Basket microservice. The `app.MapDefaultEndpoints()` call provided through Aspire's `ServiceDefaults` is already present. Add the following call immediately after that line to register the Basket endpoints:

```cs
app.MapBasketEndpoints();
```

When you add this line, Visual Studio might automatically insert a `using` statement for `Basket.Endpoints` at the top of your `Program.cs` file. To keep your code organized and to make the `Basket.Endpoints` namespace available throughout the project, move this `using` statement into your `GlobalUsings.cs` file under the Basket microservice.

The updated `GlobalUsings.cs` file should look like this:

```cs
global using Basket.Models;
global using Basket.Services;
global using Basket.Endpoints;
```

You can then remove the corresponding local `using Basket.Endpoints;` statement from `Program.cs` if Visual Studio added one automatically.

Return to your `Program.cs` file and confirm that the Basket endpoints are now registered after building the application and before any other middleware. This step is critical; if you skip registering the Basket endpoints, none of your basket-related routes will be available, and you will receive `404 Not Found` errors when trying to access them.

You should also clean up your `Program.cs` file by removing any default code related to weather forecasts or summaries that the ASP.NET Core template generated. Delete these pieces of code up to the `app.Run()` line, because you do not need them for your Basket microservice.

The final version of your `Program.cs` file for the basket microservice should look like this:

```cs
using Basket.Endpoints;
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddRedisDistributedCache(connectionName: "cache");
builder.Services.AddScoped<BasketService>();
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
app.MapBasketEndpoints();
app.UseHttpsRedirection();
app.Run();
```

By following these steps, your basket endpoints are now properly registered and exposed as part of the ASP.NET Core HTTP pipeline, ready to handle requests for shopping cart operations. You are now ready to test the Basket microservice and verify its integration with Redis as a distributed cache using Visual Studio.

# Testing the Basket microservice operations with Redis

With the Basket service and its endpoints in place, you can now test the complete request flow and verify that shopping-cart data is persisted correctly in Redis. We will use the `Basket.http` file to define and invoke HTTP `GET`, `POST`, and `DELETE` operations against your Basket endpoints.

To begin testing the Basket microservice endpoints, open Visual Studio and navigate to the Basket microservice project. There you will find the `Basket.http` file under the Basket project in **Solution Explorer**.

First, we'll need to set the correct host address for the Basket microservice. To do this

1. Set the `AppHost` project as the **startup project**.
2. Make sure Docker Desktop is running.
3. Run the Aspire distributed application.

4. In the **Aspire dashboard**, confirm that the **Basket project** and the **cache** and **cache-insight** resources are running.

5. Copy the **HTTPS** endpoint for the Basket microservice and use it to set the base address in `Basket.http`, for example,

   ```cs
   @Basket_HostAddress = https://localhost:7055/basket
   ```

   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_7.png)<br>
   **Figure 7.7 – Copy the Basket microservice endpoint**

   Next, we will group all endpoints under the `/basket` path by updating the host address variable:

   ```cs
   @Basket_HostAddress = https://localhost:7055/basket
   ```

   The port assigned to your Basket microservice might differ, so use the endpoint shown in your **Aspire dashboard**.

   Next, we'll define the requests that we'll use to exercise the Basket API. Remove the default weather forecast endpoint and add your own when first creating the `GET` endpoint.

   ```http
   @Basket_HostAddress = https://localhost:7055/basket
   ###
   GET {{Basket_HostAddress}}/swn
   Accept: application/json
   ###
   POST {{Basket_HostAddress}}
   Content-Type: application/json
   {
   "UserName": "swn",
   "Items": [
      {
         "Quantity": 2,
         "Color": "Red",
         "Price": 500,
         "ProductId": 1,
         "ProductName": "Solar Powered Flashlight"
      },
      {
         "Quantity": 1,
         "Color": "Blue",
         "Price": 500,
         "ProductId": 2,
         "ProductName": "Hiking Poles"
      }
   ]
   }
   ###
   DELETE {{Basket_HostAddress}}/swnGET {{Basket_HostAddress}}/swn
   Accept: application/json
   ```

   After defining these endpoints, you are ready to invoke them one by one and verify that the Basket microservice reads from and writes to Redis as expected.

   Set the AppHost project as the **startup project** in Visual Studio, make sure Docker Desktop is running, and run the Aspire distributed application.

   Once the application starts, open the AppHost dashboard. You should see the `basket` and `catalog` projects along with the Redis and PostgreSQL resources running in the distributed environment.

   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_8.png)<br>
   **Figure 7.8 – The AppHost **Resources** page with all services running, including the `cache` and `cache‑insight` containers**

   You will now use the `Basket.http` file to send requests to the Basket endpoints and **Redis Insight** to observe how the corresponding Basket data is stored in Redis

6. Open **Redis Insight** by selecting the `cache‑insight` resource in the **AppHost** dashboard. This opens the Redis Insight interface, where you can inspect the keys stored in the Redis cache. At this point, the cache should not contain a basket for the user you are about to test.

   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_9.png)<br>
   **Figure 7.9 – Redis Insight interface, ready for you to browse or add keys**

7. In Visual Studio, open the `Basket.http` file to prepare your HTTP requests for testing the Basket microservice endpoints.

   ```http
   @Basket_HostAddress = https://localhost:7055/basket
   ###
   GET {{Basket_HostAddress}}/swn
   Accept: application/json
   ###
   POST {{Basket_HostAddress}}
   Content-Type: application/json
   {
     "UserName": "swn",
     "Items": [
       {
         "Quantity": 2,
         "Color": "Red",
         "Price": 500,
         "ProductId": 1,
         "ProductName": "Solar Powered Flashlight"
       },
       {
         "Quantity": 1,
         "Color": "Blue",
         "Price": 500,
         "ProductId": 2,
         "ProductName": "Hiking Poles"
       }
     ]
   }
   ###
   DELETE {{Basket_HostAddress}}/swn
   ```

   The port assigned to the Basket microservice might differ, so use the HTTPS endpoint shown in your **AppHost** dashboard.

8. Set a breakpoint in the `BasketEndpoints.cs` file at the start of the `GET` endpoint logic to observe the request flow:

   ```cs
   var shoppingCart = await service.GetBasket(userName);
   if (shoppingCart is null)
   {
       return Results.NotFound();
   }
   return Results.Ok(shoppingCart);
   ```

9. Send an HTTP `GET` request for the username `swn` using the prepared request in `Basket.http`. The debugger will hit your breakpoint, and because there is no cache entry yet, the result will be a `404 Not Found`.

10. Next, send an HTTP `POST` request to create a new shopping cart for the username `swn` with two items. Do this without debugging to let the request complete.

    The request returns `201 Created` together with the newly created shopping cart:

    ```json
    {
        "userName": "swn",
        "items": [
        {
            "quantity": 2,
            "color": "Red",
            "productId": 1,
            "price": 500,
            "productName": "Solar Powered Flashlight"
        },
        {
            "quantity": 1,
            "color": "Blue",
            "productId": 2,
            "price": 500,
            "productName": "Hiking Poles"
        }],
        "totalPrice": 1500
    }
    ```

11. Return to **Redis Insight** and refresh the **cache explorer**. You will see a new cache item with the key `swn`, representing the shopping cart **data** stored as a JSON object. You can expand the `data` **Field** to inspect the full JSON representation of the shopping cart, including its items and their properties.

    ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_7_10.png)<br>
    **Figure 7.10 – Redis Insight showing the swn key and the shopping-cart data stored in Redis**

12. Let's go back to Visual Studio and send the `GET` request for `swn` again:

    ```http
    GET {{Basket_HostAddress}}/swn
    Accept: application/json
    ```

    When you send this request, the basket item is retrieved from the cache as a JSON string, deserialized into a `ShoppingCart` object, and returned. You receive a `200 OK` response with the shopping cart data in JSON format.

13. Finally, send an HTTP `DELETE` request for the username `swn` to remove the shopping cart key from Redis:

    ```http
    DELETE {{Basket_HostAddress}}/swn
    Content-Type: application/json
    ```

    After sending the `DELETE` request, you receive a `204 No Content` response, indicating successful deletion.

    To verify, refresh the Redis Insight cache explorer. The `swn` key should no longer be present, confirming that the shopping cart has been successfully deleted.

You have now tested the complete Basket API life cycle: the initial `GET` confirmed that no basket existed, the `POST` created and persisted a basket in Redis, the subsequent `GET` retrieved it, and the `DELETE` removed it.

# Summary

In this chapter, we developed the Basket microservice and integrated it into the eShop distributed application using Aspire. We began by analyzing the Basket domain and defining the `ShoppingCart` and `ShoppingCartItem` models, along with the core use cases and REST API endpoints. We then created the Basket project, organized its responsibilities across the `Models`, `Services`, `Endpoints`, and `ApiClients` folders, and examined how `ServiceDefaults` and the AppHost project support orchestration across the application.

We then configured Redis as the Basket microservice's distributed cache. On the hosting side, we added a Redis resource to the AppHost project and connected the Basket project to it using `WithReference(cache)`. On the client side, we installed the Redis distributed caching integration and registered it with `AddRedisDistributedCache`. Using the injected `IDistributedCache`, we implemented `BasketService` to retrieve, create or update, and delete shopping carts, and exposed these operations through ASP.NET Core Minimal APIs.

Finally, we tested the Basket endpoints and used **Redis Insight** to verify that basket data was created, retrieved, and removed from Redis as expected. At this stage, however, product information such as the price and product name still comes from the basket request. In the next chapter, we will connect the Basket and Catalog microservices so that the Basket service can retrieve the latest product information directly from Catalog before storing the basket in Redis.

