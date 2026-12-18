## Developing Distributed Applications with Aspire

In the previous chapter, we explored the foundations of cloud-native distributed architectures, including microservices, containers, service discovery, and the backing services that support capabilities such as data storage, caching, messaging, and authentication. With those concepts in place, you can now see how to apply them in practice on the .NET platform.

Building cloud-native distributed applications involves much more than writing individual microservices. Developers must provision supporting infrastructure, configure service-to-service communication, manage dependencies, connect applications to databases, caches, and message brokers, and ensure that the entire system can be monitored and run consistently across different environments. As the number of services grows, managing this infrastructure can quickly become as challenging as developing the application itself.

**Aspire** addresses these challenges by providing a unified, code-first development experience for distributed applications. Aspire 13 is a multi-language application platform with first-class support for .NET, Python, and JavaScript. In this book, we focus on its .NET capabilities. Aspire provides tooling and integrations that simplify orchestration, service discovery, resource configuration, and observability across a distributed application.

In this chapter, you will explore the core concepts that make Aspire an effective platform for distributed application development. You will see how Aspire orchestrates application resources, simplifies integration with the backing services introduced in the previous chapter, enables service discovery, and streamlines the development of containerized microservices. By the end of the chapter, you will understand how these capabilities work together to reduce infrastructure complexity and provide a foundation for building and coordinating distributed applications with .NET.

In this chapter, we'll be covering the following topics:

* Introducing Aspire
* Core concepts of Aspire
* Orchestration in Aspire
* Integrations in Aspire
* Service discovery in Aspire

# Introducing Aspire

In this section, we'll introduce Aspire, a code-first orchestration and observability platform for distributed applications. Aspire 13 is a **multi-language** platform with first-class support for .NET, Python, and JavaScript. In this book, we use its .NET support to build and coordinate the eShop application.

Because this book focuses on .NET, the examples use ASP.NET Core and C# together with Aspire's AppHost, integrations, service discovery, and observability features.

Rather than extending ASP.NET Core itself, Aspire provides a code-first *application model* for defining services, containers, backing services, and their relationships. It then uses that model for local orchestration, configuration, service discovery, diagnostics, and deployment workflows.

Aspire offers a set of key features designed to accelerate and standardize your distributed application development. You benefit from pre-built templates and scaffolding, seamless integration with cloud-native platforms such as Azure Container Apps, and support for popular backing services such as Azure Service Bus.

The first key feature that Aspire offers is **pre-built templates and scaffolding**. Aspire provides project templates that jumpstart your microservice creation. This scaffolding ensures you follow a consistent pattern for folder structure, dependency injection, configuration, and logging.

Another important feature is that Aspire is built for **cloud-native architectures**. It integrates easily with Docker, container , orchestrators such as Kubernetes, and managed , platforms such as Azure Container Apps. It also simplifies the development of cloud-native microservices by supporting patterns such as service discovery, API integration, and event-driven communication.

Aspire also supports an **infrastructure-as-code approach** by allowing you to define application resources and their relationships directly in the AppHost project. For example, you can declare backing services such as PostgreSQL, Redis, or message brokers in code, and Aspire can provision and connect them when you run the application locally. This gives you a repeatable development and testing environment while reducing the manual effort required to configure and run multiple services individually.

You also have **integration with common backing services** out of the box. Aspire supports popular databases like PostgreSQL and MongoDB, distributed caches like Redis, and message brokers such as RabbitMQ and Azure Service Bus.

Another key feature is its **modular and extensible architecture**. Services in an Aspire solution are typically decoupled, so you can add new microservices without refactoring the entire system.

Finally, Aspire is **easy to adopt**. If you already know ASP.NET Core and the latest .NET versions, the learning curve is minimal, making it straightforward to start building cloud-native distributed applications.

The main reason for choosing Aspire is that it accelerates development. Standard templates and tooling help teams quickly stand up new **microservices**. It also incorporates best practices by default, providing built-in patterns for logging, configuration, and container orchestration that promote consistency and maintainability across services.

Aspire also comes with a cloud-native mindset, encouraging **event-driven communication**, **containerization**, and **horizontal scalability** from day one. Aspire has seamless integration, connecting readily to external services, databases, message brokers, and identity providers with minimal extra plumbing. In short, Aspire is all about faster development of cloud-native microservices, combining the power of the .NET platform with proven patterns and out-of-the-box integrations.

Now that we have an understanding of Aspire's features and benefits, we can now examine the core concepts that enable it to simplify distributed application development.

# Core concepts of Aspire

Aspire introduces three main concepts that underpin its approach to distributed application development: **orchestration**, **integrations**, and **service discovery**.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_3_1.png)<br>
**Figure 3.1 – Core concepts of Aspire**

These concepts work together to coordinate resources, simplify service connectivity, and enable dynamic communication between services. You will explore how orchestration manages resource startup and dependencies during development. You will also see how integrations reduce boilerplate when adding common resources and how service discovery allows services to locate one another without hard-coded addresses.

## Orchestration

**Orchestration** in Aspire is about coordinating how Aspire starts, configures, connects, and monitors application resources, configured, connected, and monitored during development. You do not need to maintain a large Docker Compose file simply to start the entire application locally. When you run the `AppHost`, Aspire starts the projects, containers, and backing services in the application model and wires their dependencies together.

Another key feature is *environment awareness*. Aspire uses an environment configuration, such as `local`, `test`, or `production`, to decide which services to start and how to configure them. This environment awareness ensures that your development team can run a fully containerized setup locally, and that configurations remain consistent across all stages of deployment.

You can also express service dependencies explicitly. If a microservice must wait for a database to be ready, `WaitFor` tells Aspire to delay starting the dependent resource until the database is ready. This explicit dependency declaration helps prevent startup failures caused by missing dependencies.

For production, the `AppHost` model can also be used by Aspire's publish and deploy workflows to generate or apply target-specific deployment artifacts. The target platform, such as Kubernetes or Azure Container Apps, handles runtime scaling, routing, and service life cycle.

## Integrations

**Integrations** in Aspire provide built-in connectors for common cloud and on-premises services. You can add databases like PostgreSQL and MongoDB, caches like Redis, message brokers such as RabbitMQ and Azure Service Bus, and identity providers like Keycloak with minimal code and no extra Docker files. These pre-built integrations reduce the boilerplate required to configure each service in your application.

Aspire also includes cross-cutting , features such as default setups for logging, monitoring, and **telemetry**. This saves you time and promotes consistent patterns across your microservices. You do not need to start from scratch when implementing new capabilities, as Aspire handles much of the heavy lifting behind the scenes. Logging, telemetry, and monitoring integrations are part of Aspire's offering, ensuring a consistent approach across multiple microservices.

The modular and extensible design of Aspire means you only bring in the integrations you need. Adding services such as **AI**-based features or **vector databases** requires minimal adjustments, thanks to Aspire's pluggable architecture. This approach saves you time and promotes best practices from the start.

## Service discovery

**Service discovery** in Aspire addresses dynamic service endpoints in distributed environments. When one resource references another with `WithReference`, Aspire injects service-discovery configuration into the consuming resource. Application code can then use a logical service name, and Aspire's endpoint resolver maps that name to the actual endpoint at runtime. This service-discovery configuration removes the need to hardcode **URLs** or maintain a separate service registry for the local application model.

By combining orchestration, integrations, and service discovery, Aspire coordinates application resources and dependencies. It simplifies adding and configuring backing services and enables services to locate one another without manual endpoint configuration. This synergy makes Aspire an effective choice for teams building cloud-native and event-driven distributed solutions.

In the upcoming sections, you will delve into the core concepts, starting with orchestration.

# Orchestration in Aspire

Before diving into code, let's define the core concepts of Aspire orchestration:

* **App model:** This is the code-first model of your distributed application. It declares the resources your solution needs and their relationships.
* **AppHost**: This is the code-first project that defines the application model and drives local orchestration. In this book, the AppHost is written in C#.
* **Resource**: This is any item you manage, such as an ASP.NET Core web project, a Redis cache, or a Docker container.
* **Integration**: This is a way to quickly add a service such as Redis or Postgres through NuGet packages, so you don't have to write a lot of boilerplate code.
* **Reference**: This expresses a dependency, for example, a front-end project that references a Redis cache.

Understanding this terminology will help you read the code and conceptualize how Aspire orchestrates your distributed application.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_3_2.png)<br>
**Figure 3.2 – Core concepts of Aspire orchestration**

To begin orchestrating your distributed application in Aspire, you first define the app model. The app model describes resources, such as microservices and external services, and their relationships. In this chapter, you define this model in the C# AppHost project.

You start by creating a builder using the following code, which returns an `IDistributedApplicationBuilder` that you use to declare your resources:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Add resources
// Express dependencies
builder.Build().Run();
```

The app model is where you connect microservices to databases, caches, or other external services and express their dependencies. When you call `builder.Build().Run()`, Aspire builds the application model and starts the configured resources for local orchestration, applying the declared configuration and dependency relationships.

Then, we have the AppHost project, which acts as the **orchestrator** for your solution. This is where you define the application model in code, including the resources that make up the distributed application and the relationships between them. The following project file shows the configuration for the AppHost project:

```cs
<Project Sdk="Aspire.AppHost.Sdk/13.0.0">
  <!-- Aspire.Hosting.AppHost is included implicitly by Aspire.AppHost.Sdk. -->
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference
      Include="Aspire.Hosting.Redis"
      Version="13.0.0" />
  </ItemGroup>
</Project>
```

In Aspire 13, the AppHost project file declares the `Aspire.AppHost.Sdk` directly in the top-level `<Project> element`. The **SDK** tells Aspire that this project is an AppHost and automatically includes the `Aspire.Hosting.AppHost` package. The AppHost targets .NET 10 in this chapter, so the explicit `IsAspireHost` property and `Aspire.Hosting.AppHost` package reference used by earlier templates are no longer required. Hosting integrations used by the AppHost, such as `Aspire.Hosting.Redis`, remain explicit package references.

Let us go through a concrete example of how to define resources and dependencies inside your AppHost project's `Program.cs` file:

```cs
var builder = DistributedApplication.CreateBuilder(args);
var cache = builder.AddRedis("cache");
var apiService = builder.AddProject<Projects.AspireApp_ApiService>("apiservice");
builder.AddProject<Projects.AspireApp_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WithReference(cache)
    .WaitFor(cache)
    .WithReference(apiService)
    .WaitFor(apiService);
builder.Build().Run();
```

You start by creating a distributed application builder, then add resources and set up dependencies between them.

This code sets up a Redis container resource named `cache`, an **API** service project resource named `apiservice`, and a frontend project resource named `webfrontend`. The code configures the frontend to expose **HTTP** endpoints, reference the cache and API service, and wait for both to be ready before starting.

You use the `WithReference` and `WaitFor` methods to express dependencies between resources. For example, the frontend project depends on the Redis cache and must wait until the cache is fully up before starting. Similarly, the frontend waits for the API service to be running before it starts.

After defining all resources and their relationships, calling `builder.Build().Run();` builds the application model and launches the configured resources in dependency-aware order.

You can visualize this setup as a diagram where the AppHost project orchestrates a container resource (`cache`), a project resource (`apiservice`), and another project resource (`webfrontend`), with arrows indicating dependencies and the flow of connection strings and service endpoints.

The following figure illustrates how the AppHost project manages these resources and their dependencies:

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_3_3.png)<br>
**Figure 3.3 – Diagram showing AppHost project orchestrating container resource "cache," project resource "apiservice," and project resource "webfrontend," with arrows for connection strings and service endpoints**

You can also add different kinds of resources to your AppHost using built-in APIs. Some commonly used APIs are the following:

* `AddProject`: References a .NET project within your solution.
* `AddContainer`: Adds any Docker image resource you want to bring into your ecosystem.
* `AddExecutable`: Adds an executable, such as a Node.js application or other external process.
* `AddParameter`: Passes external parameters such as environment variables or secrets.

In sum, you define your app model in the AppHost project, add and configure resources such as microservice projects, caches, and databases using these built-in integrations, and then use `WithReference` and `WaitFor` to express dependencies and ensure the correct startup order. Building and running the AppHost then starts the configured resources, wires networking and service discovery, and injects the required environment variables.

# Integrations in Aspire

Integrations in Aspire are specialized **NuGet packages** that simplify connecting your microservices to external resources such as caches, databases, or message brokers. These integrations automate tasks such as container provisioning and standardize configuration patterns using environment variables, allowing you to adopt cloud-native features without writing extensive boilerplate code. You will explore the two main types of integrations – hosting integrations and client integrations – and see how they work together or independently to support your distributed application.

## Hosting integrations for resource provisioning

Hosting integrations are added to your AppHost project and are responsible for modeling resources such as databases, caches, or message queues. They instruct Aspire on how to provision or reference these services. For example, you can use the `Aspire.Hosting.Redis` or `Aspire.Hosting.PostgreSQL` NuGet packages to automatically manage Redis or PostgreSQL resources.

## Client integrations for resource consumption

Client integrations are included in your consumer projects, such as an ASP.NET Web API project. These packages handle the setup for **dependency injection**, telemetry, and health checks, making it easier for your microservices to consume external resources. Examples include `Aspire.StackExchange.Redis.DistributedCaching` or `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL`, which connect your client projects to the necessary resources.

You can use hosting and client integrations together or independently, depending on your needs. If you require both provisioning and a client library for your microservices, you can combine them. Alternatively, you might choose to use only hosting integrations for resource provisioning or only client integrations for resource consumption.

The following diagram illustrates how hosting integrations in the AppHost project provide configuration (such as environment variables) to client integrations in your .NET projects.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_3_4.png)<br>
**Figure 3.4 – Relationship between hosting and client integrations**

## Hosting integrations – Resource provisioning via AppHost integrations

Hosting integrations focus on provisioning the resources your distributed application needs. These integrations are attached to your AppHost project, which acts as the orchestrator, and they extend the `IDistributedApplicationBuilder` interface by adding methods such as `AddRedis` and `AddPostgreSQL`. When you use these methods, hosting integrations automatically provision container-based resources or point to an existing instance, whether local or remote. They handle passing connection strings to dependent projects using environment variables or built-in logic.

For example, to add a Redis hosting integration in your AppHost project, use the `AddRedis` method and specify the cache name as `"cache".` By doing this, Aspire will automatically spin up a Redis container or resource as needed.

```cs
var builder =
    DistributedApplication.CreateBuilder(args);
// Hosting integration call:
var cache = builder.AddRedis("cache");
// This sets up a Redis container named "cache"
```

## Client integrations – Extending Host Builder for Resources

Client integration connects your microservices to resources by extending the `IHostApplicationBuilder` in the consuming project. In the `Program.cs` of an ASP.NET Web API project, you typically use the `builder.AddRedisDistributedCache` extension method. The `AddRedisDistributedCache` method sets up health checks, logging, and metrics for cloud-native patterns.

For example, by referencing the `Aspire.StackExchange.Redis.DistributedCaching` client NuGet package and adding the `AddRedisDistributedCache` extension method with the connection name `"cache"`, you can connect to Redis resources without manual connection strings or configuration.

```cs
var builder = WebApplication.CreateBuilder(args);// Register shared service defaults.builder.AddServiceDefaults();// Provided by Aspire.StackExchange.Redis.DistributedCaching.builder.AddRedisDistributedCache(connectionName: "cache");
```

Next, let's examine the relationship between hosting and client integrations.

## Hosting and client integration workflow

While hosting and client integrations in Aspire work together, they are not tightly coupled. The hosting integration in your AppHost project defines how to provision or attach resources, such as a Redis cache, and injects environment variables like connection strings into any project that references these resources. The client integration in your microservice projects reads these environment variables or standard configurations to automatically set up the connection to the resource, such as Redis, and enables advanced features like telemetry, resilience, and health checks.

To illustrate, the following code in your AppHost project uses a hosting integration to set up a Redis container named `cache`:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Hosting integration call:
var cache = builder.AddRedis("cache");
// This sets up a Redis container named "cache"
```

In your .NET project, you use a client integration to consume the Redis resource by reading the injected configuration:

```cs
var builder = WebApplication.CreateBuilder(args);// Register shared service defaults.builder.AddServiceDefaults();// Provided by Aspire.StackExchange.Redis.DistributedCaching.builder.AddRedisDistributedCache(connectionName: "cache");
```

You can use hosting integrations alone, client integrations alone, or both, depending on your requirements. Aspire integrations go beyond simply providing a connection string; they can automatically set up observability, logging, tracing, metrics, health checks, and resiliency by default.

Aspire offers official integrations for many popular services, including cloud-agnostic options such as Redis, PostgreSQL, RabbitMQ, Kafka, and Keycloak. There are also Azure and AWS packages for services such as Azure Storage, Azure Key Vault, and Azure Service Bus, as well as a community toolkit with additional integrations contributed by the community, such as Milvus and MongoDB.

These packages are available from NuGet. To explore official and community integrations, visit the Aspire integrations catalog (<https://aspire.dev/integrations/>).

# Service discovery in Aspire

Service discovery in Aspire lets services locate each other without hardcoding addresses or ports. When a project references another service with `WithReference`, Aspire injects service-discovery configuration into the consuming project. Application code can then use the referenced resource's logical name rather than a fixed host or port.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_3_5.png)<br>
**Figure 3.5 – aspire-manifest.json with webfrontend, apiservice, and cache resources. Arrows indicate contributed configuration: services__apiservice__0 and services__apiservice__1 for apiservice bindings, and ConnectionStrings__redis for cache connection string**

Aspire handles service discovery implicitly when you reference one microservice from another. When you declare a dependency between resources, Aspire automatically generates the configuration entries needed for those services to find each other. For example, if your frontend project depends on the cache, catalog, and basket microservices, you express these dependencies using references in your AppHost project.

The following code in your AppHost's `Program.cs` demonstrates how to set up these references so that the frontend project receives service discovery information for the cache, catalog, and basket resources:

```cs
var builder = DistributedApplication.CreateBuilder(args);
var cache = builder.AddRedis("cache");
var catalog = builder.AddProject<Projects.CatalogService>("catalog");
var basket = builder.AddProject<Projects.BasketService>("basket");
var frontend = builder.AddProject<Projects.MyFrontend>("frontend")
    .WithReference(cache)
    .WithReference(catalog)
    .WithReference(basket);
```

By using the `WithReference` method for each dependency, Aspire ensures that the frontend project receives the necessary configuration for service discovery, allowing it to connect to the cache container and the catalog and basket projects without hardcoding addresses or ports.

Common built-in resource APIs in Aspire include: `AddProject`, `AddContainer`, `AddExecutable`, and `AddParameter`. `AddProject` is used to add .NET projects to the distributed application, while `AddContainer` adds a generic container image resource. `AddExecutable` can be used to run executable or binary-based applications, and `AddParameter` allows you to supply parameters or configuration values to services.

In our example, the Catalog and Basket microservices are project resources added with `AddProject`, while Redis is a container resource. Redis references are typically provided through connection string configuration, whereas project resources such as Catalog and Basket expose service discovery information. Aspire injects the appropriate configuration for these references into the frontend project as environment variables.

Redis is a container-backed resource, added through the Redis hosting integration with `AddRedis`. Catalog and Basket microservices are project resources, added with `AddProject`. Redis as a container resource references a connection string, while Catalog and Basket as project resources reference service discovery information. Aspire automatically injects all these references as environment variables into the frontend project.

Aspire handles different types of built-in resources by the way it injects environment variables and references between your projects, containers, and services. Here, you will see the distinction between connection string injection for containers and endpoint injection for project-to-project references, and see how you can explicitly configure container endpoints for service discovery.

When you add a container resource such as Redis, Aspire injects a connection string environment variable into your frontend project. For example, referencing the Redis container results in an environment variable like `ConnectionStrings__cache="localhost:62354"` being injected into the frontend.

Project-to-project references, on the other hand, are handled differently. When your frontend project references other microservices such as Catalog or Basket, Aspire injects service discovery endpoint variables instead of connection strings. These endpoint variables take the form of variables such as `services__apiservice__http__0="http://localhost:5455"`, which represent the HTTP endpoint for the referenced service.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_3_6.png)<br>
**Figure 3.6 – Automatic service discovery and configuration injection in an Aspire distributed application**

Here's the code, where the frontend project references the cache, catalog, and basket resources:

```cs
var builder = DistributedApplication.CreateBuilder(args);
var cache = builder.AddRedis("cache");
var catalog = builder.AddProject<Projects.CatalogService>("catalog");
var basket = builder.AddProject<Projects.BasketService>("basket");
var frontend = builder.AddProject<Projects.MyFrontend>("frontend")
    .WithReference(cache)
    .WithReference(catalog)
    .WithReference(basket);
```

With this setup, Aspire injects the appropriate environment variables for each reference. For the cache container, it injects the following:

```cs
ConnectionStrings__cache="localhost:62354"
```

For project-to-project references like the API service, it injects:

```cs
services__apiservice__http__0="http://localhost:5455"
services__apiservice__https__0="https://localhost:7356"
```

This distinction is important in this example: the Redis resource reference injects a connection string, while project-to-project references inject service-discovery endpoints.

For container resources, you can also define named endpoints that will later be referenced by your microservices. The following code demonstrates how to add a custom container with a named HTTP endpoint and then reference that endpoint from another project:

```cs
var builder = DistributedApplication.CreateBuilder(args);
var customContainer = builder.AddContainer("myapp", "mycustomcontainer")
.WithHttpEndpoint(port: 9043, name: "endpoint");
var endpoint = customContainer.GetEndpoint("endpoint");
var apiservice =
    builder.AddProject<Projects.AspireApp_ApiService>("apiservice")
    .WithReference(endpoint);
```

This approach allows you to explicitly configure and reference container endpoints, making them available for service discovery in your application.

# Summary

In this chapter, we explored how Aspire simplifies the development of cloud-native distributed applications by bringing orchestration, integrations, and service discovery together. Although Aspire 13 is a multi-language platform, our examples focused on its .NET support. We began by examining Aspire's key features and benefits and then introduced the core concepts that underpin its approach to distributed application development.

We looked at how the app model and AppHost allow you to define application resources and their relationships, and how resource types and methods such as `AddProject`, `AddContainer`, `WithReference`, and `WaitFor` help coordinate services and their dependencies. We also examined Aspire integrations, distinguishing between **hosting integrations** used to provision or reference resources and **client integrations** used by applications to consume those resources. Finally, we explored service discovery and saw how Aspire provides the configuration required for services to locate and communicate with one another without relying on hardcoded addresses or ports.

The key takeaway is that ***Aspire reduces much of the manual configuration*** involved in coordinating distributed applications while keeping individual services modular and focused on their own responsibilities. With these concepts in place, we are ready to put them into practice.

In the next chapter, we will build our first Aspire application using Visual Studio, bringing together a Blazor frontend, an API service, and a Redis cache. We will run and inspect the application through the **Aspire dashboard**, examine the roles of the different Aspire projects, and see how orchestration, shared configuration, and service discovery work together in a running distributed application.

