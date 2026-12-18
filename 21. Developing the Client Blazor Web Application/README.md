## Developing the Client Blazor Web Application

In the previous chapter, we secured the Basket microservice using Keycloak, configured **JWT** bearer authentication, and protected its endpoints from unauthenticated access. With the Catalog and Basket microservices now communicating through synchronous and asynchronous mechanisms and the Basket **API** secured, the backend foundation of our distributed application is in place.

In this chapter, we will turn our attention to the client-facing layer by developing a Blazor web application for the eShop. We will create the WebApp project and add it to the Aspire application, configure its references to the Catalog and Basket microservices, and use Aspire **service discovery** so that the frontend can communicate with these services without relying on hardcoded endpoints.

We will then integrate the Catalog microservice with the Blazor application by linking the shared `Product` model, creating and registering a typed `CatalogApiClient`, and using it to retrieve product data. Building on this integration, we will develop the `Products.razor` page with **streaming rendering**, add it to the application navigation, and verify the communication flow through the Aspire dashboard. Finally, we will configure Redis-backed **output caching** to reduce unnecessary calls to the Catalog microservice and improve the responsiveness of the `Products` page.

By the end of the chapter, we will have a functional Blazor frontend integrated with the distributed backend, providing the foundation for the additional client-facing and AI-powered capabilities introduced later in the book.

In this chapter, we'll be covering the following topics:

* Creating the Blazor web application and Aspire integration
* Integrating the Catalog microservice with the Blazor application
* Registering the Catalog API client with Aspire service discovery
* Developing the Products Razor page
* Testing the Products page
* Enabling output caching with Redis
* Applying and testing output caching on the Products page

# Creating the Blazor Web Application and Aspire Integration

In this section, we are going to develop a client Blazor web application that integrates with our distributed microservices architecture. Using Visual Studio, we will create a new Blazor web application, orchestrate it with Aspire, and connect it to internal microservices such as Catalog and Basket. You will focus on configuring project references, setting up **service defaults**, and preparing the application for further integration.

To create the Blazor web application and add it to your solution:

1. Open Visual Studio.
2. Navigate to the `frontend` folder in your solution; right-click the folder and select **Add** | **New Project**.
3. In the **Add a new project** dialog, select **Blazor Web App** as the project template.
4. Name the project `WebApp` and choose the desired location.
5. Click the **Next** button.
6. Leave all configurations as default: **.NET 10** as the **Framework**, select **None** for **Authentication type**, enable **Configure for HTTPS**, and check the **Include sample pages** option.
7. Ensure you select the option **Enlist in Aspire orchestration**. Enlisting the application will add the client application to the Aspire environment and include AppHost and service default configurations.
8. Select the **Create** button to generate the Blazor web application under the `frontend` folder.

After creating the project, check the `AppHost` and ServiceDefaults to confirm that your new web application is included in the Aspire environment. Double-click the AppHost project to see that it references the newly created `WebApp` project, as shown here:

```csproj
<ProjectReference Include="..\WebApp\WebApp.csproj" />
```

Then, open the AppHost `Program.cs` file to view the infrastructure as code, and scroll to the end of the project definition to find the line of code added by Aspire for enlisting the web application:

```cs
Builder.AddProject<Projects.WebApp>("webapp")
```

After confirming your Blazor Web App is included in the Aspire environment, you need to review and adjust the service defaults and project references to ensure proper orchestration and integration with other microservices.

The Aspire tooling automatically adds a reference to the `ServiceDefaults` project in your Blazor Web App's project file. The following line in the `WebApp.csproj` file is present to include the shared service defaults:

```csproj
<ProjectReference Include="..\ServiceDefaults\ServiceDefaults.csproj" />
```

This reference ensures that your web application inherits the standard configuration and cross-cutting concerns defined for all services in the distributed system.

Next, open the `Program.cs` file in your `WebApp` project. Here, you will find that Aspire has inserted two important lines of code. The first is

```cs
builder.AddServiceDefaults();
```

This line adds the default service configuration to the dependency injection container.

The other important line is

```cs
app.MapDefaultEndpoints();
```

This line configures the default HTTP endpoints for the application, which includes endpoints for structured logging and health checks.

You might want to refactor the placement of these lines for clarity and maintainability. Move the `AddServiceDefaults()` call inside the section where you add services to the container, and ensure that `MapDefaultEndpoints()` is included under the HTTP request pipeline configuration. This keeps your configuration organized and aligns with Aspire's conventions for cross-cutting concerns.

Here's the updated structure in the web app's `Program.cs` file:

```cs
using WebApp.Components;
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.Services.AddRazorComponents()
.AddInteractiveServerComponents();
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error", createScopeForErrors: true);
    // The default HSTS value is 30 days. You may want to change this for production scenarios.
    app.UseHsts();
}
app.UseHttpsRedirection();
app.UseAntiforgery();
app.MapStaticAssets();
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();
```

After understanding the Aspire structure and the integration of your web application, you need to ensure that your client application is properly connected to the Catalog **microservice**. To do this, modify the AppHost's `Program.cs` file to reference the Catalog and Basket microservices from the web application.

Update the project definition in AppHost's `Program.cs` as follows:

```cs
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WithReference(rabbitmq)
    .WaitFor(catalogDb)
    .WaitFor(rabbitmq);
var basket = builder
    .AddProject<Projects.Basket>("basket")
    .WithReference(cache)
    .WithReference(catalog)
    .WithReference(rabbitmq)
    .WithReference(keycloak)
    .WaitFor(cache)
    .WaitFor(rabbitmq)
    .WaitFor(keycloak);
var webapp = builder
    .AddProject<Projects.WebApp>("webapp")
    .WithExternalHttpEndpoints()
    .WithReference(catalog)
    .WithReference(basket)
    .WaitFor(catalog)
    .WaitFor(basket);
builder.Build().Run();
```

This configuration does the following:

* Adds the Catalog and Basket microservices as projects, specifying their dependencies and wait conditions.
* Adds the WebApp project, exposes its HTTP endpoints for external access, and references both the Catalog and Basket microservices.
* Ensures that the web application waits for the Catalog and Basket services to be ready before launching.

To enable your Blazor web application to communicate with internal microservices, you configure it within Aspire so it can discover the routes and environment variables for the Catalog and Basket microservices. The setup allows the web application to connect and interact with these services. You also add a `WaitFor` extension method to ensure that the microservices are running (ready) before the client web application launches.

You have now created the Blazor web application and orchestrated it into the Aspire environment. With this foundation, you are ready to consume the Catalog microservice from the web application, allowing you to fetch product listings or details into your Blazor components.

# Integrating the Catalog microservice with the Blazor application

You will now focus on integrating the client web application with the Catalog microservice using a Catalog API client. This involves linking the `Product` model from the Catalog project into your WebApp project and creating a Catalog API client class to fetch product data via HTTP calls.

To share the `Product` model from the Catalog microservice with your web application:

1. In Visual Studio, right-click the WebApp project and create a new folder named `Models`.
2. Instead of duplicating the `Product` class, right-click the `Models` folder and select **Add** | **Existing Item**.
3. Navigate to the Catalog microservice project, then to `Models/Product`, and select the `Product.cs` file.
4. At the file selection dialog, choose **Add As Link** from the **Add** dropdown.

By adding the file as a link, you ensure that any changes made to the `Product` domain model in the Catalog microservice will automatically propagate to all linked locations, including your web application. The source of this file remains in the Catalog `Models` folder, but it is now accessible in your web application for use in the Catalog API client class.

You can verify that the link has been added by checking the WebApp project file:

```csproj
    <Compile Include="..\Catalog\Models\Product.cs" Link="Models\Product.cs" />
```

The following code shows the `Product` class as it appears after being linked to the WebApp `Models` folder:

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

This approach ensures consistency across your microservices and client application, as updates to the `Product` model are reflected everywhere the link is used.

To integrate with the Catalog microservice, you need to create a `CatalogApiClient` class in your Blazor Web App. This client will handle communication between your client application and the Catalog microservice.

Right-click your WebApp project and add a new folder named `ApiClients`, and inside this folder, add a new class named `CatalogApiClient`.

Begin by importing the `Catalog.Models` namespace at the top of your new class file to access the shared `Product` domain model.

The following code defines the `CatalogApiClient` class, which uses an `HttpClient` injected via its **primary constructor**:

```cs
using Catalog.Models;
namespace WebApp.ApiClients;
public class CatalogApiClient(HttpClient httpClient)
{
    public async Task<List<Product>> GetProducts()
    {
        var response = await httpClient.GetFromJsonAsync<List<Product>>($"/products");
        return response!;
    }
    public async Task<Product> GetProductById(int id)
    {
        var response = await httpClient.GetFromJsonAsync<Product>($"/products/{id}");
        return response!;
    }
}
```

This class provides two asynchronous methods for integration:

* `GetProducts()`: This sends an HTTP `GET` request to the `/products` endpoint of the Catalog microservice, retrieves a list of products, and returns it as a list of `Product` objects.
* `GetProductById(int id)`: This sends an HTTP `GET` request to `/products/{id}` to fetch a single product by its ID and returns the corresponding `Product` object.

By implementing these methods, your client application can retrieve product data from the Catalog microservice efficiently.

With the API client now defined, the next step is to make it available to the Blazor application and connect it to the Catalog service through Aspire service discovery.

# Registering the Catalog API client with Aspire service discovery

Rather than hardcoding the Catalog service's hostname or port, the WebApp can address it by the logical service name defined in AppHost. Aspire then resolves that name to the appropriate running endpoint.

Open the WebApp project's `Program.cs` file and locate the section where services are registered with the **dependency injection** container. Add `CatalogApiClient` as a typed HTTP client:

```cs
builder.Services.AddHttpClient<CatalogApiClient>(client =>
{
    client.BaseAddress = new("https+http://catalog");
});
```

`AddHttpClient<CatalogApiClient>` registers `CatalogApiClient` with the dependency injection container and provides it with a configured `HttpClient`. The client can therefore be injected into Razor components or other application services that need to retrieve product information from Catalog.

The important part of this configuration is the base address:

```http
https+http://catalog
```

Here, `catalog` is the **logical name** assigned to the `Catalog` microservice in `AppHost`. The `https+http` scheme allows service discovery to prefer HTTPS when it is available and fall back to HTTP otherwise.

Because the client uses a logical service name rather than a fixed network address, the web app does not need to know which hostname or port has been assigned to the Catalog microservice at runtime. This is particularly useful in a distributed application, where endpoints can vary between development, testing, and deployment environments.

For the logical name to be available to the web app, however, the relationship between the two projects must also be declared in `AppHost`.

The `Catalog` project is registered with the logical name `catalog`:

```cs
var catalog = builder
    .AddProject<Projects.Catalog>("catalog");
```

The web app then references the `Catalog` resource:

```cs
var webapp = builder
    .AddProject<Projects.WebApp>("webapp")
    .WithExternalHttpEndpoints()
    .WithReference(catalog)
    .WithReference(basket)
    .WaitFor(catalog)
    .WaitFor(basket);
var catalog = builder.AddProject<Projects.Catalog>("catalog");
```

The following two calls serve different purposes:

* `WithReference(catalog)` makes the `Catalog` service-discovery information available to `WebApp`.
* `WaitFor(catalog)` delays the `WebApp`'s startup until the `Catalog` resource is ready.

Together, these configurations establish the connection between `WebApp` and `Catalog`. `AppHost` defines the relationship between the resources, while the typed HTTP client in `WebApp` uses the logical name `catalog` when making requests

The communication path can therefore be viewed as follows:

```
WebApp
   |
   | CatalogApiClient
   | https+http://catalog
   v
Aspire service discovery
   |
   v
Catalog microservice
```

```mermaid
flowchart TD
    WebApp["WebApp"] -->|"CatalogApiClient<br/>https+http://catalog"| Discovery["Aspire service discovery"]
    Discovery --> Catalog["Catalog microservice"]
```

When `CatalogApiClient` sends a request such as

```cs
httpClient.GetFromJsonAsync<List<Product>>("/products");
```

the relative `/products` path is combined with the configured logical base address. Aspire service discovery resolves `catalog` to the running `Catalog` endpoint, allowing the request to reach the microservice without a hardcoded hostname or port.

This separation is useful because each part has a clear responsibility: `AppHost` describes which resources can communicate, while `CatalogApiClient` defines how the web app communicates with `Catalog` over **HTTP**.

With `CatalogApiClient` registered and service discovery configured, the web app is ready to consume product data from the `Catalog` microservice. In the next section, we will inject this client into the `Products` Razor page and use it to retrieve and display the product catalog.

# Developing the Products Razor page

In this section, we will create a Razor component for the `Products` page, inject `CatalogApiClient`, retrieve the product collection asynchronously, and present the results in a table containing each product's image, name, description, and price.

Let's begin:

In the WebApp project, navigate to the `Components/Pages` folder. Right-click the folder, select **Add** | **Razor Component**, name the component `Products.razor`, and add it to the project.

Remove all the existing code in this file. Begin the component with the page route, required namespaces, the injected API client, and streaming rendering:

```razor
@page "/products"
@using Catalog.Models
@using WebApp.ApiClients
@inject CatalogApiClient CatalogApiClient
@attribute [StreamRendering(true)]
```

The `@page` directive exposes the component through the `/products` route. The `@inject` directive provides the component with the `CatalogApiClient` that we registered earlier.

The `[StreamRendering(true)]` attribute allows the page to render its initial content while the asynchronous product request is still being completed. This is useful because the page does not need to remain blank while it waits for `Catalog` to return its data.

Next, add the page title and heading:

```razor
<PageTitle>Products</PageTitle>
<h1>Products</h1>
<p>Here are some of our amazing outdoor products that you can purchase.</p>
```

The page needs to handle three possible states: the products are still loading, no products are returned, or products are available to display. The following conditional rendering handles these states:

```razor
@if (products == null)
{
    <p><em>Loading...</em></p>
}
else if (products.Count == 0)
{
    <p>
        <em>There is a problem loading our products. Please try again later.</em>
    </p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>Image</th>
                <th>Name</th>
                <th>Description</th>
                <th>Price</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var product in products)
            {
                <tr>
                    <td>
                        <img height="80"
                             width="80"
                             src="https://raw.githubusercontent.com/MicrosoftLearning/AI-102-AIEngineer/main/data/images/@product.ImageFile" />
                    </td>
                    <td>@product.Name</td>
                    <td>@product.Description</td>
                    <td>@product.Price.ToString("C2")</td>
                </tr>
            }
        </tbody>
    </table>
}
```

When `products` is null, the page displays a loading message. If the request completes but returns no `products`, the page displays an error message. If products are available, the page generates a table listing each product's image, name, description, and price.

We now need to populate the `products` collection.

The following code in the `@code` block declares the `products` variable and loads the products asynchronously when the page initializes:

```razor
@code {
    private List<Product>? products;
    protected override async Task OnInitializedAsync()
    {
        // Simulate asynchronous loading to demonstrate streaming rendering
        products = await CatalogApiClient.GetProducts();
    }
}
```

When the component initializes, `OnInitializedAsync()` calls `CatalogApiClient.GetProducts()`. This method sends an HTTP `GET` request to the `/products` endpoint of the `Catalog` microservice and retrieves the available `products`. The returned `Product` objects are then assigned to the products collection.

Once that asynchronous operation completes, the page renders the resulting data in the table.

Now, if you look at the top of the page, you will see two `using` statements. You can move these `using` statements to the `_Imports.razor` file to simplify your code and make these imports available globally to all pages in your Blazor application.

After editing your `using` statements and developing the `Products.razor` page, you need to adjust the layout to make the **Products** page accessible from the main navigation menu. To do this, update the navigation menu component so users can easily find and access the `Products` page from the Blazor application's **UI**.

Open the `NavMenu.razor` file located under `Components/Layout` in your Blazor project. At the end of the existing navigation links, copy one of the existing `<NavLink>` elements. Add a new `<NavLink>` for the **Products** page, setting the `href` to `"products"` and the link text to `Products`:

```razor
<div class="nav-item px-3">
    <NavLink class="nav-link" href="products">
        <span class="bi bi-list-nested-nav-menu" aria-hidden="true">&lt;/span>
        Products
    </NavLink>
</div>
```

By adding this link, you will see a "**Products**" section in your main menu, allowing you to select and navigate directly to the `Products.razor` page.

With the **Products** page implemented, the application now has a frontend component capable of retrieving data through `CatalogApiClient` and presenting it to the user. The next step is to run the distributed application and verify that the entire communication path works as expected.

# Testing the Products page

Now that the **Products** page is implemented, we can verify that the web app communicates with the Catalog microservice through the typed HTTP client and correctly displays the returned product data.

To test the **Products** page and verify integration with the Catalog microservice:

Open Visual Studio, right-click the `AppHost` project and select **Set as Startup Project**. Run the application.

Running the project will launch your web application, which serves as the UI client for your **distributed system**. Once the application is running, you can access the Blazor web application through the provided HTTP link.

When the Aspire dashboard opens, locate the **webapp** resource. Selecting it allows you to inspect its endpoints and environment variables. Under **Environment variables**, you will find service discovery links for both the Basket and Catalog microservices. These links enable the web application to discover and call the microservices dynamically.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_11_1.png)<br>
**Figure 11.1 – Service discovery links for the Basket and Catalog microservices**

To access the Blazor web application, select the HTTP link associated with the `webapp` project. In the running application, you will see the **Products** page listed in the navigation menu.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_11_2.png)<br>
**Figure 11.2 – WebApp UI**

Selecting the **Products** option in the navigation menu will redirect you to the **Products** page, where the Catalog microservice returns product data.

Before testing, you may want to set a breakpoint in the `Products.razor` page. In Visual Studio, scroll to the `OnInitializedAsync` method in `Products.razor` and set a breakpoint. This allows you to debug and verify that the page is correctly calling the `CatalogApiClient` and retrieving product data from the Catalog microservice.

```cs
  protected override async Task OnInitializedAsync()
    {
        // Simulate asynchronous loading to demonstrate streaming rendering
        products = await CatalogApiClient.GetProducts();
    }
```

After placing breakpoints, return to your Blazor web application and select the **Products** menu item. When you do this, your breakpoint will be triggered, confirming that the application is retrieving products by communicating with the Catalog microservice and returning a list of products.

You will see that there are nine products being fetched. Press *F5* to continue, and these nine products will be displayed on the **Products** Razor page in a table format. This confirms that the integration with the Catalog microservice is functioning as intended.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_11_3.png)<br>
**Figure 11.3 – Products page**

The following code in your `Products.razor` page demonstrates how the products are loaded asynchronously using the CatalogApiClient:

```razor
@code {
    private List<Product>? products;
    protected override async Task OnInitializedAsync()
    {
        // Simulate asynchronous loading to demonstrate streaming rendering
        products = await CatalogApiClient.GetProducts();
    }
}
```

You can further verify this integration by inspecting the AppHost dashboard and navigating to the **Traces** section and opening the **Products** page again. The trace should show an HTTP `GET` request to `/products`, with the web app calling the Catalog microservice.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_11_4.png)<br>
**Figure 11.4 – Traces view showing HTTP `GET` request to `/products`**

Clicking this entry reveals that the `GET` products request for the **Products** page is being made, and the web application is calling the Catalog microservice to retrieve products from the Catalog PostgreSQL database. The data is then returned to your application and rendered in the table.

This confirms that your Blazor web application's **Products** page is successfully fetching data from the Catalog microservice using the Aspire environment and the typed HTTP client object.

The **Products** page is now functional, but every request can still result in the page being generated again and the Catalog microservice being called. For requests that can tolerate a short period of cached data, we can reduce this repeated work by introducing output caching.

# Enabling output caching with Redis

The **Products** page currently retrieves product information from the Catalog microservice whenever the page needs to be generated. When several equivalent requests arrive within a short period, repeatedly executing the same application logic and making the same downstream request can be unnecessary.

*Output* *caching* helps avoid this repeated work by temporarily storing the generated response. Subsequent equivalent requests can then be served directly from the cache instead of executing the full request path again.

For the **Products** page, this means that a cached response can avoid repeated calls to Catalog during the configured cache period.

The cache duration is also important. If product data changes frequently, a longer cache duration might cause users to see stale information. The cache policy should therefore balance improved performance against the need to keep the displayed data up to date.

In this application, you will use **Redis** as the backing store for output caching.

Open the `AppHost` project and confirm that Redis is already installed as a backing service. The application already defines a Redis resource named `cache` in `Program.cs`:

```cs
var cache = builder
    .AddRedis("cache")
    .WithRedisInsight()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

Next, update the existing `WebApp` configuration to add a reference to this Redis resource:

```cs
var webapp = builder
    .AddProject<Projects.WebApp>("webapp")
    .WithExternalHttpEndpoints()
    .WithReference(cache)
    .WithReference(catalog)
    .WithReference(basket)
    .WaitFor(catalog)
    .WaitFor(basket);
```

The `WithReference(cache)` call makes the Redis connection information available to the `WebApp`. The application can then use this Redis instance as the backing store for output caching.

With Redis now added and referenced by the `WebApp`, you are ready to configure output caching for the **Products** page.

Next, integrate Redis output caching into the `WebApp` project. Right-click **Dependencies**, select **Add Aspire package**, and search for the `Aspire.StackExchange.Redis.OutputCaching` NuGet package. Install the package in the `WebApp` project.

The following line in your `WebApp`'s `.csproj` file confirms the package installation:

```csproj
<PackageReference Include="Aspire.StackExchange.Redis.OutputCaching" Version="13.5.4" />
```

Next, configure output caching in the `Program.cs` file of your `WebApp` project. Start by adding Redis output cache registration to the dependency injection container, referencing the Redis resource named `cache` that you defined in the `AppHost`:

```cs
builder.AddRedisOutputCache("cache");
```

The connection name must match the Redis resource name defined in the AppHost. Because the `WebApp` already references this resource through `WithReference(cache)`, Aspire makes the Redis connection information available to the `WebApp` at runtime.

Next, add the output caching **middleware** to the HTTP request pipeline:

```cs
app.UseOutputCache();
```

Your updated `Program.cs` file in the `WebApp` project should now include these lines to enable Redis-backed output caching:

```cs
builder.Services.AddHttpClient<CatalogApiClient>(client =>
{
    client.BaseAddress = new("https+http://catalog");
});
builder.AddRedisOutputCache("cache");
builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();
var app = builder.Build();
app.MapDefaultEndpoints();
app.UseOutputCache();
```

With these changes, your Blazor web application is now configured to use Redis for output caching, allowing you to apply caching policies such as duration to specific pages or the entire site. This setup helps you balance fresh data with improved performance by reducing unnecessary calls to the microservices.

# Applying and testing output caching on the Products page

To enable output caching for the **Products** page, add an output caching attribute near the top of the page. After the attribute used for stream rendering, add another attribute that configures output caching with a duration of five seconds.

For this example, the page output will be cached for five seconds. This short interval makes the caching behavior easy to observe while still demonstrating the trade-off between reducing repeated work and keeping product information reasonably fresh.

The following code in `Products.razor` demonstrates where to add the output cache attribute:

```razor
@page "/products"
@inject CatalogApiClient CatalogApiClient
@attribute [StreamRendering(true)]
@attribute [OutputCache(Duration = 5)]
<PageTitle>Products</PageTitle>
<h1>Products</h1>
<p>Here are some of our amazing outdoor products that you can purchase.</p>
@if (products == null)
{
    <p><em>Loading...</em></p>
}
else if (products.Count == 0)
{
    <p><em>There is a problem loading our products. Please try again later.</em></p>
}
else
{
    <table class="table">
    <thead>
    <tr>
    <th>Image</th>
    <th>Name</th>
    <th>Description</th>
    <th>Price</th>
    </tr>
    </thead>
    <tbody>
    @* Product rows rendered here *@
    </tbody>
    </table>
}
```

You need to import the required `using` statement for ASP.NET Core output caching. Move the following `using` statement to your `Imports.razor` file so it is available throughout your application:

```razor
@using Microsoft.AspNetCore.OutputCaching
```

This ensures that output caching is activated for the entire page. With the `[OutputCache(Duration = 5)]` attribute, ASP.NET Core will cache the rendered HTML for 5 seconds. When you send an HTTP `GET` request to the `/products` page, your Redis-backed output cache stores the generated HTML. After five seconds, the cache expires and the next request fetches fresh data from the Catalog microservice.

To test output caching in your Blazor web application, set `AppHost` as the startup project and run the distributed application. Make sure Docker Desktop is running in the background.

The Aspire dashboard opens and shows the projects and backing services starting. Once the `WebApp` and Redis cache are running successfully, select the **HTTPS endpoint** for the client application.

Navigate to the **Products** page in your client application. On the first load, the web app sends a `GET` request to the Catalog microservice to retrieve the product data. This response is then stored in the Redis-backed output cache.

Refresh the page within five seconds. The response should be returned immediately from the output cache, without another call to the Catalog microservice. If you have placed a breakpoint in the code that retrieves products from Catalog, the breakpoint should not be triggered for this cached request.

After the five-second cache duration expires, refresh the page again. The cached response is no longer valid, so the web app sends a new request to the Catalog microservice to retrieve fresh product data. At this point, the breakpoint should be triggered again, and the new response is cached for the next five seconds.

You can also observe this behavior in the Aspire dashboard under **Traces**. The first HTTP `GET` request shows the web app calling the Catalog microservice to retrieve the product data. A subsequent request made within the cache duration is served from the Redis-backed output cache, so no corresponding downstream call to Catalog is required. Once the cache expires, the next request again includes a call to the Catalog microservice.

# Summary

In this chapter, you completed the client-side integration of the eShop application by connecting the web app to the Catalog and Basket microservices. You used Aspire service discovery to reference the microservices without hardcoding their endpoints. You also configured startup dependencies so that the web app waits for the required services to become available before starting.

You also configured typed HTTP clients to communicate with the backend services and introduced Redis-backed output caching for the `Products` page. By caching generated responses for a short period, the application can avoid unnecessary repeated calls to the Catalog microservice while still keeping product information reasonably fresh.

At this point, the eShop application is running as a complete distributed system. Aspire orchestrates the WebApp, Catalog and Basket microservices, and supporting services such as PostgreSQL, Redis, RabbitMQ, and Keycloak. With the application working locally, the next step is to move beyond the development environment and deploy the complete solution to the cloud.

*[Chapter 12](https://subscription.packtpub.com/book/programming/9781808492778/12)* takes that next step by deploying the eShop Aspire application to Azure Container Apps, where you will provision the required Azure resources, deploy the microservices and backing services, and verify the running application using the Azure portal and Aspire dashboard.

