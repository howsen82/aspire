# 7 Components for Messaging and Caching

### This chapter covers

* The fundamental concepts of message queues and message brokers.
* Integrating message brokers like RabbitMQ and Azure Storage Queues with .NET Aspire.
* The fundamentals of distributed cache and using distributed locking for thread safety.
* Using Redis to implement both distributed locking and caching.
* Enabling the Redis management platform in Aspire.

It's very common for distributed applications to have independent, self-contained services that communicate with each other using message brokers.

A message broker is a software system that mediates communication between applications, services, or microservices, enabling them to exchange information without being directly connected. It helps by managing the sending, receiving, and routing of messages between systems, which is especially useful in distributed architectures where services often need to communicate asynchronously.

Typically, this functionality is facilitated via messaging queues. This is when a service posts a message on a queue without knowing (or even caring) where it will end up. Another service subscribes to this queue. This receiver service reads the messages from the queue in the same order as they come.

When such a service receives a message, it reads it, extracts any data from it, and performs some actions. Once the message is processed, it's either taken off the queue forever or is marked as processed, depending on a specific message broker implementation. Then the next message in the queue is processed. And so on.

.NET Aspire has a number of built-in components that can act as message brokers. In this chapter, we will look at two of them - RabbitMQ and Azure Queue Storage. However, as we shall see shortly, both of these message broker types rely on the same fundamental principles, which will be equally applicable to other types of message broker technologies.

Figure 7.1 outlines what these principles are. It shows two typical modes of working with a message broker:

1. A queue-based processing, where there is typically only one subscriber to the queue, and once a message has been received and processed by a subscriber, it becomes unavailable.
2. A topic-based processing, where there can be many subscribers, and each of them receives a copy of the next message from the queue.

##### Figure 7.1 Message broker workflows

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image001.png)

## 7.1 Working with RabbitMQ

RabbitMQ is a popular open-source message broker designed to facilitate communication between distributed systems by managing and routing messages between applications. Built on the Advanced Message Queuing Protocol (AMQP), RabbitMQ enables reliable, asynchronous message delivery across different services, making it particularly well-suited for microservices and event-driven architectures.

RabbitMQ's relative ease of use, extensive documentation, and flexibility make it a go-to choice for developers building reliable, event-driven systems.

The complete system implementation that relies on RabbitMQ as its message broker can be found here:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProjectWithRabbitMq/AspireApp>

In this implementation, we still have two applications hosted by Aspire:

* **AspireApp.ApiService**, which consists purely of server-side functionality.
* **AspireApp.Web**, which comes with a Blazor-based UI.

However, unlike our previous examples, there is now no direct communication between the two applications. The `AspireApp.ApiService` application generates data and sends it to a queue inside the message broker. The `AspireApp.Web` application then retrieves this data from the queue and stores it in its own memory. When the user opens the page in a browser that relies on this data, it's retrieved from the application memory and displayed in the browser. Figure 7.2 shows the new workflow.

##### Figure 7.2 Exchanging data between back-end and front-end via a message broker

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image002.png)

### 7.1.1 Hosting a RabbitMQ component

To host a RabbitMQ component, we will need to add the following NuGet package to the Aspire host project:

**Aspire.Hosting.RabbitMQ**

Then, to add a RabbitMQ container via the component package, we would have the following code in the `Program.cs` file:

```cs
var rabbitmq = builder.AddRabbitMQ("rabbitmq");

builder
   .AddProject<Projects.AspireApp_ApiService>(
       "apiservice")
   .WaitFor(rabbitmq)
   .WithReference(rabbitmq);

builder.AddProject<Projects.AspireApp_Web>(
       "webfrontend")
   .WithExternalHttpEndpoints()
   .WaitFor(rabbitmq)
   .WithReference(rabbitmq);
```

Please note that we are adding the RabbitMQ component reference, which is represented by the **rabbitmq** variable, to both the web front-end and the API services. This is because both applications need to connect to the same queue. One application will publish messages to the queue, while the other application will read from it.

We are now ready to start setting up RabbitMQ dependencies inside our services hosted by Aspire, which will allow us to send and consume messages across these services.

### 7.1.2 Sending messages via RabbitMQ

In our example setup, the API service publishes the messages on a queue in RabbitMQ. To integrate this service with RabbitMQ, we will need to install the following NuGet package:

**Aspire.RabbitMQ.Client**

Then, we will need to add the following code to the `Program.cs` file, using the original name we registered the RabbitMQ component with as a parameter:

```cs
builder.AddRabbitMQClient("rabbitmq");
```

**Please note:** just like we saw with Cosmos DB in the previous chapter, the RabbitMQ infrastructure inside the component may not yet be fully ready, even if the container itself is already marked as **Running** in the Aspire dashboard. However, this time, the errors will occur during the original service registration in the above method, as this is the method that attempts to establish a connection to the message broker.

The good news is that the underlying middleware will still carry on making attempts to retry. The bad news is that every unsuccessful attempt to connect will show an error on the dashboard. To prevent these errors from being shown, we can put some sort of retry logic in place before we attempt to establish the connection. There are multiple ways of doing this, but in our solution, it's a matter of putting a simple 10-second delay before the registration method:

```cs
await Task.Delay(10000);
```

Please note that this is an oversimplified solution and is probably too crude to be used in production. It's there to provide a simplified way of demonstrating how we would have to deal with this problem.

However, if we are attempting to connect to an existing RabbitMQ resource, this will not be a problem, as the resource would have already started.

Next, we have the following code in the middleware pipeline in the same file:

```cs
using (var scope = app.Services.CreateScope())
{
   var connection = scope.ServiceProvider
       .GetRequiredService<IConnection>();

   using IModel channel = connection.CreateModel();
}
```

In this code, we are resolving an instance of a class inheriting from the `IConnection` interface, which we previously registered via the `AddRabbitMQClient()` method. Then, we are creating a channel we can connect to.

After this, we have the following code:

```cs
channel.QueueDeclare(queue: "weather",
               durable: false,
               exclusive: false,
               autoDelete: false,
               arguments: null);
```

This is where we create a message queue with the name **weather**. We also configure some settings on the queue, which are as follows:

* **durable:** Determines whether the queue should survive a RabbitMQ server restart. When set to **false**, the queue will not be saved to disk and will be lost if RabbitMQ restarts. If set to **true**, the queue persists even after a server restart.
* **exclusive:** Indicates whether the queue is exclusive to this connection. When set to `true`, the queue can only be used by the current connection and is deleted once the connection is closed. Here, **false** means the queue can be used by multiple connections and won't be deleted on connection close.
* **autoDelete:** Specifies whether the queue should be deleted automatically when the last consumer unsubscribes. With **false**, the queue will not be deleted even if no consumers are listening to it.
* **arguments:** Optional additional arguments for the queue. Passing **null** means there are no extra configurations for this queue. Arguments can be used to set policies like message lifespan, known as Time to Live (TTL), maximum length of the message, and other similar parameters.

Once we created the queue, we executed the following code to publish messages on it in a loop:

```cs
foreach (int i in Enumerable.Range(1, 5))
{
   var message = new WeatherForecast
   (
       DateOnly.FromDateTime(
           DateTime.Now.AddDays(i)),
       Random.Shared.Next(-20, 55),
       summaries[Random.Shared.Next(
           summaries.Length)]
   );

   var body = Encoding.UTF8.GetBytes(
       JsonSerializer.Serialize(message));

   // Publish the message to the queue
   channel.BasicPublish(exchange: "",
           routingKey: "weather",
           basicProperties: null,
           body: body);
}
```

As we can see, each message represents a JSON-serialized weather forecast entry. Now, let's have a look at the code that consumes those messages.

### 7.1.3 Consuming RabbitMQ messages

As we discussed before, the application that will be consuming the queue messages is the web front-end application. We use the same client NuGet package as we used in the message publisher application, which is as follows:

**Aspire.RabbitMQ.Client**

Once again, we use the same code in the `Program.cs` file to register all the required RabbitMQ dependencies and connect the RabbitMQ instance:

```cs
builder.AddRabbitMQClient("rabbitmq");
```

But this time, there are certain things we do differently. For example, we have the `WeatherApiClient` class with the following structure:

```cs
using RabbitMQ.Client;
using RabbitMQ.Client.Events;
using System.Text;
using System.Text.Json;

namespace AspireApp.Web;

public class WeatherApiClient(
   IConnection connection) :
   BackgroundService
{
   private readonly List<WeatherForecast> forecasts =
       new List<WeatherForecast>();
   ....
}
```

This class inherits from the `BackgroundService` base class, which allows us to run this service in the background when the application starts. It also accepts an instance of the `IConnection` type into its constructor, which is registered when we register the RabbitMQ dependencies in the application startup code.

In this class, we have a method with the following signature, which is invoked by the background task runtime:

```cs
protected async override Task ExecuteAsync(
   CancellationToken cancellationToken)
{
    ....
}
```

The code inside this method starts with the following code, which creates a channel and connects to a queue with the same name and parameters we looked at earlier:

```cs
using IModel channel = connection.CreateModel();

channel.QueueDeclare(queue: "weather",
       durable: false,
       exclusive: false,
       autoDelete: false,
       arguments: null);
```

Then, we add a consumer logic, which gets invoked when we receive any message on the queue:

```cs
var consumer = new EventingBasicConsumer(channel);

consumer.Received += (model, eventArg) =>
{
   var body = eventArg.Body.ToArray();
   var message = Encoding.UTF8.GetString(body);
   Console.WriteLine($" [x] Received {message}");

   forecasts.Add(
       JsonSerializer
           .Deserialize<WeatherForecast>(message));
};
```

In this case, we assume that the message is a JSON that adheres to the structure of the `WeatherForecast` type, so we deserialize it into this type and add it to the in-memory `forecasts` list.

Finally, the following code makes the consumer listen to the messages:

```cs
channel.BasicConsume(queue: "weather",
   autoAck: true,
   consumer: consumer);
```

Then, we have the following method that allows external classes to retrieve the weather forecasts from the in-memory list. This method is invoked when the user navigates to the **Weather** page in the Blazor application:

```cs
public async Task<WeatherForecast[]>
   GetWeatherAsync(
       int maxItems = 10,
       CancellationToken cancellationToken = default)
{
   return forecasts.Take(maxItems).ToArray();
}
```

The final thing is that we must not forget to register our service both as a singleton and as a hosted service via the following code in the `Program.cs` file:

```cs
builder.Services
   .AddSingleton<WeatherApiClient>();
builder.Services
   .AddHostedService(sp =>
       sp.GetRequiredService<WeatherApiClient>());
```

To test that our setup works, we can launch the distributed Aspire application, wait for all the services to start, navigate to the **Weather** page of the web front-end application, and see if the weather forecasts are displayed.

This completes an overview of how to connect services hosted by .NET Aspire to RabbitMQ. Let's now look at another message broker, which is Azure Queue Storage.

## 7.2 Working with Azure Queue Storage

Azure Queue Storage is a service within Microsoft Azure. In fact, it's not a separate service, but, as we discussed in **Chapter 3**, it's part of an Azure Storage Account, alongside Azure Table Storage and Azure Blob Storage.

Azure Queue Storage provides a simple, reliable, and scalable way to store large numbers of messages for asynchronous communication between applications or services. Unlike other messaging solutions like Azure Service Bus or RabbitMQ, which offer advanced messaging features, Azure Queue Storage is a straightforward, cloud-based queue storage service designed for basic task management and simple communication needs.

Our complete solution that uses Azure Queue Storage can be found here:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProjectWithQueueStorage/AspireApp>

We use the same principles as we used with RabbitMQ. The `AspireApp.ApiService` application generates the messages and puts them in a queue. The `AspireApp.Web` application consumes the messages, stores them in its own memory, and displays them in the browser when the data is requested.

### 7.2.1 Hosting an emulated Azure Queue Storage component

Azure Queue Storage is part of a standard Azure Storage component, along with Table Storage and Blob Storage. Therefore, we will need to reference the same NuGet package in the Aspire host project, which is as follows:

**Aspire.Hosting.Azure.Storage**

Then, this is how we create the Queue Storage reference in the `Program.cs` file and pass it to both the web front-end and the API services:

```cs
var queues = builder.AddAzureStorage("storage")
       .RunAsEmulator()
       .AddQueues("queues");

builder
   .AddProject<Projects.AspireApp_ApiService>(
       "apiservice")
   .WaitFor(queues)
   .WithReference(queues);

builder.AddProject<Projects.AspireApp_Web>(
   "webfrontend")
   .WithExternalHttpEndpoints()
   .WaitFor(queues)
   .WithReference(queues);
```

Now, we are ready to start sending and receiving messages.

### 7.2.2 Sending messages via Azure Queue Storage

The NuGet package we need to reference from both our web front-end and API projects is as follows:

**Aspire.Azure.Storage.Queues**

This is how we then register the Queue Storage client in the `Program.cs` file of both applications:

```cs
builder.AddAzureQueueClient("queues");
```

Please note that the name we pass into the method is the same name that we registered the Storage Queue reference within the Aspire host project.

Then, in the `Program.cs` file of the API project, we have the following block, where we resolve the registered instance of the `QueueServiceClient` type, which allows us to interact with the Queue Storage:

```cs
using (var scope = app.Services.CreateScope())
{
   var queueServiceClient = scope.ServiceProvider
       .GetRequiredService<QueueServiceClient>();
   var queueClient = queueServiceClient
       .GetQueueClient("weather-forecasts");
   queueClient.CreateIfNotExists();
}
```

We are creating a queue with the name **weather-forecasts** if it doesn't exist already.

Then, in the same block of code, we have the following logic, which puts several weather forecast objects on the queue:

```cs
for (int i = 1; i < 6; i++)
{
   var message = new WeatherForecast
   (
       DateOnly.FromDateTime(
           DateTime.Now.AddDays(i)),
       Random.Shared.Next(-20, 55),
       summaries[Random.Shared.Next(
           summaries.Length)]
   );

   queueClient.SendMessage(
       JsonSerializer.Serialize(message));
}
```

This is all in terms of the publishing part. As we can see, Azure Storage Queues are simpler to work with than RabbitMQ. Now, let's move on to the consuming part.

### 7.2.3 Consuming Azure Queue Storage messages

If we open our web front-end project, we will see that the definition of our `WeatherApiClient` class is as follows:

```cs
using Azure.Storage.Queues;
using Azure.Storage.Queues.Models;
using System.Text.Json;

namespace AspireApp.Web;

public class WeatherApiClient(
   QueueServiceClient queueServiceClient) :
   BackgroundService
{
   private readonly List<WeatherForecast> forecasts =
       new List<WeatherForecast>();

  ....
}
```

We are injecting an instance of the `QueueServiceClient` type into its constructor.

Then, we have the following method definition, which will be invoked by the hosted service runtime in the background when the application starts:

```cs
protected async override Task ExecuteAsync(
   CancellationToken cancellationToken)
{
    ....
}
```

This method consumes messages from the queue, which looks like this:

```cs
var queueClient = queueServiceClient
   .GetQueueClient("weather-forecasts");
await queueClient.CreateIfNotExistsAsync();

QueueMessage[] messages = queueClient
   .ReceiveMessages(maxMessages: 10);

foreach (QueueMessage message in messages)
{
   forecasts.Add(JsonSerializer
       .Deserialize<WeatherForecast>(
           message.MessageText));
}
```

Once again, we are deserializing each message as `WeatherForecast` and storing it in the in-memory collection.

Finally, we have the following method to retrieve the weather forecasts:

```cs
public async Task<WeatherForecast[]> GetWeatherAsync(
   int maxItems = 10,
   CancellationToken cancellationToken = default)
{
   return forecasts.Take(maxItems).ToArray();
}
```

And let's not forget to register this class as a background service in the `Program.cs` file:

```cs
builder.Services
   .AddSingleton<WeatherApiClient>();
builder.Services
   .AddHostedService(sp =>
       sp.GetRequiredService<WeatherApiClient>());
```

This concludes our overview of using Azure Queue Storage inside a distributed Aspire application.

.NET Aspire supports a variety of message brokers. In this chapter, we looked at two of them. However, the underlying principles would be the same for any other message broker type.

Message brokers are an important part of almost any distributed architecture, as not all communication between different services should happen synchronously. By using message queues, applications can process the messages in the background without impacting any user experience.

## 7.3 Overview of distributed cache and lock

Distributed caching is a mechanism for storing frequently accessed data in a shared, high-performance data store that spans multiple servers or nodes. This type of caching is typically used to improve application performance and scalability in distributed systems.

When we use a cache, we store data in random-access memory (RAM) rather than on a disk. Reading data from RAM is much faster than interacting with storage disks; therefore, caches significantly improve application performance, which is especially important while dealing with large volumes of data.

When we use a tool like Redis, the same cache can be shared between separate applications and even separate physical machines. If one application populates the cache, other applications can access it too. This is why such a cache is referred to as distributed. Figure 7.3 demonstrates how, with distributed caching, several applications can have access to the same cache, even if it wasn't a specific application that originally populated it.

##### Figure 7.3 Multiple applications accessing the same distributed cache.

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image003.png)

Distributed locking is a technique used to manage concurrent access to shared resources in a distributed system. It ensures that only one process (or thread) can access a resource at a time, preventing race conditions and ensuring consistency.

Distributed lock uses a distributed cache. It's just a special data structure within the cache that is used for locking. Again, because it's distributed, it can be used to lock resources not only for separate threads within the same application but also for completely separate applications. Figure 7.4 demonstrates this principle.

##### Figure 7.4 Distributed locking controls what application can access a database resource

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image004.png)

Distributed locking is often implemented by the same tools and mechanisms that enable distributed caching. A distributed lock is, in a way, a type of cache, where named locks are cached in memory, which can be on another machine. Let's see how both these techniques can be enabled by using Redis.

## 7.4 Setting up Redis for caching and locking

To demonstrate how both these mechanisms can be applied in applications hosted by .NET Aspire, we will use the following setup:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireWithDistributtedCache/EcommercePlatform>

This solution represents a simplified e-commerce app that allows the shop admins to manage product information and prices. It consists of the following projects:

* **EcommercePlatform.AppHost**: Aspire host application.
* EcommercePlatform.ServiceDefaults: The shared components.
* **EcommercePlatform.ApiService**: The API back-end for data management.
* **EcommercePlatform.Web**: The front end of the product management system.

Next, we will add the necessary dependencies to the Aspire host to make it host a Redis component.

### 7.4.1 Installing a Redis Component

The Redis component is installed by adding the following NuGet package to the Aspire host application:

**Aspire.Hosting.Redis**

It's the same package we used in Chapter 2 to demonstrate the output caching. The component will contain a Redis instance, just like we did before. Only that we will be using it for a different purpose.

The code inside our `Program.cs` file will look as follows:

```cs
var builder =
   DistributedApplication.CreateBuilder(args);

var cache = builder.AddRedis("cache")
   .WithRedisCommander();

var apiService = builder
   .AddProject<Projects.EcommercePlatform_ApiService>(
      "apiservice")
   .WithReference(cache);

builder.AddProject<Projects.EcommercePlatform_Web>(
   "webfrontend")
   .WithExternalHttpEndpoints()
   .WithReference(apiService);

builder.Build().Run();
```

We are creating a Redis component instance and passing its reference to the API application. However, please note the invocation of `WithRedisCommander()`. This call will create an instance of another container with the service called Redis Commander. We will be able to use this service from the Aspire dashboard to manage data inside Redis directly via the browser. We will cover this later.

Next, we will go to the API application and install the Redis client, which will allow us to do distributed caching.

### 7.4.2 Installing the Redis client for distributed caching

The NuGet package we will need to install to enable distributed caching in Redis is as follows:

**Aspire.StackExchange.Redis.DistributedCaching**

Then, we will have the following invocation inside the `Program.cs` file to instantiate the Redis cache client and make it connect to the Redis container hosted by Aspire:

```cs
builder.AddRedisDistributedCache(connectionName: "cache");
```

Please note that the `connectionName` parameter matches the name of the Redis resource we registered in the .NET Aspire host. In our example, it's `cache`.

Inside the shared class library project, `EcommercePlatform.ServiceDefaults`, we will create a `Product` record, which will represent a single product entity:

```cs
namespace EcommercePlatform.ServiceDefaults.Dtos;

public record Product(
   int Id,
   string Name,
   decimal Price);
```

After this, we will go back to the `Program.cs` file of the API application and create the following list of products. It will mimic a database table:

```cs
List<Product> products = new()
{
   new(1, "Mouse", 9.99M),
   new(2, "Keyboard", 15.99M),
   new(3, "Printer", 199.99M),
   new(4, "PC Monitor", 399.99M),
   new(5, "Laptop Computer", 899.99M),
   new(6, "Gaming PC", 1699.99M),
};
```

The next step would be to add an endpoint that returns all products. It will look as follows:

```cs
app.MapGet("/api/products/", () =>
{
   return Results.Ok(products);
});
```

We now have a basic application setup. Next, we will add the distributed cache.

### 7.4.3 Using a distributed cache

We will add the endpoint shown in Listing 7.1 that will return a single product to the calling client.

##### Listing 7.1 Delivering a product item from the cache

```cs
app.MapGet("/api/products/{productId}",
   async (int productId, IDistributedCache cache) =>
{
   if (!products.Any(p => p.Id == productId))
   {
       return Results.NotFound(
           $"Product {productId} not found");
   }

   string cacheKey = $"Product_{productId}";
   string? cachedProduct =
       await cache.GetStringAsync(cacheKey);

   if (cachedProduct is not null)
   {
       return Results.Ok(
           JsonSerializer.Deserialize<Product>(
               cachedProduct));
   }

   // Simulate a database call
   Product product =
       await GetProductFromDatabaseAsync(productId);
   string serializedProduct =
       JsonSerializer.Serialize(product);

   // Store product in Redis with a 5-minute expiration
   await cache.SetStringAsync(
       cacheKey,
       serializedProduct,
       new DistributedCacheEntryOptions
       {
           AbsoluteExpirationRelativeToNow =
               TimeSpan.FromMinutes(5)
       });

   return Results.Ok(product);
});
```

Here, we are injecting an object of the type `IDistributedCache`, which we registered when we invoked the `AddRedisDistributedCache()` method on the application builder. Here, we use two methods for this object:

* `GetStringAsync()`, which attempts to pull a value from the cache via the key that contains the product id. If there is no item in the cache that matches this key, it returns null.
* `SetStringAsync()`, which adds an item to the cache and assigns a key to it.

So, here's what's happening in this method:

1. A request comes to retrieve a product based on its id.
2. We check the cache, and there is no information on it.
3. We pull the product information from the database, which can be potentially slow.
4. The product data is serialized as a JSON string and is placed into the cache.
5. When the next request comes, we retrieve the product information from the cache right away.

This endpoint method simulates a slow database call by invoking the following method:

```cs
async Task<Product> GetProductFromDatabaseAsync(
  int productId)
{
   // Simulate database access
   await Task.Delay(2000); // Simulated delay
   return products.Single(p => p.Id == productId);
}
```

Please note that it takes two seconds to retrieve the product directly from the database. While this is a simulated delay, it was inserted to demonstrate why we may need to use a cache. Retrieving data from the cache is much faster than retrieving data from a database.

Also, we can scale out the API application (i.e., run multiple instances of it to manage a large volume of requests,) and we will still be able to take full advantage of the caching mechanism, regardless of which specific instance of the service is hit by the request.

### 7.4.4 Using a distributed lock

In our example, distributed locking is used to make sure nothing interferes with a product update while it is in progress. If one thread is doing an update, no other threads (or services) will even attempt to do it until the update has been completed.

To demonstrate how this works, we will add the endpoint method to the `Program.cs` file of the API application shown in Listing 7.2.

##### Listing 7.2 Using the distributed lock during product modification

```cs
app.MapPut("/api/products/{productId}",
   async (int productId,
       Product updatedProduct,
       IDistributedCache cache,
       IConnectionMultiplexer redis) =>
{
   if (!products.Any(p => p.Id == productId))
   {
       return Results.NotFound(
           $"Product {productId} not found");
   }

   string lockKey = $"ProductLock_{productId}";
   var db = redis.GetDatabase();

   bool lockAcquired =
       await db.LockTakeAsync(
           lockKey,
           Environment.MachineName,
           TimeSpan.FromSeconds(10));

   if (!lockAcquired)
   {
      // Locked by another process
       return Results.StatusCode(423);
   }

   try
   {
       // Perform the update (e.g., database update)
       await UpdateProductInDatabaseAsync(
           productId, updatedProduct);

       // Invalidate the cache
       string cacheKey = $"Product_{productId}";
       await cache.RemoveAsync(cacheKey);

       return Results.NoContent();
   }
   finally
   {
       // Release the lock
       await db.LockReleaseAsync(
           lockKey, Environment.MachineName);
   }
});
```

Here, as well as injecting an instance of the `IDistributedCache` type, we are also injecting an instance of the `IConnectionMultiplexer` type, which is registered in the same way and is also related to the same Redis connection. To use the lock, we will need to invoke the `GetDatabase()` method on this newly added object to create an abstraction of the Redis database.

We are using the following code on this database object to attempt to acquire the lock:

```cs
bool lockAcquired =
    await db.LockTakeAsync(
        lockKey,
        Environment.MachineName,
        TimeSpan.FromSeconds(10));
```

The `LockTakeAsync()` method will create a lock in a Redis database. We are using three parameters, which are the following:

1. The lock key, which can be any string. We just need to make sure it's tied to the entity we want to lock. In our example, it contains the specific product id.
2. The lock value. This can be anything.
3. The lock expiry time. It's needed in case the application that can remove the lock fails. Expiry time prevents the resource from being locked indefinitely.

This method returns a Boolean value. It will return **true** if the lock was placed successfully. This will only happen if there isn't another lock in place with the same key. If the lock already exists, it will return **false**. In our example, if the lock is in place while we attempt to apply the lock, we exit early and return the 423 HTTP status code to the client, which is the status code being used to indicate that the requested resource is locked. In real-life commercial applications, the locking mechanism will be more complex than this. However, this example is sufficient to demonstrate the fundamental principles.

To remove the lock, we use the `LockReleaseAsync()` method on the Redis database object. We use it inside the `finally` block to make sure we release the lock regardless of whether the update operation succeeds or fails.

Please also note the `RemoveAsync()` method on the `cache` object, which is being invoked once the update operation is completed. This method removed the entry with the specific key from the cache.

Because the data for a product has changed, any existing data we store for this product in the cache will no longer be relevant. This is why we are invalidating the cache by removing the entry from it.

Below, we have a simulated database call that updates the product:

```cs
async Task UpdateProductInDatabaseAsync(
   int productId, Product updatedProduct)
{
   await Task.Delay(2000);
   var oldProduct =
       products.Single(
           p => p.Id == productId);

   products.Remove(oldProduct);
   products.Add(updatedProduct);
   products = products
       .OrderBy(p => p.Id).ToList();
}
```

Please note that we have an artificial delay of two seconds that allows us to observe how the distributed lock works.

Next, we will apply some changes to the front-end application that allows us to call the API endpoints.

## 7.5 Calling the API

If we open our front-end project, we will see the `ProductsApiClient` class, which acts as the client that makes the HTTP requests to the REST API. It consists of the code outlined in Listing 7.3.

##### Listing 7.3 A wrapper class for the API client

```cs
using EcommercePlatform.ServiceDefaults.Dtos;

namespace EcommercePlatform.Web;

public class ProductsApiClient(
   HttpClient httpClient)
{
   public async Task<Product[]>
       GetProductsAsync(
           int maxItems = 10,
           CancellationToken cancellationToken = default)
   {
       List<Product>? products = null;

       await foreach (var product in
           httpClient.GetFromJsonAsAsyncEnumerable<Product>(
               "/api/products", cancellationToken))
       {
           if (products?.Count >= maxItems)
           {
               break;
           }
           if (product is not null)
           {
               products ??= [];
               products.Add(product);
           }
       }

       return products?.ToArray() ?? [];
   }

   public async Task<Product?> GetProductAsync(
       int productId,
       CancellationToken cancellationToken = default)
   {
       return await httpClient
           .GetFromJsonAsync<Product>(
               $"/api/products/{productId}",
               cancellationToken);
   }

   public async Task<HttpResponseMessage>
       UpdateProduct(
           int productId,Product product)
   {
       return await httpClient
           .PutAsJsonAsync(
               $"/api/products/{productId}",
               product);
   }
}
```

The homepage of the application consists of the Razor code outlined in Listing 7.4.

##### Listing 7.4 Razor component, which acts as the homepage for the application

```cs
@page "/"
@using EcommercePlatform.ServiceDefaults.Dtos
@attribute [StreamRendering(true)]
@attribute [OutputCache(Duration = 5)]

@inject ProductsApiClient ProductsApi

<PageTitle>Products</PageTitle>

<h1>Products</h1>

<p>Here is the full list of products available.</p>

@if (products == null)
{
   <p><em>Loading...</em></p>
}
else
{
   <table class="table">
       <thead>
           <tr>
               <th>Id</th>
               <th>Name</th>
               <th>Price ($)</th>
           </tr>
       </thead>
       <tbody>
           @foreach (var product in products)
           {
               <tr>
                   <td>@product.Id</td>
                   <td>
                       <a href=
                           "/update-product/@product.Id">
                           @product.Name</a>
                   </td>
                   <td>@product.Price</td>
               </tr>
           }
       </tbody>
   </table>
}

@code {
   private Product[]? products;

   protected override async Task
       OnInitializedAsync()
   {
       products = await ProductsApi
           .GetProductsAsync();
   }
}
```

We also have the `UpdateProduct` Razor view. This view is opened when one of the product rows on the homepage is clicked. The role of this view is to load the details of an individual product, which the user can then update. Listing 7.5 demonstrates what its code looks like.

##### Listing 7.5 Razor component for updating a product

```cs
@page "/update-product/{ProductId:int}"
@rendermode InteractiveServer

@using System.Net.Http.Json
@using EcommercePlatform.ServiceDefaults.Dtos

@inject ProductsApiClient ProductsApi
@inject NavigationManager Navigation

<h3>Update Product</h3>

@if (IsLoading)
{
   <p>Loading product details...</p>
}
else if (ErrorMessage != null)
{
   <p style="color:red">@ErrorMessage</p>
}
else
{
   <div class="
       card shadow-sm p-4 mb-4 bg-white rounded">
       <div class="card-body">
           <form>
               <div class="mb-3">
                   <label for="productName"
                       class="form-label">
                       Product Name</label>
                   <input type="text"
                       id="productName"
                       class="form-control"
                       @bind="ProductName"
                       placeholder="Enter product name" />
               </div>

               <div class="mb-3">
                   <label for="productPrice"
                       class="form-label">Price</label>
                   <input type="number"
                       id="productPrice"
                       class="form-control"
                       @bind="ProductPrice" step="0.01"
                       placeholder="Enter price" />
               </div>

               <button
                   type="button"
                   class="btn btn-primary"
                   @onclick="UpdateDetails">
                   Update Product</button>
           </form>
       </div>
   </div>

   @if (UpdateMessage != null)
   {
       <div class="
           alert alert-success mt-3" role="alert">
           @UpdateMessage
       </div>
   }
}
```

Listing 7.6 shows what the `@code` action of this Razor component looks like.

##### Listing 7.6 Razor component code for updating a product

```cs
@code {
   [Parameter]
   public int ProductId { get; set; }

   private string ProductName { get; set; }
   private decimal ProductPrice { get; set; }
   private string UpdateMessage { get; set; }
   private string ErrorMessage { get; set; }
   private bool IsLoading { get; set; } = true;

   protected override async Task OnInitializedAsync()
   {
       await LoadProduct();
   }

   private async Task LoadProduct()
   {
       try
       {
           var product =
               await ProductsApi
                   .GetProductAsync(ProductId);

           if (product is not null)
           {
               ProductName = product.Name;
               ProductPrice = product.Price;
           }
           else
           {
               ErrorMessage = "Product not found.";
           }
       }
       catch (Exception ex)
       {
           ErrorMessage =
               $"Error loading product: {ex.Message}";
       }
       finally
       {
           IsLoading = false;
       }
   }

   private async Task UpdateDetails()
   {
       if (string.IsNullOrWhiteSpace(ProductName)
           || ProductPrice <= 0)
       {
           UpdateMessage =
               "Please enter valid product details.";
           return;
       }

       var updatedProduct =
           new Product(
               ProductId,
               ProductName,
               ProductPrice);

       var response =
           await ProductsApi
               .UpdateProduct(
                   ProductId,
                   updatedProduct);

       if (response.IsSuccessStatusCode)
       {
           Navigation.NavigateTo("/");
       }
       else if (response.StatusCode ==
           System.Net.HttpStatusCode.Locked)
       {
           UpdateMessage =
               "Resource is locked by another process.";
       }
       else
       {
           UpdateMessage =
               $"Error updating product: {response.ReasonPhrase}";
       }
   }
}
```

Our application is now completed. We can launch it and navigate to the homepage of the web front-end application. It will show us the product list extracted from the API. It should look similar to the screenshot in Figure 7.5.

##### Figure 7.5 The original product list

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image005.png)

Then, if we select any of the products, it will open its details page, as shown in Figure 7.6.

##### Figure 7.6 Updating a product

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image006.png)

We can modify the product details and click the update button. The update process may take some time, as there is a delay. While we are waiting for the update to occur, we should receive the **Resource is locked by another process** error message, as shown in Figure 7.7.

##### Figure 7.7 Product locked error

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image007.png)

Once the update eventually completes, we will be redirected to the homepage, which will show the updated product data, as shown in Figure 7.8.

##### Figure 7.8 Updated product list

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image008.png)

Another thing we can now try is to navigate to the details page of the same products twice. We should see that it will take some time to open the page the first time you do it, and virtually no time at all when you do it the second time. This is because we simulate a slow database query when we do it for the first time, while we are retrieving it from the fast Redis cache the second time.

This demonstrates how both Redis cache and Redis lock are used. Let's now see how we can manage Redis data directly.

## 7.6 Managing Redis cache

Remember how we installed Redis Commander while configuring the Aspire host application? We can find it as a separate service in the Aspire dashboard, as can be seen in Figure 7.9.

##### Figure 7.9 Redis Commander endpoint on the .NET Aspire dashboard

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image009.png)

If we navigate to this resource, we will see the Redis Commander window, which can be used for viewing data stored in Redis and interacting with it. It consists of both a visual interface and a command line interface, as Figure 7.10 shows.

##### Figure 7.10 Redis Commander interface

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/07__image010.png)

We can see how this view changes when we start interacting with products in our application. This is how you can see how cached data and locks are stored.

In this chapter, we looked at using distributed Redis cache and locks in applications hosted in .NET Aspire. We only covered the fundamentals, as Aspire allows developers to apply additional Redis configuration. For example, instead of hosting our own Redis container, we can connect to an instance of Redis hosted somewhere else, such as the cloud.

## 7.7 Summary

* Message brokers are designed to transfer data between different applications and services via message queues.
* .NET Aspire supports a wide variety of message broker integrations.
* RabbitMQ is a popular technology-agnostic message broker that is highly configurable.
* Azure Queue Storage, as the name suggests, is specific to Azure and is part of an Azure Storage Account.
* Azure Queue Storage may be preferable to RabbitMQ in some situations, as it's significantly easier to set up and work with, although it loses some of the flexibility of RabbitMQ.
* While different message broker technologies are built differently, the underlying operational principles in them are very similar.
* A cache is an in-memory data store that is quicker to retrieve data from than a database.
* Caching is useful for the temporary storage of data so it can be retrieved much quicker, which results in a better user experience.
* A distributed cache is an in-memory data store that can be accessed by multiple services on the network.
* A distributed lock can be implemented by a caching mechanism and shared between different services to ensure that only one thread at a time can access a resource.
* Locking functionality is useful while particular data is being updated, as it ensures that no other processes try to update it.
* Aspire can host a Redis component, which can be used for both distributed caching and locking.
* It's the same component that can be used for output caching, but the locking and distributed caching functionality uses a different client library from the one used for output caching.
* Redis Commander is a tool that allows users to manage Redis directly.
* Redis Commander can natively integrate with .NET Aspire.

