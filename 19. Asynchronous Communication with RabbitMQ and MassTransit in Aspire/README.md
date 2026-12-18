## Asynchronous Communication with RabbitMQ and MassTransit in Aspire

In the previous chapter, we established **synchronous communication** between the Basket and Catalog microservices using **Aspire Service Discovery**. When a basket is created or updated, Basket calls Catalog directly to retrieve the latest product price and name before persisting the shopping cart to **Redis**.

That request/response flow keeps product data current when the basket is created or updated. However, it does not automatically update a basket that has already been stored in Redis. If a product price changes later in Catalog, the stored basket will still contain the previous price unless Basket calls Catalog again. To propagate these changes without requiring Basket to initiate another request, you need an **asynchronous communication** mechanism.

In this chapter, you will introduce asynchronous communication between the Catalog and Basket microservices. Instead of Basket requesting product information from Catalog, the Catalog microservice will publish a `ProductPriceChangedIntegrationEvent` whenever a product price changes. **RabbitMQ** will act as the **message broker**, while **MassTransit** will provide the messaging integration used to publish and consume the event. Basket can then react to the event and update the corresponding shopping-cart data in Redis.

You will begin by examining the asynchronous communication architecture and the product-price-change event flow. You will then add RabbitMQ to the Aspire environment, define the shared integration-event contract, and configure MassTransit in the Catalog and Basket microservices. With the messaging infrastructure in place, we will update Catalog to publish the event and Basket to consume it. Finally, you will test the complete event-driven flow using the **RabbitMQ Management** interface and Aspire traces.

By the end of the chapter, you will have extended the eShop application with asynchronous messaging, allowing Catalog to notify Basket about product-price changes without requiring a direct request from Basket.

In this chapter, we'll be covering the following topics:

* Architecture of asynchronous communication between microservices
* Modeling the product-price-change event flow
* Adding RabbitMQ to the Aspire environment
* Connecting Catalog and Basket to RabbitMQ
* Defining shared integration events
* Configuring MassTransit for Catalog and Basket
* Publishing product-price-change events from Catalog
* Consuming product-price-change events in Basket
* Testing the asynchronous communication flow

# Architecture of asynchronous communication between microservices

In this chapter, we are going to establish asynchronous communication between microservices using RabbitMQ and MassTransit, orchestrated with Aspire. In asynchronous communication, instead of relying on a direct request/response interaction for every update, services exchange information through messages and events. In our application, the Catalog microservice acts as the **publisher**, RabbitMQ as the message broker, and the Basket microservice as the **consumer**. MassTransit provides the messaging abstraction within the microservices, while Aspire orchestrates RabbitMQ and supplies the connection information required by the services.

The workflow begins when a product price changes in Catalog. Catalog publishes a `ProductPriceChangedIntegrationEvent` to RabbitMQ, and Basket consumes the event and updates matching shopping-cart items in Redis. Because the event is delivered through the broker, Catalog does not need to call Basket directly.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_1.png)<br>
**Figure 9.1 – Event-driven architecture diagram showing the Catalog microservice publishing ProductPriceChangedIntegrationEvent messages to RabbitMQ via MassTransit, and the Basket microservice handling these events asynchronously**

This *publish/subscribe model* also makes the workflow extensible (extending system capabilities without rewriting existing code). Additional microservices, such as Inventory or Notification, can subscribe to relevant events without changing the Catalog-to-Basket interaction or introducing another direct dependency.

The implementation of async communication consists of four main parts:

1. Adding RabbitMQ as a backing service in the `AppHost` project so that Aspire can orchestrate the broker.
2. Referencing the RabbitMQ resource from Catalog and Basket so that both services receive the connection information they need.
3. Defining a shared `ProductPriceChangedIntegrationEvent` contract that both services understand.
4. Configuring MassTransit so that Catalog can publish the event and Basket can consume it.

Together, these elements establish the asynchronous communication path between the Catalog and Basket microservices. With the messaging infrastructure defined, the next step is to model the event that carries product-price changes between the two services.

# Modeling the product-price-change event flow

The shared message at the center of this workflow is `ProductPriceChangedIntegrationEvent`. This event is central to how product price changes are propagated from the Catalog microservice to the Basket microservice. In a typical scenario, you would raise a domain event for a product price change within the Catalog microservice, which would then trigger an integration event. However, for simplicity, we'll skip the domain event and directly publish the integration event from the Catalog microservice.

The following diagram illustrates the broader event model, including domain events such as `ProductCreatedEvent` and `ProductPriceChangedEvent` and the `ProductPriceChangedIntegrationEvent` that crosses the service boundary to Basket.

This integration event is consumed by the Basket microservice to update the shopping cart.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_2.png)<br>
**Figure 9.2 – Event model diagram showing ProductCreatedEvent and ProductPriceChangedEvent leading to ProductPriceChangedIntegrationEvent, which is consumed by the Basket microservice's Shopping Cart**

At runtime, the workflow begins when a client updates a product price in the Catalog microservice through its **HTTP** `PUT` endpoint. Catalog updates the product and publishes a `ProductPriceChangedIntegrationEvent` containing the updated product information.

RabbitMQ then carries this integration event asynchronously using the **advanced message queuing protocol** (**AMQP**). The Basket microservice consumes the event through MassTransit, finds the corresponding item in the stored shopping cart, updates its product name and price, and writes the updated basket back to Redis.

To support this workflow, we will combine **REST**-based synchronous communication with AMQP-based asynchronous messaging. The client interacts with Catalog through its REST **API**, while RabbitMQ and MassTransit propagate the resulting price change to Basket without requiring a direct synchronous call between the two microservices.

With the event flow defined, the next step is to add the message broker that will carry events between Catalog and Basket.

# Adding RabbitMQ to the Aspire environment

In this section, we will add RabbitMQ as a backing service in the AppHost project so that Aspire can create, configure, and orchestrate the broker alongside the other application resources.

Start by adding the RabbitMQ hosting integration to the AppHost project:

1. Open the solution in Visual Studio and navigate to the `AppHost` project.
2. Right-click **Dependencies** and select the option to add an Aspire package.
3. Choose `Aspire.Hosting.RabbitMQ` from the available hosting integrations and install it for the AppHost project.

After installation, verify that the package reference appears in the project file:

```cs
<PackageReference Include="Aspire.Hosting.RabbitMQ" Version="13.0.0" />
```

Next, configure RabbitMQ in AppHost `Program.cs` alongside the other backing services.

The following code adds a RabbitMQ resource named `rabbitmq` and enables the management interface and persistent storage:

```cs
var rabbitmq = builder
    .AddRabbitMQ("rabbitmq")
    .WithManagementPlugin()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

This configuration tells Aspire to orchestrate a RabbitMQ container named `rabbitmq`. `WithManagementPlugin` enables the RabbitMQ management interface, `WithDataVolume` provides persistent storage, and `WithLifetime(ContainerLifetime.Persistent)` keeps the container available across application restarts.

By defining RabbitMQ as a backing service, you prepare your distributed environment for asynchronous messaging between microservices. This setup allows you to inject environment variables into your microservices so they can connect to the same RabbitMQ instance.

The next step is to connect Catalog and Basket to the broker so that both services receive the required connection information.

# Connecting Catalog and Basket to RabbitMQ

Both Catalog and Basket microservices must reference the RabbitMQ resource. This allows Aspire to provide the broker connection information to each service and ensure RabbitMQ is ready before they start using it.

First, let's update AppHost `Program.cs` to add the RabbitMQ reference and `wait` condition to both projects.

For Catalog, keep the existing `catalogdb` reference and add `rabbitmq`:

```cs
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WithReference(rabbitmq)
    .WaitFor(catalogDb)
    .WaitFor(rabbitmq);
```

For Basket, keep the existing `cache` and Catalog references and add `rabbitmq`:

```cs
var basket = builder
    .AddProject<Projects.Basket>("basket")
    .WithReference(cache)
    .WithReference(catalog)
    .WithReference(rabbitmq)
    .WaitFor(cache)
    .WaitFor(rabbitmq);
```

`WithReference(rabbitmq)` makes the RabbitMQ connection information available to each microservice, while `WaitFor(rabbitmq)` delays startup until the broker is ready.

Save the changes, make sure Docker Desktop is running, and start the AppHost project. The Aspire dashboard should now show RabbitMQ alongside the existing Catalog, Basket, PostgreSQL, and Redis resources.

Use the Aspire **Resources** dashboard to confirm that the RabbitMQ resource is running before moving on to the client-side messaging configuration.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_3.png)<br>
**Figure 9.3 – AppHost resources dashboard showing running containers, including rabbitmq, with endpoints and state indicators**

You can use the AppHost dashboard to verify the RabbitMQ credentials and the connection strings injected into the Catalog and Basket microservices. To do that, locate the **rabbitmq** container in the AppHost **Resources** list and open its resource details. Scroll down to the **Environment variables** section, where you can see variables such as `RABBITMQ_DEFAULT_USER` and `RABBITMQ_DEFAULT_PASS`.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_4.png)<br>
**Figure 9.4 – rabbitmq environment variables**

You can use these credentials to access the **RabbitMQ Management** interface. From the **rabbitmq** resource, select the provided management endpoint to open the **RabbitMQ Management** login page. Enter `guest` as the **username** and copy the password from the `RABBITMQ_DEFAULT_PASS` environment variable in the AppHost dashboard.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_5.png)<br>
**Figure 9.5 – RabbitMQ Management login page**

Next, verify that the RabbitMQ connection information has been injected into the microservices. Open the **Catalog** microservice in the AppHost dashboard and scroll down to the **Environment variables** section. You should see a RabbitMQ connection string, with a key containing `rabbitmq`. This connection string is injected through the `WithReference(rabbitmq)` method, allowing Catalog to connect to the RabbitMQ broker using AMQP.

Repeat the same check for the Basket microservice to confirm that it also has the RabbitMQ connection information.

With the environment variables and connection strings verified, you are ready to develop the shared messaging folders and classes for the `ProductPriceChanged` **integration event**.

# Defining shared integration events

With RabbitMQ running and the connection information available to both services, you can define the **message contract** that Catalog will publish and Basket will consume. In a production system, shared integration events are typically placed in a dedicated messaging or contracts library referenced by the participating services.

For this chapter, however, the event classes will be placed in the ServiceDefaults project to keep the example compact. Both Catalog and Basket microservices already reference this project, so they can access the same event definitions without adding another project to the solution. Placing them there is a convenience for the sample rather than a recommended production boundary.

In the ServiceDefaults project, create a `Messaging` folder and, inside it, an `Events` folder for the integration-event types.

Both Catalog and Basket microservices already reference ServiceDefaults, as shown by the existing project reference (The following code is part of the Basket microservice's project file):

```csproj
<ItemGroup>
<ProjectReference Include="..\ServiceDefaults\ServiceDefaults.csproj" />
</ItemGroup>
```

Inside `Messaging/Events`, first create `IntegrationEvent.cs`. This **base record** provides common metadata for integration events. Remove any unnecessary `using` statements. Define `IntegrationEvent` with the following properties, ensuring they are initialized exactly once upon creation:

```cs
public Guid EventId { get; } = Guid.NewGuid();
```

This property provides a stable, unique identifier for the event, which is critical for message tracking and **idempotency**.

```cs
public DateTime OccurredOn { get; } = DateTime.UtcNow;
```

This property records exactly when the event was created (in **UTC**) for accurate auditing and timeline diagnostics.

```cs
public string EventType => GetType().AssemblyQualifiedName;
```

This property exposes the fully qualified event type, which can be useful for diagnostics or routing scenarios. (**Note**: *It is safe* *to use an expression body here because the object's type does not change*).

These properties provide a common shape that domain-specific integration events can inherit.

The following code defines the base integration event record:

```cs
namespace ServiceDefaults.Messaging.Events;
public record IntegrationEvent
{
    public Guid EventId { get; } = Guid.NewGuid();
    public DateTime OccurredOn { get; } = DateTime.UtcNow;
    public string EventType => GetType().AssemblyQualifiedName!;
}
```

Next, create `ProductPriceChangedIntegrationEvent.cs` under the `Events` folder and inherit from `IntegrationEvent`. The event carries the product data the Basket microservice needs when reacting to a price change:

```cs
public int ProductId { get; set; } = default!;
```

The unique identifier for the product in the catalog.

```cs
public string Name { get; set; } = default!;
```

The product name.

```cs
public string Description { get; set; } = default!;
```

The product description.

```cs
public decimal Price { get; set; } = default!;
```

The current price of the product.

```cs
public string ImageUrl { get; set; } = default!;
```

The URL for the product image.

By publishing this event, the Catalog microservice can notify the Basket microservice that a product's price has changed, allowing the Basket service to update shopping carts accordingly.

The following code defines the `ProductPriceChangedIntegrationEvent` record:

```cs
namespace ServiceDefaults.Messaging.Events;
public record ProductPriceChangedIntegrationEvent : IntegrationEvent
{
    public int ProductId { get; set; } = default!;
    public string Name { get; set; } = default!;
    public string Description { get; set; } = default!;
    public decimal Price { get; set; } = default!;
    public string ImageUrl { get; set; } = default!;
}
```

As mentioned earlier, for a production architecture, consider moving these contracts to a dedicated shared messaging library so that ServiceDefaults remains focused on cross-cutting hosting concerns and the messaging boundary is explicit.

The next step is to develop client integration for each microservice that needs asynchronous communication.

# Configuring MassTransit for Catalog and Basket

With the shared event contract in place, the next step is to configure the messaging layer. This involves creating MassTransit **extension methods** to configure the RabbitMQ connection and adding them to the ServiceDefaults project. Centralizing this configuration allows each microservice to integrate with RabbitMQ using the connection string supplied by Aspire, without duplicating messaging configuration across projects.

Rather than using the native RabbitMQ client integration provided by Aspire, you will use MassTransit for client-side messaging. MassTransit uses the RabbitMQ connection string supplied by Aspire to publish and consume integration events while also providing features such as consumer registration, endpoint configuration, retry policies, and message scheduling. These capabilities simplify the implementation of event-driven communication across the application.

Let's start by adding the `MassTransit.RabbitMQ` package to ServiceDefaults and creating a reusable registration extension:

1. Open Visual Studio and go to the **ServiceDefaults** project.
2. Right-click **Dependencies** and select **Manage NuGet Packages**.
3. Click the **Browse** tab and search for `MassTransit.RabbitMQ`.
4. Download and install the `MassTransit.RabbitMQ` NuGet package under the **ServiceDefaults** project.

Installing the package in ServiceDefaults allows you to define the MassTransit configuration once and reuse it from Catalog and Basket through their existing project references.

After installing the package, you can confirm its presence by double-clicking the **ServiceDefaults** project and checking the project file. The following code in the project file shows the `MassTransit.RabbitMQ` package reference:

```csproj
<PackageReference Include="MassTransit.RabbitMQ" Version="8.3.6" />
```

Next, add a new class `MassTransitExtensions.cs` under the `Messaging` folder. This class will centralize the RabbitMQ and MassTransit registration shared by the microservices.

Create a static extension method named `AddMassTransitWithAssemblies` that accepts the assemblies MassTransit should scan for consumers and related components.

Inside this method, you use the `services.AddMassTransit` extension method, which comes from the MassTransit library and is the primary registration method. You then configure MassTransit as follows:

* Set the kebab-case **endpoint name formatter** to ensure endpoints follow a consistent naming schema, such as `product‑price‑changed`, by calling `config.SetKebabCaseEndpointNameFormatter()`.
* Set up **ephemeral saga state management** with `config.SetInMemorySagaRepositoryProvider()`.
* Configure consumers, saga state machines, sagas, and activities by passing the `assemblies` parameter to each respective method:

  ```cs
  config.AddConsumers(assemblies);
  config.AddSagaStateMachines(assemblies);
  config.AddSagas(assemblies);
  config.AddActivities(assemblies);
  ```

* Configure MassTransit to use RabbitMQ by calling `config.UsingRabbitMq((context, configurator) => { ... })`.

When configuring RabbitMQ, retrieve the `rabbitmq` connection string that Aspire injected into the microservice through `WithReference(rabbitmq)`.

Within the `UsingRabbitMq` configuration, retrieve the configuration and connection string as follows:

```cs
var configuration = context.GetRequiredService<IConfiguration>();
var connectionString = configuration.GetConnectionString("rabbitmq");
```

Then, configure the RabbitMQ host and endpoints:

```cs
configurator.Host(connectionString);
configurator.ConfigureEndpoints(context);
```

The following code shows the complete `AddMassTransitWithAssemblies` extension method:

```cs
using MassTransit;
using Microsoft.Extensions.DependencyInjection;
using System.Reflection;
namespace ServiceDefaults.Messaging
{
    public static class MassTransitExtensions
    {
        public static IServiceCollection AddMassTransitWithAssemblies
        (this IServiceCollection services, params Assembly[] assemblies)
        {
            services.AddMassTransit(config =>
            {
                config.SetKebabCaseEndpointNameFormatter();
                config.SetInMemorySagaRepositoryProvider();
                config.AddConsumers(assemblies);
                config.AddSagaStateMachines(assemblies);
                config.AddSagas(assemblies);
                config.AddActivities(assemblies);
                config.UsingRabbitMq((context, configurator) =>
                {
                    var configuration = context.GetRequiredService<IConfiguration>();
                    var connectionString = configuration.GetConnectionString("rabbitmq");
                    configurator.Host(connectionString);
                    configurator.ConfigureEndpoints(context);
                });
            });
            return services;
        }
    }
}
```

Save the file and build the solution to verify the shared MassTransit registration before applying it to the individual microservices.

Now, we need to register `AddMassTransitWithAssemblies` in both the Catalog and Basket microservices so that each service can participate in the RabbitMQ message flow.

First, we will add the MassTransit extension method to the Catalog microservice. Navigate to the `Program.cs` file of the Catalog project and, locate the section where you add services to the container. Add the MassTransit registration alongside the existing service registrations:

```cs
builder.Services.AddMassTransitWithAssemblies(
    Assembly.GetExecutingAssembly());
```

`Assembly.GetExecutingAssembly()` tells MassTransit to scan the Catalog assembly for consumers, sagas, and related messaging components.

To keep your `Program.cs` file clean, move the necessary `using` statements to your global `usings` file. For example, add the following lines to your global `usings` file:

```cs
global using ServiceDefaults.Messaging;
global using System.Reflection;
```

The resulting Catalog `Program.cs` includes the MassTransit registration alongside the existing database and `ProductService` registrations:

```cs
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<ProductDbContext>(connectionName: "catalogdb");
builder.Services.AddScoped<ProductService>();
builder.Services.AddMassTransitWithAssemblies(Assembly.GetExecutingAssembly());
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
app.UseMigration();
app.MapProductEndpoints();
app.UseHttpsRedirection();
app.Run();
```

Now, apply the same MassTransit registration to the Basket `Program.cs`:

```cs
builder.Services.AddMassTransitWithAssemblies(Assembly.GetExecutingAssembly());
```

Again, move the `using` statements to the global `usings` file for the Basket microservice:

```cs
global using ServiceDefaults.Messaging;
global using System.Reflection;
```

Your updated `Program.cs` for the Basket microservice should look like this:

```cs
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddRedisDistributedCache(connectionName: "cache");
builder.Services.AddScoped<BasketService>();
builder.Services.AddMassTransitWithAssemblies(Assembly.GetExecutingAssembly());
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

At this point, both services are configured to use the same RabbitMQ broker through MassTransit. Catalog will publish `ProductPriceChangedIntegrationEvent`, while Basket will provide the consumer that reacts to the event.

With the messaging infrastructure configured, you can now connect it to the product-update workflow.

# Publishing product-price-change events from Catalog

In this section, we will implement asynchronous communication between the Catalog and Basket microservices using RabbitMQ. Whenever a product price changes, the Catalog microservice will publish a `ProductPriceChangedIntegrationEvent`, which the Basket microservice—and any future subscribers—can consume independently.

Because this workflow crosses service and messaging boundaries, it is useful to include MassTransit operations in the application's distributed traces. This allows you to follow a message as it is published, sent through RabbitMQ, received, and consumed alongside the existing HTTP traces in the Aspire dashboard.

Before implementing the publisher, add MassTransit as an **OpenTelemetry** tracing source. In `Extensions.cs`, extend the existing tracing configuration by adding the MassTransit source alongside the ASP.NET Core and `HttpClient` instrumentation:

```cs
.WithTracing(tracing =>
{
    tracing.AddSource(builder.Environment.ApplicationName)
    .AddAspNetCoreInstrumentation()
    // Uncomment the following line to enable gRPC instrumentation (requires the Grpc.Net.Client package)
    //.AddGrpcClientInstrumentation()
    .AddHttpClientInstrumentation()
    .AddSource("MassTransit");
});
```

Adding `.AddSource("MassTransit")` enables MassTransit tracing activities to be captured as part of the application's distributed traces.

With tracing configured, you can now implement the event-driven workflow. Open `Catalog/Services/ProductService.cs`. We will update the `UpdateProductAsync` method so that Catalog publishes a `ProductPriceChangedIntegrationEvent` whenever a product's price changes.

The current implementation of the `UpdateProductAsync` method updates the product fields and saves the changes:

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

To publish the integration event, inject MassTransit's `IBus` interface into `ProductService`:

```cs
public class ProductService(ProductDbContext dbContext, IBus bus)
{
    // ...
}
```

`IBus` is provided by the MassTransit registration and exposes the `Publish` operation used to publish integration events to RabbitMQ.

Next, update `UpdateProductAsync` to compare the existing product price with the incoming price. If the price has changed, create a `ProductPriceChangedIntegrationEvent` containing the relevant product information and publish it using the `bus.Publish` method before continuing with the update:

```cs
public async Task UpdateProductAsync(
    Product updatedProduct,
    Product inputProduct)
{
    // If the price has changed, publish the integration event
    if (updatedProduct.Price != inputProduct.Price)
    {
        var integrationEvent = new ProductPriceChangedIntegrationEvent
        {
            ProductId = updatedProduct.Id, // ID comes from the database entity
            Name = inputProduct.Name,
            Description = inputProduct.Description,
            Price = inputProduct.Price,
            ImageUrl = inputProduct.ImageUrl
        };
        await bus.Publish(integrationEvent);
    }
    // Update product with new values
    updatedProduct.Name = inputProduct.Name;
    updatedProduct.Description = inputProduct.Description;
    updatedProduct.ImageUrl = inputProduct.ImageUrl;
    updatedProduct.Price = inputProduct.Price;
    dbContext.Products.Update(updatedProduct);
    await dbContext.SaveChangesAsync();
}
```

Whenever the price changes, the Catalog microservice publishes the integration event to RabbitMQ, allowing interested consumers, such as the Basket microservice, to react independently.

This implementation introduces a **dual-write** concern. The dual-write problem occurs when you attempt to write to two separate distributed systems as part of the same operation. In this case, updating the Catalog database and publishing the event to RabbitMQ are separate operations. If one succeeds while the other fails, the two systems can become inconsistent. For example, if the database transaction commits successfully but the subsequent event publish fails (perhaps due to a network blip with RabbitMQ), the Catalog will reflect the new price, but downstream services will never be notified.

In production, an **outbox pattern** is commonly used to address this problem. The outgoing event is stored in the same database transaction as the business update and published only after that transaction commits successfully. To keep this sample focused on the messaging workflow, we will not add an outbox here.

# Consuming product-price-change events in Basket

The Catalog microservice can now publish the event, so the next step is to handle it in the Basket outbox pattern. You will create a MassTransit consumer that receives `ProductPriceChangedIntegrationEvent` and delegates the basket update to `BasketService`. This will complete the end-to-end asynchronous flow.

In the Basket microservice project, create an `EventHandlers` folder and add a new class called `ProductPriceChangedIntegrationEventHandler.cs`.

The following code creates the initial class in the new folder:

```cs
namespace Basket.EventHandlers;
public class ProductPriceChangedIntegrationEventHandler
{
}
```

Next, we inject `BasketService` as a primary constructor and implement the `IConsumer<ProductPriceChangedIntegrationEvent>` interface from MassTransit. This interface requires you to implement the `Consume` method, which will handle the event when it is received.

The following code shows the updated class definition with the interface and constructor:

```cs
using MassTransit;
using ServiceDefaults.Messaging.Events;
namespace Basket.EventHandlers;
public class ProductPriceChangedIntegrationEventHandler(BasketService service)
: IConsumer<ProductPriceChangedIntegrationEvent>
{
}
```

Now, implement the `Consume` method. In this method, you retrieve the event context provided by MassTransit and RabbitMQ, which contains the product ID and new price. You then call the `UpdateBasketItemProductPrices` method on the injected `BasketService`, passing the product ID and price from the event.

The following code implements the `Consume` operation:

```cs
public async Task Consume(ConsumeContext<ProductPriceChangedIntegrationEvent> context)
{
    // find products on basket and update price
    await service.UpdateBasketItemProductPrices(
        context.Message.ProductId, context.Message.Price);
}
```

When the Basket `microservice` receives a `ProductPriceChangedIntegrationEvent`, the consumer passes the affected product ID and new price to `BasketService`, which is responsible for updating the corresponding basket data stored in Redis.

To complete the consumer path, implement `UpdateBasketItemProductPrices` in `BasketService`. The service already uses `IDistributedCache` as an abstraction for accessing the Redis-backed basket cache. The new method will retrieve the user's basket, update the affected product price, and save the modified basket back to Redis.

One limitation of `IDistributedCache` is that it does not provide a way to enumerate all cache keys. For this reason, the sample updates the basket for the fixed user `swn` only. This keeps the example focused on the messaging flow. In a production implementation, you would need a storage strategy that can efficiently identify all baskets containing the affected product.

The following code implements the `UpdateBasketItemProductPrices` method in the `BasketService` class:

```cs
internal async Task UpdateBasketItemProductPrices(int productId, decimal price)
{
    // IDistributedCache not supported list of keys function
    // https://github.com/dotnet/runtime/issues/36402
    var basket = await GetBasket("swn");
    var item = basket!.Items.FirstOrDefault(
        x => x.ProductId == productId);
    if (item != null)
    {
        item.Price = price;
        await cache.SetStringAsync(
            basket.UserName, JsonSerializer.Serialize(basket));
        }
}
```

The method retrieves the `swn` basket, finds the item with the matching `productId`, updates its price, and writes the modified basket back to Redis using `SetStringAsync`.

With the publisher and consumer in place, you can now test the complete event-driven workflow.

# Testing the asynchronous communication flow

In this test, you will create a basket, change a product price in Catalog, observe the resulting event in RabbitMQ, and confirm that Basket updates the product price stored in Redis.

Before sending the requests, we need to set breakpoints at the key points in the workflow so that you can follow the publish and consume path.

Let's start in `Catalog/ProductEndpoints.cs` at the `PUT` endpoint that updates a product:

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

Set a breakpoint on the call to `UpdateProductAsync`, which hands the update to the Catalog business layer.

```cs
await service.UpdateProductAsync(updatedProduct, inputProduct);
```

This lets you observe when the request leaves the endpoint and enters the Catalog business layer.

Next, open `ProductService.UpdateProductAsync` and set a breakpoint on the event publication. The method checks whether the product price has changed and, if so, creates and publishes a `ProductPriceChangedIntegrationEvent`:

```cs
public async Task UpdateProductAsync(
    Product updatedProduct,
    Product inputProduct)
{
    // 1. Determine whether the price has changed
    bool priceChanged = updatedProduct.Price != inputProduct.Price;
    // 2. Update the product with the new values
    updatedProduct.Name = inputProduct.Name;
    updatedProduct.Description = inputProduct.Description;
    updatedProduct.ImageUrl = inputProduct.ImageUrl;
    updatedProduct.Price = inputProduct.Price;
    dbContext.Products.Update(updatedProduct);
    await dbContext.SaveChangesAsync();
    // 3. Publish the integration event only after a successful save
    if (priceChanged)
    {
        var integrationEvent = new ProductPriceChangedIntegrationEvent
        {
            ProductId = updatedProduct.Id,
            Name = updatedProduct.Name,
            Description = updatedProduct.Description,
            Price = updatedProduct.Price,
            ImageUrl = updatedProduct.ImageUrl
        };
        await bus.Publish(integrationEvent);
    }
}
```

Set the breakpoint on:

```cs
await bus.Publish(integrationEvent);
```

This lets you observe when Catalog publishes the integration event through MassTransit.

On the Basket side, open `ProductPriceChangedIntegrationEventHandler.cs` and set a breakpoint inside `Consume`. This lets you observe when MassTransit delivers the event from RabbitMQ to the Basket consumer:

```cs
public class ProductPriceChangedIntegrationEventHandler :  IConsumer<ProductPriceChangedIntegrationEvent>
{
    public async Task Consume(ConsumeContext<ProductPriceChangedIntegrationEvent> context)
    {
        // find products on basket and update price
        await service.UpdateBasketItemProductPrices(
    context.Message.ProductId, context.Message.Price);
    }
}
```

Finally, open `BasketService.UpdateBasketItemProductPrices` and set a breakpoint where the matching basket item is updated. This lets you confirm that the consumed event is applied to the Redis-backed basket:

```cs
internal async Task UpdateBasketItemProductPrices(int productId, decimal price)
{
    // IDistributedCache not supported list of keys function
    // https://github.com/dotnet/runtime/issues/36402
    var basket = await GetBasket("swn");
    var item = basket!.Items.FirstOrDefault(x => x.ProductId == productId);
    if (item != null)
    {
        item.Price = price;
        await cache.SetStringAsync(basket.UserName, JsonSerializer.Serialize(basket));
    }
}
```

With these breakpoints in place, you are ready to exercise the workflow end to end.

First, create or update the basket for user `swn` by sending the `POST` request from `Basket.http`. This establishes the shopping-cart data in Redis before you change the product price in Catalog.

The following request creates the basket with two items:

```http
POST {{Basket_HostAddress}}/swn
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
    }]
}
```

The request returns `201 Created`, and the basket is stored in Redis. The response shows the current Catalog prices applied when the basket was created:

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
    }],
    "totalPrice": 64.97
}
```

This establishes `19.99` as the initial price of the Solar Powered Flashlight before the asynchronous update.

Next, switch to `Catalog.http` and send a `PUT` request that changes the price of product 1:

```http
PUT {{Catalog_HostAddress}}/1
Content-Type: application/json
{
    "name": "Solar Powered Flashlight",
    "description": "A fantastic product for outdoor enthusiasts",
    "price": 5.99,
    "imageUrl": "product1.png"
}
```

This request changes the Solar Powered Flashlight price from `19.99` to `5.99`. That price change triggers the asynchronous workflow.

Execution should first stop at the breakpoint in the Catalog `PUT` endpoint. When you continue, `ProductService.UpdateProductAsync` detects the price change and reaches the breakpoint on:

```cs
await bus.Publish(integrationEvent);
```

Continue execution again. MassTransit publishes the `ProductPriceChangedIntegrationEvent` to RabbitMQ, which routes it to the Basket consumer.

Execution should then stop inside `ProductPriceChangedIntegrationEventHandler.Consume`, confirming that Basket has received the event. The consumer passes the product ID and new price to:

```cs
await service.UpdateBasketItemProductPrices(
    context.Message.ProductId,
    context.Message.Price);
```

Continue to the breakpoint in `BasketService.UpdateBasketItemProductPrices`. Here, the Basket service finds product `1` in the swn basket, changes its price to 5.99, and writes the updated basket back to Redis.

The complete path is therefore:

```markdown
Catalog PUT request
  ↓
ProductService
  ↓
MassTransit publishes event
  ↓
RabbitMQ
  ↓
Basket consumer
  ↓
BasketService
         ↓
Redis
```

```mermaid
flowchart TD
    PutReq["Catalog PUT request"] --> ProdSvc["ProductService"]
    ProdSvc --> Pub["MassTransit publishes event"]
    Pub --> Rabbit["RabbitMQ"]
    Rabbit --> Consumer["Basket consumer"]
    Consumer --> BasketSvc["BasketService"]
    BasketSvc --> Redis["Redis"]
```

While stepping through these breakpoints, the HTTP request might exceed the configured timeout before the workflow finishes. If this happens, disable the breakpoints and resend the request so that the complete workflow can execute without interruption.

For example, you might see an error similar to the following:

```markdown
The request was canceled due to the configured timeout of 20 seconds elapsing.
```

Once the workflow has completed, you can verify the messaging path through the **RabbitMQ Management** interface and the **Aspire dashboard**.

Open the **RabbitMQ Management dashboard** and inspect the overall message rates, queue status, and connection activity.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_6.png)<br>
**Figure 9.6 – RabbitMQ Management dashboard showing message rates, queue status, and connection statistics for the integration event workflow**

Next, open the **Connections** tab. You should see active connections for the Catalog and Basket microservices.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_7.png)<br>
**Figure 9.7 – RabbitMQ Management dashboard Connections tab showing Basket and Catalog microservices as active connections**

Then, open the **Queues and Streams** tab and locate the `product‑price‑changed‑integration‑event‑handler` queue used by the Basket consumer.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_8.png)<br>
**Figure 9.8 – RabbitMQ Management dashboard Queues and Streams tab showing the product-price-changed-integration-event-handler queue**

Open the queue to inspect its consumer status and message activity.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_9.png)<br>
**Figure 9.9 – RabbitMQ Management dashboard showing details for the product-price-changed-integration-event-handler queue**

Finally, return to `Basket.http` and send a `GET` request for the `swn` basket. The first product price should now be `5.99` instead of `19.99`, confirming that the asynchronous event updated the shopping cart.

```http
GET {{Basket_HostAddress}}/swn
Accept: application/json
```

After the event has been consumed, the price of product 1 should now be `5.99` instead of `19.99`:

```json
{
    "userName": "swn",
    "items": [
    {
        "quantity": 2,
        "color": "Red",
        "productId": 1,
        "price": 5.99,
        "productName": "Solar Powered Flashlight" },
     ...
    ],
    "totalPrice": 36.97
}
```

This confirms that the product-price-change event published by Catalog was consumed by Basket and applied to the shopping cart stored in Redis.

You can also inspect the **Catalog** trace in the Aspire dashboard. From the **Resources** view, open the Catalog resource and select **Traces**. The trace shows the HTTP `PUT` request that starts the asynchronous workflow, the update to the Postgres database, the publishing of the `ProductPriceChangedIntegrationEvent` to RabbitMQ, and the consumption of the event by the Basket microservice, which updates the shopping cart items in the cache accordingly.

Together, the updated basket, RabbitMQ activity, and Aspire trace confirm that the event moved from Catalog to Basket asynchronously, without requiring a direct synchronous call between the two services.

*Figure 9.1**0* shows the AppHost trace for the product update, including the MassTransit send and Basket event-consumption spans.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_9_10.png)<br>
**Figure 9.10 – AppHost trace showing the Catalog PUT /products/{id} operation, MassTransit RabbitMQ send, and event consumption by the Basket microservice, with detailed span and messaging metadata**

# Summary

In this chapter, we implemented asynchronous communication between the Catalog and Basket microservices using Aspire, RabbitMQ, and MassTransit. We began by defining the product-price-change workflow, adding RabbitMQ as an AppHost backing service, and connecting both microservices to the broker. We then created the shared `ProductPriceChangedIntegrationEvent` contract and configured MassTransit to support the publish/subscribe flow between the services.

Next, we updated the Catalog microservice to publish an integration event whenever a product price changes and created a Basket consumer to receive that event and update the corresponding shopping-cart price stored in Redis. Along the way, we also examined the dual-write concern that arises when publishing an event and updating the Catalog database as separate operations, and suggested the outbox pattern as a production-oriented approach for keeping these operations consistent.

Finally, we tested the workflow end to end by changing a product price in Catalog, tracing the event through RabbitMQ and MassTransit, confirming its consumption in Basket, and verifying the resulting update in Redis. With this event-driven communication path in place, Catalog can now propagate product-price changes to Basket asynchronously, without requiring a direct request from the consuming service.

With communication between the microservices now established, in the next chapter, we will turn to securing the application. We will introduce Keycloak as an **identity provider** and protect the Basket microservice so that its endpoints can be accessed only by authenticated users.

