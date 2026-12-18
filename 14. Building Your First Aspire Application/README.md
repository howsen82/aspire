## Building Your First Aspire Application

In the previous chapter, you learned how Aspire brings together orchestration, integrations, service discovery, and distributed application modeling through concepts such as the **AppModel**, **AppHost**, **resource types**, and `IDistributedApplicationBuilder`. With that foundation in place, this chapter moves from understanding the framework to using it in practice.

In this chapter, you will build your first Aspire application in Visual Studio by creating a distributed solution that connects a Blazor frontend, an ASP.NET Core API service, and a Redis cache. You will run the application and use the **Aspire dashboard** to inspect its resources and observe how the different components behave at runtime. From there, you will explore the responsibilities of the `AppHost`, `ServiceDefaults`, `ApiService`, and `Web` projects and examine how these projects work together within the solution.

You will then look more closely at AppHost configuration and orchestration, including how project references, resource dependencies, and startup behavior are defined. You will also see how `ServiceDefaults` provides shared configuration for concerns such as logging, tracing, health checks, resilience, and service discovery. Building on this, you will examine how the frontend locates and communicates with the API service without relying on hardcoded endpoints. Finally, you will compare Aspire orchestration with Docker Compose and walk through how you can move an existing containerized application to an Aspire-based setup.

By the end of this chapter, you will be able to create, run, inspect, and understand the structure of a working Aspire distributed application. These practical skills turn the concepts introduced in the previous chapter into a concrete development workflow and prepare you to work with more complex distributed applications as you progress through the book.

In this chapter, we'll be covering the following topics:

* Creating an Aspire starter application with **Visual Studio**
* Examining the Aspire project structure and roles
* Inspecting `AppHost` configuration and orchestration
* Implementing shared configuration with the `Service Defaults` project
* Managing inter-service communication and service discovery
* Adding Aspire to existing .NET applications

# Creating an Aspire starter application with Visual Studio

In this chapter, you are going to build your first Aspire application using Visual Studio. You will create a starter application template, add a Redis cache, develop a simple API, and connect a frontend client to consume that API. You will see how Aspire simplifies connecting multiple services, such as databases, caches, and APIs, so you can focus on the business logic instead of configuration.

The application you are about to create is a basic *distributed system*. It includes a Redis cache, an API service project that exposes endpoints for the frontend, and a frontend that fetches data from the API and displays it to the user. All of these components are containerized and orchestrated by Aspire.

You will use Aspire project templates to develop this distributed architecture. In this quick start, you will complete the following steps:

1. Create a brand-new Aspire starter application.
2. Check Redis as your caching solution.
3. Build an API project within the solution.
4. See how Aspire handles service discovery.
5. Connect the API, frontend, and Redis under one solution, all orchestrated by Aspire.

You can refer to the following high-level diagram to visualize the architecture you are about to implement. The diagram shows the frontend, apiservice, and Redis cache, all managed by Aspire.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_1_docx.png)<br>
**Figure 4.1 – Aspire orchestrating frontend, apiservice, and Redis cache in a distributed application**

First, open Visual Studio and select **Create new project**. In the project template window, select the **Aspire Starter App** project template, which includes a Blazor web frontend, web API back-end, and Redis caching. Double-click the template, enter `AspireSample` as the **Solution name**, set a **Location**, and select **Next**. Leave the configuration as is: **Framework** as **.NET 10.0**, and check the **Configure for HTTPS** option and the **Use Redis for caching (requires a supported container runtime)** option, which means you will need to start Docker Desktop. Click **Create** to scaffold the new solution with Aspire configurations, giving you a head start on building microservices.

To run and explore your newly created Aspire distributed application, use both Visual Studio and Docker Desktop and follow these steps:

6. Open Visual Studio and navigate to your solution folder.
7. In **Solution Explorer**, right-click the **AspireSample.AppHost** project and select **Set as Startup Project**.
   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_2_docx.png)<br>
**Figure 4.2 – The **Solution Explorer** window with the `AppHost` project selected and the context menu open to set it as the startup project**
8. Before running the solution, ensure that Docker Desktop is running. Aspire requires Docker Desktop to run containerized applications behind the scenes.
   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_3_docx.png)<br>
**Figure 4.3 – Docker Desktop showing containers for Redis, RabbitMQ, and other services, with their status and ports**
9. Once Docker Desktop is running, return to Visual Studio and start the Aspire project by pressing *F5* or selecting the **https** run button for the `AppHost` project.

You will see the project console log indicating that the application has started successfully. This launches your distributed application and automatically opens the **Aspire dashboard** in your browser.

The dashboard provides a visualization of your distributed services, including their status, logs, health checks, and real-time monitoring. The main menu on the left includes **Resources**, **Console**, **Structured**, **Traces**, and **Metrics**:

* **Resources**: This displays all .NET projects with their current state, endpoint addresses, and environment variables.
* **Console**: This allows you to view console outputs for each project. Select a project to see its logs.
* **Structured**: This shows logs in a table format with filtering and search capabilities. You can expand details for each log entry.
* **Traces**: This tracks requests as they flow through the application. For example, you can send a weather request and observe how it moves through the web frontend and API services.
* **Metrics**: This displays various instruments and counters, such as **HTTP** client active requests and connection durations, which you can filter by dimensions to analyze application performance.

When the application starts, the console log and dashboard appear, confirming that the distributed application is running:

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_4_docx.png)<br>
**Figure 4.4 – Screenshot of the console log showing the distributed application started and listening on localhost**

The dashboard's **Resources** tab lists the running services: the Redis cache container, the **API** service project, and the web frontend project, each with their state, start time, source, and endpoint **URLs**.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_5_docx.png)<br>
**Figure 4.5 – AspireSample dashboard Resources tab listing cache, apiservice, and webfrontend with running status and endpoints**

To access your frontend application, follow these steps:

1. In the dashboard, go to the **Resources** tab.
2. Select the **webfrontend** project.
3. Select the endpoint link to open your frontend application in the browser.

On the homepage, you will see a `Hello World!` message. You can also navigate to the weather page, which consumes weather data from the API service, backed by the Redis distributed cache. When you select **Weather**, the API service provides the data via service discovery. If you refresh the page within about 10 seconds, the data remains cached; after that, the output cache expires and the API service provides new data, demonstrating the integration of service discovery, frontend, API, and Redis caching.

You can view the request life cycle in the dashboard's **Traces** tab. Sending a `GET` request to the weather forecast endpoint shows how the web frontend, API service, and cache handle the request. The first request fetches data from the API service and cache, while Redis serves subsequent requests within the cache duration without hitting the API service.

Now that you have created and run your first Aspire distributed application and seen how its services work together, let's take a closer look at the project structure and understand the role each project plays in the solution.

# Examining the Aspire project structure and responsibilities

When building cloud-native applications, managing the moving parts of a distributed architecture can quickly become overwhelming. In this section, you will unpack the anatomy of a standard Aspire starter solution to demonstrate how it streamlines local orchestration and service configuration.

The Aspire Sample solution is organized into four main projects, each with a distinct role in the distributed application architecture. Understanding the function of each project helps you manage orchestration, shared configuration, data exposure, and the user interface.

The solution includes `AspireSample.AppHost`, `AspireSample.ServiceDefaults`, `AspireSample.ApiService`, and `AspireSample.Web`. As mentioned, each project serves a specific responsibility: AppHost for orchestration, ServiceDefaults for shared configuration, ApiService for exposing data, and web for the frontend UI.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_6_docx.png)<br>
**Figure 4.6 – Architecture diagram showing AspireSample.AppHost, AspireSample.ServiceDefaults, AspireSample.ApiService, AspireSample.Web, and their relationships, including frontend, apiservice, and redis components**

The preceding figure shows the overall project organization and how these components interact; it highlights the separation between Aspire projects (AppHost and ServiceDefaults) and the distributed application components (frontend, API service, and Redis container).

Let's explore each of these components in detail.

## AspireSample.AppHost

`AspireSample.AppHost` acts as the *orchestrator* for the projects and services in your distributed application. It is responsible for connecting and configuring the different components so that they work together as a cohesive solution. You should set `AspireSample.AppHost` as the startup project. The AppHost references both `AspireSample.ApiService` and `AspireSample.Web`, allowing it to orchestrate them as part of the distributed application.

## AspireSample.ServiceDefaults

`AspireSample.ServiceDefaults` is a shared project that centralizes common cross-cutting configuration for your distributed application. It configures essential cloud-native capabilities, including **OpenTelemetry** observability for logging, metrics, and distributed tracing, default health checks, service discovery, and HTTP client resilience features such as retries and circuit breakers. By managing these configurations in one place, you avoid duplicating boilerplate code across multiple projects. Both the API service and web projects reference `AspireSample.ServiceDefaults` and call `AddServiceDefaults()` to apply these shared configurations consistently.

## AspireSample.ApiService

`AspireSample.ApiService` is an ASP.NET Core minimal API project that exposes endpoints for the web project to consume, such as fetching weather data. This project depends on the shared ServiceDefaults project for logging, tracing, and service discovery. Typical files in this project include `Program.cs` for ASP.NET Core configuration, `appsettings.json` for configuration values, and minimal route definitions for data retrieval. By referencing ServiceDefaults, the API service inherits best practices for consistency, resiliency, and telemetry across the solution.

## AspireSample.Web

`AspireSample.Web` is a Blazor project that contains the UI components, layouts, and pages for your application. The project includes pages such as **Home** and **Weather**, and depends on ServiceDefaults for the same cross-cutting configurations as the API service. The web project communicates with the API service using a strongly typed HTTP client or minimal calls to fetch data, with Aspire's built-in service discovery used to locate the API service at runtime. As the user-facing component, the web project pulls data from the API and benefits from consistent logging and telemetry configured in ServiceDefaults.

With the role of each project established, the next step is to understand how these projects relate to one another and how Aspire manages their dependencies.

## Understanding how the Aspire projects work together

The `AspireSample.AppHost` project references both the API service and the web (frontend) project. This allows AppHost to orchestrate these services, ensuring they are started and managed together as part of your distributed application. When you run the AppHost project (for example, by pressing *F5* in Visual Studio), it launches both the API and frontend projects collectively within the Aspire environment.

Both the API service and the frontend project reference the `AspireSample.ServiceDefaults` project. This shared reference enables them to use cross-cutting configurations such as logging, tracing, and health checks from a single location. The API service and frontend do not directly reference each other unless you explicitly add such a dependency. Instead, they use service discovery, as defined in the AppHost project, to locate and communicate with each other at runtime.

By following this structure, each project remains modular and focused on its own responsibilities, while Aspire handles orchestration and shared concerns.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_7_docx.png)<br>
**Figure 4.7 – Diagram showing AppHost orchestrating frontend and apiservice, with both referencing ServiceDefaults for cross-cutting concerns**

Now that we have established the architectural boundaries of the solution, let's examine the AppHost project to see how its configuration orchestrates these services at runtime.

# Inspecting AppHost configuration and orchestration

To examine the Aspire starter project, you start by opening Visual Studio and navigating to the Aspire Sample solution, focusing on the `AspireSample.AppHost` project. This project acts as the **orchestrator**, defining how your microservices, backing services, and integrations are composed into a distributed cloud-native application.

Double-click the `AspireSample.AppHost` project file to view its C# project file. The project file begins by specifying the SDK:

The following code shows the top of the `AspireSample.AppHost` project file, highlighting the custom SDK used for orchestration and container management:

```cs
<Project Sdk="Aspire.AppHost.Sdk/13.0.0">
```

In Aspire 13, `Aspire.AppHost.Sdk` is declared directly in the `Project` element and identifies the project as an AppHost.

Within the `PropertyGroup`, you'll find the following configuration:

```cs
<PropertyGroup>
<OutputType>Exe</OutputType>
<TargetFramework>net10.0</TargetFramework>
<ImplicitUsings>enable</ImplicitUsings>
<Nullable>enable</Nullable>
<UserSecretsId>28be9ea5-dc59-481c-96ee-16f46f778ff9</UserSecretsId>
</PropertyGroup>
```

Aspire 13 no longer requires the `IsAspireHost` property; the `Aspire.AppHost.Sdk` declaration identifies the project as the AppHost.

Next, you see the project references:

```cs
<ItemGroup>
<ProjectReference Include="..\AspireSample.ApiService\AspireSample.ApiService.csproj" />
<ProjectReference Include="..\AspireSample.Web\AspireSample.Web.csproj" />
</ItemGroup>
```

These references indicate that the AppHost project knows about your distributed microservices, the web project and the API project. This project reference enables the AppHost to orchestrate your distributed microservices and containers.

Finally, the file lists package references:

```cs
<ItemGroup>
<PackageReference Include="Aspire.Hosting.Redis" Version="13.0.0" />
</ItemGroup>
</Project>
```

The Aspire AppHost SDK includes `Aspire.Hosting.AppHost` automatically, while `Aspire.Hosting.Redis` adds Redis hosting support to the AppHost project.

This structure demonstrates how each project in the solution is configured for its specific role, with the AppHost orchestrating the overall distributed application, referencing the API and web projects, and integrating necessary packages for orchestration and caching.

To understand how the AppHost project orchestrates your distributed services, open the `Program.cs` file in the `AspireSample.AppHost` project. Here, you will find the core definitions that model and coordinate the distributed application.

The following code sets up the distributed application builder, adds the Redis cache container, registers the API service project, and registers the Blazor web frontend project:

```cs
var builder = DistributedApplication.CreateBuilder(args);
var cache = builder.AddRedis("cache");
var apiService = builder.AddProject<Projects.AspireSample_ApiService>("apiservice");
builder.AddProject<Projects.AspireSample_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WithReference(cache)
    .WaitFor(cache)
    .WithReference(apiService)
    .WaitFor(apiService);
builder.Build().Run();
```

This code begins by creating an `IDistributedApplicationBuilder`, which is the foundation for modeling your distributed application. You then add a Redis container resource named `"cache"` using `builder.AddRedis`. Aspire handles the setup of this container behind the scenes.

Next, you register your minimal API project as `"apiservice"` using `builder.AddProject`, which enables **service discovery** for this service. You also register your Blazor frontend application as `"webfrontend"` and configure it with external HTTP endpoints so you can browse the frontend.

The `.WithReference(cache)` and `.WaitFor(cache)` methods tie the web frontend to the Redis cache, ensuring the cache is started before the frontend attempts to connect. Similarly, `.WithReference(apiService)` and `.WaitFor(apiService)` ensure the frontend references and waits for the API service to be running first.

Finally, `builder.Build().Run()` builds and runs the distributed application using Aspire and the AppHost project.

When you set `AspireSample.AppHost` as the startup project and run the distributed application, Aspire orchestrates the startup sequence for all services according to the dependencies defined with the `.WaitFor` and `.WithReference` methods. The application starts the cache (Redis container) first, followed by the API service, and finally the web frontend.

The running services in the **Aspire dashboard** provide a real-time view of the distributed application's resources and their states.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_8_docx.png)<br>
**Figure 4.8 – Aspire dashboard showing the running services**

The dashboard interface allows you to inspect each running service, including their endpoints and **environment variables**. For example, when you open the web frontend **project details** and scroll down, you can see environment variables such as `ASPNETCORE_ENVIRONMENT`, the Redis cache connection string, and connection information for dependent services such as the API service. Aspire injects these environment variables automatically to enable service discovery and connectivity between projects.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_9_docx.png)<br>
**Figure 4.9 – Screenshot showing the environment variables of the webfrontend project**

This orchestration means you do not need to manage separate Docker Compose files or manually launch each service. The `AppHost` project centralizes orchestration, handling the startup and configuration of all containers and microservice projects.

You can also verify that the Redis container is running in Docker Desktop, started by Aspire without requiring any manual configuration for the Redis container itself. Aspire handles all container management and orchestration behind the scenes.

Aspire injects the necessary environment variables for service discovery, allowing each project to locate and communicate with the others without relying on static IP addresses, ports, or additional configuration.

With the AppHost project handling orchestration and service connectivity, the next step is to see how Aspire applies shared configuration consistently across the services in the solution. This is where the `ServiceDefaults` project comes in.

# Implementing shared configuration with the Service Defaults project

In this section, we're going to examine the `Service Defaults` project, and you will see how this shared project enforces consistent configuration across all distributed microservices. As mentioned previously, this project centralizes cross-cutting concerns such as resilience, service discovery, logging, and OpenTelemetry.

First, let's open the `AspireSample.ServiceDefaults` project file to see its configuration. You will see the key attribute `IsAspireSharedProject` is set to true, indicating that this is a shared project rather than a standalone application:

```cs
<Project Sdk="Microsoft.NET.Sdk">
<PropertyGroup>
<TargetFramework>net10.0</TargetFramework>
<ImplicitUsings>enable</ImplicitUsings>
<Nullable>enable</Nullable>
<IsAspireSharedProject>true</IsAspireSharedProject>
</PropertyGroup>
<ItemGroup>
<FrameworkReference Include="Microsoft.AspNetCore.App" />
<PackageReference Include="Microsoft.Extensions.Http.Resilience" Version="10.0.0" />
<PackageReference Include="Microsoft.Extensions.ServiceDiscovery" Version="10.0.0" />
<PackageReference Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="1.12.0" />
<PackageReference Include="OpenTelemetry.Extensions.Hosting" Version="1.12.0" />
<PackageReference Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.12.0" />
<PackageReference Include="OpenTelemetry.Instrumentation.Http" Version="1.12.0" />
<PackageReference Include="OpenTelemetry.Instrumentation.Runtime" Version="1.12.0" />
</ItemGroup>
</Project>
```

These package references unify how your microservices handle logging, tracing, and fallback strategies, ensuring that resilience, service discovery, OpenTelemetry, and other cross-cutting concerns are consistently applied.

To see how Service Defaults integrates with other microservices, open the `AspireSample.ApiService` project file. There, you will find a project reference to `ServiceDefaults`:

```cs
<Project Sdk="Microsoft.NET.Sdk.Web">
<PropertyGroup>
<TargetFramework>net10.0</TargetFramework>
<ImplicitUsings>enable</ImplicitUsings>
<Nullable>enable</Nullable>
</PropertyGroup>
<ItemGroup>
<ProjectReference Include="..\AspireSample.ServiceDefaults\AspireSample.ServiceDefaults.csproj" />
</ItemGroup>
<ItemGroup>
<PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="10.0.0" />
</ItemGroup>
</Project>
```

Similarly, the `AspireSample.Web` frontend project also references `ServiceDefaults`:

```cs
<Project Sdk="Microsoft.NET.Sdk.Web">
<PropertyGroup>
<TargetFramework>net10.0</TargetFramework>
<ImplicitUsings>enable</ImplicitUsings>
<Nullable>enable</Nullable>
</PropertyGroup>
<ItemGroup>
<ProjectReference Include="..\AspireSample.ServiceDefaults\AspireSample.ServiceDefaults.csproj" />
</ItemGroup>
<ItemGroup>
<PackageReference Include="Aspire.StackExchange.Redis.OutputCaching" Version="13.0.0" />
</ItemGroup>
</Project>
```

This setup ensures that both the API and frontend projects share identical resilience and telemetry settings by referencing `ServiceDefaults`.

Within the API service's `Program.cs` file, we use the `builder.AddServiceDefaults()` extension method to register all necessary cloud-native telemetry, logs, traces, metrics, service discovery, and resilience features such as retry policies and circuit breakers for HTTP calls:

```cs
var builder = WebApplication.CreateBuilder(args);
// Add service defaults & Aspire client integrations.
builder.AddServiceDefaults();
```

The same extension method is included in the web project's `Program.cs` file:

```cs
var builder = WebApplication.CreateBuilder(args);
// Add service defaults & Aspire client integrations.
builder.AddServiceDefaults();
builder.AddRedisOutputCache("cache");
```

If you navigate to the definition of `AddServiceDefaults`, you find it in the `Extensions.cs` file under the ServiceDefaults project. The method configures OpenTelemetry, health checks, service discovery, and HTTP client defaults for resilience and service discovery:

```cs
public static TBuilder AddServiceDefaults<TBuilder>(this TBuilder builder) where TBuilder : IHostApplicationBuilder
{
    builder.ConfigureOpenTelemetry();
    builder.AddDefaultHealthChecks();
    builder.Services.AddServiceDiscovery();
    builder.Services.ConfigureHttpClientDefaults(http =>
    {
        // Turn on resilience by default
        http.AddStandardResilienceHandler();
        // Turn on service discovery by default
        http.AddServiceDiscovery();
    });
    // Uncomment the following to restrict allowed schemes for service discovery.
    // builder.Services.Configure<ServiceDiscoveryOptions>(options =>
    // {
    //     options.AllowedSchemes = ["https"];
    // });
    return builder;
}
```

You also find additional extension methods in this class, such as configuring OpenTelemetry and mapping default health endpoints:

```cs
public static TBuilder AddDefaultHealthChecks<TBuilder>(this TBuilder builder)
{
    builder.Services.AddHealthChecks()
    // Add a default liveness check to ensure app is responsive
    .AddCheck("self", () => HealthCheckResult.Healthy(), ["live"]);
    return builder;
}
public static WebApplication MapDefaultEndpoints(this WebApplication app)
{
    // Adding health checks endpoints to applications in non-development environments has security implications.
    // See https://aka.ms/dotnet/aspire/healthchecks for details before enabling these endpoints.
    if (app.Environment.IsDevelopment())
    {
        // ...
    }
    return app;
}
```

By centralizing these configurations in `ServiceDefaults`, you avoid duplicating boilerplate code for logging, tracing, metrics, and distributed tracing. When you add a new microservice to your solution and reference `ServiceDefaults`, Aspire automatically integrates these settings at runtime, ensuring consistent cross-cutting concern configurations across your distributed environment.

With shared configuration now centralized through `ServiceDefaults`, the next step is to see how the services in the application locate and communicate with one another. We will now look at how Aspire uses service discovery to enable this inter-service communication without relying on hardcoded endpoints.

# Managing inter-service communication and service discovery

In this section, you will see how Aspire manages inter-service communication in a distributed application, focusing on how the `AppHost` project ties services together using service discovery names, and how your Blazor frontend calls the API project using a typed HTTP client that automatically locates the correct endpoint.

First, let's recall the service discovery mechanism in Aspire. When you add a reference from your frontend project to your API service in the `AppHost`, Aspire injects the API service's endpoint address into the frontend application's environment variables. This enables your web frontend to consume and call the API service using Aspire's service discovery, without hardcoding URLs.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_10_docx.png)<br>
**Figure 4.10 – Diagram showing injected connection strings and service endpoints for cache and API services, with Aspire manifest relationships**

The following code in the `AppHost`'s `Program.cs` demonstrates how you define these project references and dependencies:

```cs
var builder = DistributedApplication.CreateBuilder(args);
var cache = builder.AddRedis("cache");
var apiService = builder.AddProject<Projects.AspireSample_ApiService>("apiservice");
builder.AddProject<Projects.AspireSample_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WithReference(cache)
    .WaitFor(cache)
    .WithReference(apiService)
    .WaitFor(apiService);
builder.Build().Run();
```

By adding `.WithReference(apiService)` to the web frontend project, Aspire injects the API service's endpoint into the web frontend's environment variables, making it available for service discovery.

To consume the API service from your Blazor frontend, you register a typed HTTP client in the web project's `Program.cs`. The following code registers the `WeatherApiClient` and configures its base address using the service discovery name:

```cs
builder.Services.AddHttpClient<WeatherApiClient>(client =>
{
    // This URL uses "https+http://" to indicate HTTPS is preferred over HTTP.
    // Learn more about service discovery scheme resolution at https://aka.ms/dotnet/sdschemes
    client.BaseAddress = new("https+http://apiservice");
});
```

The important part here is the base address: `https+http://apiservice`. This tells Aspire to use HTTPS if available; otherwise fallback to HTTP, and to resolve the endpoint using the service discovery name `apiservice` as defined in the AppHost project. At runtime, Aspire resolves this to the actual endpoint, such as `https://localhost:7281`, so you do not need to manually manage URLs or port numbers.

The `WeatherApiClient` class in your web project is a *strongly-typed client* focused on retrieving weather data from the API service. Its implementation is shown below:

```cs
namespace AspireSample.Web;
public class WeatherApiClient(HttpClient httpClient)
{
    public async Task<WeatherForecast[]> GetWeatherAsync(int maxItems = 10, CancellationToken cancellationToken = default)
    {
        List<WeatherForecast>? forecasts = null;
        await foreach (var forecast in httpClient.GetFromJsonAsAsyncEnumerable<WeatherForecast>("/weatherforecast", cancellationToken))
        {
            if (forecasts?.Count >= maxItems)
            {
                break;
            }
            if (forecast is not null)
            {
                forecasts ??= [];
                forecasts.Add(forecast);
            }
        }
        return forecasts?.ToArray() ?? [];
    }
}
public record WeatherForecast(DateOnly Date, int TemperatureC, string? Summary);
```

This client uses the injected `HttpClient` to call the `/weatherforecast` endpoint on the API service, fetches an array of weather forecast records, and returns them. You inject and use this API client in your Blazor weather page component, retrieving the forecast data in the `OnInitializedAsync` method and displaying it in a table.

The AppHost's `Program.cs` defines the distributed application and project references:

```cs
var builder = DistributedApplication.CreateBuilder(args);
var cache = builder.AddRedis("cache");
var apiService = builder.AddProject<Projects.AspireSample_ApiService>("apiservice");
builder.AddProject<Projects.AspireSample_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WithReference(cache)
    .WaitFor(cache)
    .WithReference(apiService)
    .WaitFor(apiService);
builder.Build().Run();
```

The `WeatherApiClient` class in the web project handles fetching weather data:

```cs
namespace AspireSample.Web;
public class WeatherApiClient(HttpClient httpClient)
{
    public async Task<WeatherForecast[]> GetWeatherAsync(int maxItems = 10, CancellationToken cancellationToken = default)
    {
        List<WeatherForecast>? forecasts = null;
        await foreach (var forecast in httpClient.GetFromJsonAsAsyncEnumerable<WeatherForecast>("/weatherforecast", cancellationToken))
        {
            if (forecasts?.Count >= maxItems)
            {
                break;
            }
            if (forecast is not null)
            {
                forecasts ??= [];
                forecasts.Add(forecast);
            }
        }
        return forecasts?.ToArray() ?? [];
    }
}
public record WeatherForecast(DateOnly Date, int TemperatureC, string? Summary);
```

The web project's `Program.cs` registers the typed HTTP client and configures its base address for service discovery:

```cs
builder.Services.AddHttpClient<WeatherApiClient>(client =>
{
    // This URL uses "https+http://" to indicate HTTPS is preferred over HTTP.
    // Learn more about service discovery scheme resolution at https://aka.ms/dotnet/sdschemes
    client.BaseAddress = new("https+http://apiservice");
});
```

By using Aspire's service discovery, your frontend and API projects remain modular and decoupled, with endpoint resolution handled automatically at runtime.

Now that we have seen how Aspire manages service discovery and communication between projects, we can look at how these capabilities can be introduced into an existing .NET application. The next section shows how to move from a Docker Compose-based setup to Aspire orchestration.

# Adding Aspire to existing .NET applications

If you have been using Docker Compose to orchestrate your microservice projects, you are likely familiar with the process of manually adding `Dockerfiles` to each service and writing Docker Compose YAML files to manage the overall architecture. Before Aspire, this was the standard approach for handling distributed applications that included components like a Web API, a Blazor frontend, and dependencies such as a Redis container.

The following diagram contrasts the traditional Docker Compose setup with the Aspire approach, highlighting how Aspire introduces `AppHost` and `ServiceDefaults` projects to orchestrate and configure your distributed application.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_11_docx.png)<br>
**Figure 4.11 – Comparison diagram of Docker Compose architecture (frontend, apiservice, redis) versus Aspire Projects (AppHost, ServiceDefaults, frontend, apiservice, redis)**

With this comparison in mind, let's now see how an existing Docker Compose-based application can be migrated to Aspire. To begin, open Visual Studio and create a new solution.

To begin migrating your existing application to Aspire, open Visual Studio and create a new solution. In this example, you start with two microservices: an API service built with ASP.NET Web API, and a web frontend built with Blazor.

The **Solution Explorer** in Visual Studio displays both the `apiservice` and `frontend` projects, each with their respective files and folders.

So, now the typical existing setup will be handled with the Dockerfiles and Docker Compose files. For that purpose, you right-click each microservice and go to **Add** | **Docker Support**, which creates a Dockerfile for each microservice with all the necessary configurations.

The following code is the `Dockerfile` generated for the API service, including port numbers and other settings:

```cs
# See https://aka.ms/customizecontainer to learn how to customize your debug container and how VS...
# This stage is used when running from VS in fast mode (Default for Debug configuration)
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081
# This stage is used to build the service project
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["apiservice/apiservice.csproj", "apiservice/"]
RUN dotnet restore "./apiservice/apiservice.csproj"
COPY . .
WORKDIR "/src/apiservice"
RUN dotnet build "./apiservice.csproj" -c $BUILD_CONFIGURATION -o /app/build
# This stage is used to publish the service project to be copied to the final stage
FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./apiservice.csproj" -c $BUILD_CONFIGURATION -o /app/publish
# This stage is used in production or when running from VS in regular mode
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "apiservice.dll"]
```

Here is the `Dockerfile` for the frontend microservice:

```cs
# See https://aka.ms/customizecontainer to learn how to customize your debug container and how VS...
# This stage is used when running from VS in fast mode (Default for Debug configuration)
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081
# This stage is used to build the service project
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["frontend/frontend.csproj", "frontend/"]
RUN dotnet restore "./frontend/frontend.csproj"
COPY . .
WORKDIR "/src/frontend"
RUN dotnet build "./frontend.csproj" -c $BUILD_CONFIGURATION -o /app/build
# This stage is used to publish the service project to be copied to the final stage
FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./frontend.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false
# This stage is used in production or when running from VS in regular mode (Default when not using...
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "frontend.dll"]
```

After generating Dockerfiles for both microservices, you need to orchestrate them in a Docker environment using Docker Compose **YAML** files. To do this, right-click `apiservice,` go to **Add | Container Orchestrator Support**, and select **Docker Compose**. This creates a `docker‑compose.yml` file and adds the API service to it.

The following is the initial Docker Compose YAML file for the API service:

```cs
services:
apiservice:
image: ${DOCKER_REGISTRY-}apiservice
build:
context: .
dockerfile: apiservice/Dockerfile
```

Repeat the same steps for the frontend to add it to the orchestrator. After adding the frontend, the Docker Compose YAML file now includes both microservices:

```cs
services:
apiservice:
image: ${DOCKER_REGISTRY-}apiservice
build:
context: .
dockerfile: apiservice/Dockerfile
frontend:
image: ${DOCKER_REGISTRY-}frontend
build:
context: .
dockerfile: frontend/Dockerfile
distributedcache:
image: redis
You will also need a Redis container for distributed caching. Add the Redis image to the Docker Compose file as shown in the preceding snippet.
```

Next, you must configure the microservices and containers to set the port numbers in the Docker Compose orchestrator. Expand the Docker Compose YAML file in **Solution Explorer** and select the Docker Compose override YAML file, which includes all the port numbers, environment variables, and configurations.

The following Docker Compose override YAML file defines the environment variables, port mappings, and volume mounts for the API service and frontend, and configures the Redis-based distributed cache:

```cs
services:
apiservice:
environment:
- ASPNETCORE_ENVIRONMENT=Development
- ASPNETCORE_HTTP_PORTS=8080
- ASPNETCORE_HTTPS_PORTS=8081
ports:
- "8080"
- "8081"
volumes:
- ${APPDATA}/Microsoft/UserSecrets:/home/app/.microsoft/usersecrets:ro
- ${APPDATA}/ASP.NET/https:/home/app/.aspnet/https:ro
frontend:
environment:
- ASPNETCORE_ENVIRONMENT=Development
- ASPNETCORE_HTTP_PORTS=8080
- ASPNETCORE_HTTPS_PORTS=8081
ports:
- "8080"
- "8081"
volumes:
- ${APPDATA}/Microsoft/UserSecrets:/home/app/.microsoft/usersecrets:ro
- ${APPDATA}/ASP.NET/https:/home/app/.aspnet/https:ro
distributedcache:
container_name: distributedcache
restart: always
ports:
- "6379:6379"
```

Managing all this configuration, including indentation, port numbers, and other settings, can be challenging as your solution grows. Even with only three microservices, the configuration fills almost the entire page.

Aspire replaces this overhead with a more integrated approach, allowing your .NET solution itself to orchestrate containers, references, and environment variables in C# code. To shift from Docker Compose to Aspire, you need to add a Aspire orchestrator to your project to handle all these configurations.

To migrate from Docker Compose to Aspire, you need to do the following:

1. Delete the Docker Compose YAML files and all related files inside each microservice.
2. Right-click the API service (`apiservice`) and add **Aspire Orchestrator Support**.
3. Select your solution and location, then select the **OK** button.

This scaffolds the code by adding the Aspire projects: the orchestrator project (`AppHost`) and the shared configuration project (`ServiceDefaults`).

You can also add these projects manually by right-clicking and adding a new project, then searching for Aspire to find the `AppHost` and `ServiceDefaults` project templates.

Once the Aspire projects are added, the AppHost project becomes the orchestrator, managing containers, environment variables, and service discovery. It acts as the startup project and references the other projects. The ServiceDefaults project provides shared configuration for resilience, service discovery, and telemetry across all distributed microservices.

As a result, you no longer need to rely on Docker Compose YAML files for orchestration. Instead, you can run the `AppHost` project, which orchestrates and spins up the containers and references using the Aspire distributed architecture.

The progress dialog in Visual Studio confirms that the API service is being added to the Aspire orchestration.

To examine the project structure after migrating from Docker Compose to Aspire orchestration, you start by looking at the `AppHost` project. When you open this project, you see that it currently only includes the API service. In the `Program.cs` file, only the API service is added, reflecting that the Aspire orchestration was initially set up from the API service.

If you want to include the frontend microservice in your distributed architecture, you can do one of two options:

* Right-click the `frontend` project and add **Aspire orchestrator support**.
* Manually add the `frontend` project reference in the orchestration code.

Choosing the first option is recommended, as it automatically adds the required NuGet packages and project references. When you add **Aspire orchestrator support** to the `frontend` project, Visual Studio detects that an Aspire AppHost project already exists and prompts you to update it to include the frontend in its orchestration.

You will see a dialog confirming that the orchestrator project will be updated to add the frontend project for orchestration.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_4_12_docx.png)<br>
**Figure 4.12 – Visual Studio prompting to add the frontend project to the existing Aspire orchestration**

After confirming, Visual Studio adds a line of code to the orchestration and updates the `AppHost` project to reference the frontend application. Additionally, the frontend project now references the `ServiceDefaults` project, ensuring that all cross-cutting concerns are applied to the frontend microservice as well.

The following XML shows the `AppHost` project file after adding the frontend reference:

```cs
<Project Sdk="Aspire.AppHost.Sdk/13.0.0">
<PropertyGroup>
<OutputType>Exe</OutputType>
<TargetFramework>net10.0</TargetFramework>
<ImplicitUsings>enable</ImplicitUsings>
<Nullable>enable</Nullable>
<UserSecretsId>0ae76263-00b5-49b4-9083-71ba2c3866fc</UserSecretsId>
</PropertyGroup>
<ItemGroup>
<ProjectReference Include="..\apiservice\apiservice.csproj" />
<ProjectReference Include="..\frontend\frontend.csproj" />
</ItemGroup>
</Project>
```

You can also see that the frontend project file now includes a reference to the `ServiceDefaults` project:

```cs
<ProjectReference Include="..\ExistingApptoAspire.ServiceDefaults\ExistingApptoAspire.ServiceDefaults.csproj" />
```

In the orchestration code, the frontend project is added alongside the API service:

```cs
var builder = DistributedApplication.CreateBuilder(args);
builder.AddProject<Projects.apiservice>("apiservice");
builder.AddProject<Projects.frontend>("frontend");
builder.Build().Run();
```

To add Redis as a backing service, you use the NuGet package manager. Right-click on **Dependencies** of the AppHost project and select the **Add Aspire package** option. This allows you to filter and install Aspire hosting packages, such as `Aspire.Hosting.Redis`, which provides Redis support for Aspire.

You select the Redis package and install it into the AppHost project. This enables the use of the Redis extension method in your orchestration code.

The following code assigns a variable for the Redis cache and configures the dependencies between the distributed microservices:

```cs
var builder = DistributedApplication.CreateBuilder(args);
var cache = builder.AddRedis("cache");
var apiService = builder.AddProject<Projects.apiservice>("apiservice");
builder.AddProject<Projects.frontend>("frontend")
    .WithExternalHttpEndpoints()
    .WithReference(cache)
    .WaitFor(cache)
    .WithReference(apiService)
    .WaitFor(apiService);
builder.Build().Run();
```

This configuration injects the connection settings for the cache and the service discovery endpoint for the API service into the frontend project.

Once you set the `AppHost` project as the startup project and run it, the entire distributed architecture is activated in the Aspire environment. All resources will be running successfully in the distributed environment.

# Summary

In this chapter, you built and explored your first Aspire distributed application using Visual Studio project templates and Docker Desktop. You created a solution that brought together a Blazor frontend, an API service, and a Redis cache. You then used the **Aspire dashboard** to inspect the running resources and understand how the different projects fit together. You examined the responsibilities of `AppHost`, `ServiceDefaults`, `ApiService`, and `web`, explored how AppHost manages orchestration and startup dependencies, and saw how ServiceDefaults centralizes shared concerns such as logging, tracing, resilience, health checks, and service discovery.

You also looked at how services communicate without hardcoded endpoints and compared Aspire orchestration with Docker Compose, including how an existing containerized application can be migrated to Aspire. The key takeaway is that Aspire centralizes orchestration, shared configuration, and service discovery while allowing individual projects to remain modular and focused on their own responsibilities. With this foundation, you are ready to move beyond the starter application and apply these concepts to a more realistic distributed system.

In the next chapter, you will build an eShop microservices architecture using PostgreSQL, Redis, RabbitMQ, and a Blazor frontend, bringing together the orchestration and service-integration techniques you have learned so far.

