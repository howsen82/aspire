## Synchronous Communication Between Catalog and Basket Using Aspire Service Discovery

In the previous chapter, we developed the Basket microservice, configured Redis as its distributed cache, and exposed endpoints for retrieving, updating, and deleting shopping carts. Although the Basket service can now persist shopping-cart data, the product price and name are still supplied as part of the basket request. In a distributed e-commerce application, this information should come from the Catalog microservice so that the basket uses the latest product data.

In this chapter, we will establish **synchronous communication** between the Basket and Catalog microservices using **Aspire Service Discovery**. When you create or update a basket, the Basket microservice will call Catalog over **HTTP** to retrieve the current price and product name for each item before persisting the updated basket to Redis.

We will begin by examining the communication flow and configuring a project-to-project reference from Basket to Catalog using `WithReference(catalog)`. This allows Aspire to provide service discovery information so that Basket can address Catalog by its logical service name rather than relying on hard-coded hostnames or ports.

Next, we will make the Product model available to the Basket microservice, create a typed `CatalogApiClient`, and register it using `AddHttpClient<CatalogApiClient>`. We will then inject this client into `BasketService` and update the `UpdateBasket` method so that it retrieves the latest product information from Catalog before writing the basket to Redis. Finally, we will test the complete flow and use the Aspire dashboard to trace the synchronous calls between the two microservices.

By the end of the chapter, you will have connected the Catalog and Basket microservices through Aspire Service Discovery, enabling the Basket microservice to enrich shopping-cart items with up-to-date product information before persisting them to Redis.

In this chapter, we'll be covering the following topics:

* Architecture of synchronous communication between Catalog and Basket microservices
* Leveraging Aspire Service Discovery for microservice communication
* Sharing the Product Entity between Catalog and Basket microservices
* Implementing the Catalog API client for HTTP communication
* Testing synchronous communication and end-to-end data flow

# Architecture of synchronous communication between Catalog and Basket microservices

In this chapter, we are going to establish synchronous communication between the Catalog and Basket microservices using Aspire Service Discovery.

The Basket microservice needs product information owned by the Catalog microservice. Rather than relying on the product name and price supplied in the incoming API request, Basket retrieves these values directly from Catalog whenever you create or update a basket.

The flow begins when a client sends an HTTP `POST` request to the Basket microservice. Basket iterates through the shopping-cart items and, for each product ID, calls the Catalog microservice synchronously. Catalog returns the current product information, and Basket updates the item's price and product name before writing the completed shopping cart to Redis.

The following diagram shows the synchronous communication path between the Basket and Catalog microservices, with the Basket sending HTTP requests to the Catalog to retrieve product details.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_8_1.png)<br>
**Figure 8.1 – Architecture diagram showing WebApp and Catalog and Basket microservices, with Basket connected to Redis, Catalog connected to PostgreSQL, and both orchestrated by Aspire**

With the communication flow established, the next question is how Basket locates Catalog without relying on a fixed hostname or port.

# Leveraging Aspire Service Discovery for microservice communication

With Aspire Service Discovery, services do not need to rely on hardcoded URLs. Instead, they can communicate using *logical service names*. Aspire provides the service discovery configuration that allows the Basket microservice to locate the Catalog microservice by name at runtime, without hardcoding its host address or port. To make Catalog discoverable from Basket, you first establish a project-to-project reference in the AppHost project.

Open `Program.cs` in `AppHost`. At this point, the application already defines PostgreSQL and Redis as backing services and registers the Catalog and Basket projects:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Backing Services
var postgres = builder
    .AddPostgres("postgres")
    .WithPgAdmin()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var catalogDb = postgres.AddDatabase("catalogdb");
var cache = builder
    .AddRedis("cache")
    .WithRedisInsight()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
// Projects
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WaitFor(catalogDb);
var basket = builder
    .AddProject<Projects.Basket>("basket")
    .WithReference(cache)
    .WaitFor(cache);
builder.Build().Run();
```

To enable Basket to discover Catalog, add `.WithReference(catalog)` to the Basket project definition:

```cs
var basket = builder
    .AddProject<Projects.Basket>("basket")
    .WithReference(catalog)
    .WaitFor(catalog);
```

This makes the Basket microservice aware of the Catalog microservice and waits for it to be available.

After saving the change, set **AppHost** as the startup project and run the distri**b**uted application. Then, open the **Aspire dashboard** and select the `b`**asket** project.

In its **environment variables**, you should see HTTP and **HTTPS** endpoints for the Catalog service, such as

```cs
services__catalog__http__0
services__catalog__https__0
```

These values confirm that Aspire has supplied the information Basket needs to locate Catalog dynamically.

With service discovery in place, Basket can now locate and call the Catalog API. The next step is to handle the product data returned by that call. Because the Catalog endpoint returns product details such as the price and name, Basket needs a corresponding Product model to deserialize and use that response.

# Sharing the Product entity between Catalog and Basket microservices

The Catalog **API** returns a `Product` object, so the Basket microservice needs access to the same model definition when deserializing the response. Rather than creating a duplicate `Product` class in Basket, you will link the existing `Product.cs` file from the Catalog project.

1. Open the Basket microservice in Visual Studio.
2. Go to the `Models` folder.
3. Right-click the folder and select **Add** | **Existing Item**.
4. Then, navigate to the Catalog project's `Models` folder and select `Product.cs`.
5. From the **Add** dropdown, select **Add As Link**.

By adding the `Product` entity as a link, you create a shortcut to the original file in the Catalog microservice. This approach guarantees that any updates to `Product.cs` in Catalog will be immediately available in Basket, maintaining a single, consistent `Product` entity across both microservices.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_8_2.png)<br>
**Figure 8.2 – The linked Product entity under the Basket microservice**

With the shared model available, you can now create the HTTP client that will call the Catalog API.

# Implementing the Catalog API client for HTTP communication

Create a new folder named `ApiClients` in the Basket project, and inside it create a class named `CatalogApiClient`. Start with the following class:

```cs
namespace Basket.ApiClients;
public class CatalogApiClient
{
}
```

The **API client** will encapsulate the HTTP communication with Catalog. Update the class so that it receives an `HttpClient` through dependency injection and exposes a method for retrieving a product by ID:

```cs
public class CatalogApiClient(HttpClient httpClient)
{
    public async Task<Product> GetProductById(int id)
    {
        var response =
            await httpClient.GetFromJsonAsync<Product>($"/products/{id}");
        return response!;
    }
}
```

Add the `Catalog` namespace at the start:

```cs
using Catalog.Models;
```

The `GetProductById` method sends an HTTP `GET` request to the Catalog microservice's `/products/{id}` endpoint and deserializes the response into the shared `Product` model. Keeping this logic inside `CatalogApiClient` also keeps HTTP-specific communication details out of the Basket business logic. That is, injecting the `HttpClient` into the `CatalogApiClient` encapsulates the Catalog endpoint logic in one place. This design allows you to add resilience patterns and enables automatic injection via ASP.NET dependency injection when registering services in `Program.cs`.

The next step is to register `CatalogApiClient` as a typed HTTP client in the Basket project's dependency injection container.

# Registering the Catalog API client

To register `CatalogApiClient` in your Basket microservice using Visual Studio, you need to add it to the dependency injection container with the `AddHttpClient` extension method. This allows your application to inject `CatalogApiClient` wherever it is needed, targeting the **logical service name** for Aspire Service Discovery.

Open `Program.cs` in the Basket microservice project and add the following registration after `BasketService`:

```cs
builder.Services.AddHttpClient<CatalogApiClient>(client =>
{ client.BaseAddress = new("https+http://catalog");
});
```

Here, `catalog` is the logical service name defined when the Catalog project was registered in `AppHost`:

```cs
.AddProject<Projects.Catalog>("catalog")
```

Aspire service discovery resolves this logical name to the actual Catalog endpoint at runtime. This means the Basket microservice does not need to know the physical hostname or port on which Catalog is running.

Also when you add the registration line, Visual Studio will automatically add a `using` statement for `Basket.ApiClients` at the top of the file. Move this `using` statement to the `GlobalUsings.cs` file in the Basket microservice to make it available throughout your project.

The following code shows the updated `GlobalUsings.cs` file after adding the global using for `Basket.ApiClients`:

```cs
global using Basket.Models;
global using Basket.Services;
global using Basket.Endpoints;
global using Basket.ApiClients;
```

After saving the `GlobalUsings.cs` file, return to `Program.cs` and remove the now-unnecessary `using` statement for `Basket.ApiClients` at the top.

The completed service registrations in `Program.cs` should now look like this:

```cs
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddRedisDistributedCache(connectionName: "cache");
builder.Services.AddScoped<BasketService>();
builder.Services.AddHttpClient<CatalogApiClient>(client =>
{
    client.BaseAddress = new("https+http://catalog");
});
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
app.MapBasketEndpoints();
app.UseHttpsRedirection();
app.Run();
```

With `CatalogApiClient` registered, it can now be injected into the Basket business layer.

# Integrating Catalog into BasketService

To integrate the Catalog microservice into Basket, you will use `CatalogApiClient` to call Catalog synchronously from the `UpdateBasket` method in `BasketService`. Before the shopping cart is persisted to Redis, Basket will retrieve the latest product information from Catalog and use it to update each shopping-cart item.

Open `BasketService.cs` and inject `CatalogApiClient` alongside `IDistributedCache`:

```cs
public class BasketService(
    IDistributedCache cache,
    CatalogApiClient catalogApiClient)
```

Next, update the `UpdateBasket` method:

```cs
public async Task UpdateBasket(ShoppingCart basket)
{
    foreach (var item in basket.Items)
    {
        var product =
            await catalogApiClient.GetProductById(item.ProductId);
        item.Price = product.Price;
        item.ProductName = product.Name;
    }
    await cache.SetStringAsync(
        basket.UserName,
        JsonSerializer.Serialize(basket));
}
```

For each basket item, `GetProductById` retrieves the corresponding product from Catalog. The returned price and product name replace the values supplied in the incoming basket request. Only after all items have been updated is the basket serialized and written to Redis. This ensures that each basket update uses the latest product information from Catalog, helping keep basket data consistent with the Catalog microservice.

You can now build the entire solution (right-click on the **Solution 'eshop-distributed'** and go to **Build Solution**) to ensure that the integration is successful and the build completes without errors.

Once the build completes without errors, you can test the complete flow to verify that Basket retrieves product information from Catalog and persists the updated basket to Redis.

# Testing synchronous communication and end-to-end data flow

With the synchronous integration complete, you can now verify that the Basket microservice retrieves the latest product information from Catalog rather than relying on client-supplied values. To test this flow, you will use the `Basket.http` file in Visual Studio to invoke the Basket endpoints directly and observe how the request is processed across the two microservices.

Set the `AppHost` project as the startup project, make sure Docker Desktop is running, and launch the Aspire distributed application. Once the environment is running, open `Basket.http` in the Basket project.

To make the behavior easy to verify, set the price of each item in the `POST` request to `0`. When the request is processed, Basket should retrieve the current product prices and names from Catalog and replace these client-supplied values before persisting the basket to Redis.

```http
POST {{Basket_HostAddress}}
Content-Type: application/json
{
  "UserName": "swn",
  "Items": [
    {
      "Quantity": 2,
      "Color": "Red",
      "Price": 0,
      "ProductId": 1,
      "ProductName": "Solar Powered Flashlight"
    },
    {
      "Quantity": 1,
      "Color": "Blue",
      "Price": 0,
      "ProductId": 2,
      "ProductName": "Hiking Poles"
    }
  ]
}
```

Next, set a breakpoint inside the `UpdateBasket` method in the `BasketService` class. Then, send the `POST` request from `Basket.http`. When the debugger stops at the breakpoint, step through the method. Basket iterates over each shopping-cart item and calls `CatalogApiClient.GetProductById` to retrieve the latest product price and name from Catalog.

The following code in `BasketService.cs` shows how each item is updated with data from the Catalog microservice:

```cs
public async Task UpdateBasket(ShoppingCart basket)
{
    // Before update(Add/remove Item) into SC, we should call Catalog ms GetProductById method
    // Get latest product information and set Price and ProductName when adding item into SC
    foreach (var item in basket.Items)
    {
        var product = await catalogApiClient.GetProductById(item.ProductId);
        item.Price = product.Price;
        item.ProductName = product.Name;
    }
    await cache.SetStringAsync(
        basket.UserName, JsonSerializer.Serialize(basket));
}
```

Each call to `CatalogApiClient.GetProductById` is handled by the following `GET` endpoint in `ProductEndpoints.cs`:

```cs
group.MapGet("/{id}", async (int id, ProductService service) =>
{
    var product = await service.GetProductByIdAsync(id);
    if (product is null)
        return Results.NotFound();
    return Results.Ok(product);
})
    .WithName("GetProductById")
    .Produces<Product>(StatusCodes.Status200OK)
    .Produces(StatusCodes.Status404NotFound);
```

The endpoint retrieves the requested product and returns its current details to Basket. `BasketService` then uses the returned price and product name to update the corresponding shopping-cart item.

If execution remains paused at a breakpoint for too long, the standard resilience handler configured in `ServiceDefaults` might cause the HTTP request to time out. If this happens, disable the breakpoints and resend the `POST` request.

When the request completes successfully, it returns `201 Created`. The response confirms that the prices supplied as `0` have been replaced with the current values returned by Catalog:

```json
{
  "userName": "swn",
  "items": [
    {
      "quantity": 2,
      "color": "Red",
      "productId": 1,
      "price": 19.99,
      "productName": "Solar Powered Flashlight"
    },
    {
      "quantity": 1,
      "color": "Blue",
      "productId": 2,
      "price": 24.99,
      "productName": "Hiking Poles"
    }
  ],
  "totalPrice": 64.97
}
```

We can further verify the communication in the **Traces** view of the Aspire dashboard. Because the basket contains two items, you should see two synchronous calls from Basket to Catalog—one for each product.

To test the same flow with additional items, send another `POST` request containing three products in `Basket.http`. The resulting trace should show three calls to Catalog, after which the updated basket is persisted to Redis with the product information returned by Catalog.

# Summary

In this chapter, we connected the Basket and Catalog microservices using Aspire Service Discovery. We began by establishing a project-to-project reference with `.WithReference(catalog)`, allowing Basket to discover Catalog through its logical service name rather than a hard-coded URL. We then linked the shared `Product` model into Basket, implemented `CatalogApiClient`, and registered it as a typed HTTP client using `AddHttpClient<CatalogApiClient>`.

Next, we integrated `CatalogApiClient` into `BasketService` and updated the `UpdateBasket` method so that each shopping-cart item retrieves the latest product price and name from Catalog before the basket is persisted to Redis. Finally, we tested the complete flow and used the Aspire dashboard to verify the synchronous calls between the two microservices.

At this point, Basket can request up-to-date product information directly from Catalog whenever you create or update a basket. However, this communication is synchronous: Basket must call Catalog and wait for its response as part of the request flow.

In the next chapter, we will introduce **asynchronous communication** using RabbitMQ and MassTransit. Instead of Basket calling Catalog directly when product data changes, Catalog will publish a `ProductPriceChangedIntegrationEvent` to RabbitMQ, and Basket will consume that event to update shopping-cart prices independently. This moves the application toward a more decoupled, event-driven architecture.

