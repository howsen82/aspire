# 2 Managing Infrastructure Components With Containers and Integrations

### This chapter covers

* The fundamentals of Docker containers.
* Integrating a Keycloak Docker container with .NET Aspire to enable SSO security.
* Understanding .NET Aspire integrations and their benefits over raw Docker containers.
* Adding a pre-built .NET Aspire integration for Redis to an application.
* Building a custom .NET Aspire integration library from scratch.

In a real-life enterprise-grade application, services need to be connected to various infrastructure components, such as databases, message brokers, etc.. In this chapter, we will discuss two ways infrastructure components can be wired up in a .NET Aspire application:

1. By using Docker containers
2. Via the .NET Aspire integration libraries

In order to be able to follow this chapter, you would need to know what Docker containers are. So, this is what we will look at first.

## 2.1 Docker containers overview

Docker is a technology that allows executable applications to be isolated into so-called **containers**. This technology is covered in detail in a great book by Jeff Nickoloff called "Docker in Action". Here is an overview of what this technology is.

Docker containers are a lightweight, portable, and isolated environment that allows developers to run applications consistently across different environments. They encapsulate an application along with all its dependencies (like libraries, binaries, and configuration files) into a single package. This ensures that the application will run the same way regardless of where it is deployed, whether on a developer's local machine, in a test environment, or production.

Because containers run in their own isolated environments, they don't interfere with other containers or the host system. This isolation is achieved through kernel-level features like namespaces and groups in Linux.

Unlike traditional virtual machines, Docker containers share the host system's OS kernel, making them much more lightweight. They don't require a full OS installation for each container, leading to faster startup times and lower resource usage.

Containers can run on any system that has Docker installed, making it easy to move applications between different environments (e.g., from development to production) without worrying about compatibility issues.

**Docker images** are the building blocks used to create Docker containers. They are essentially snapshots or templates that contain everything needed to run an application, including the application code, libraries, dependencies, environment variables, and configuration files. When you create a container, you are instantiating a Docker image.

The Docker Hub website, **hub.docker.com**, has a very wide collection of Docker images. They include popular software packages, such as SQL Server, RabbitMQ, the abovementioned Keycloak, Grafana, etc. All of these images can be used directly to launch containers, but they can also be used as base images for other images if any new functionality needs to be added.

## 2.2 Keycloak overview

Keycloak is an open-source identity and access management solution that provides authentication and authorization services to applications and services. It is designed to make it easy to secure applications with minimal effort, offering features like single sign-on (SSO), identity brokering, user federation, and more. Keycloak acts as an identity provider (IdP) and allows developers to integrate security features into their applications without needing to write extensive custom code for authentication and authorization.

While Keycloak is an open-source software freely available in a Docker container, it's frequently used by real commercial enterprises for SSO and identity management. This is because it's relatively simple to set up and contains pretty much any feature that an IdP solution needs, such as easily customizable login pages that can include any type of company branding.

Keycloak also supports many modern-day security features, such as multi-factor authentication. Any features that aren't natively supported by Keycloak can be enabled via numerous plugins available in its ecosystem. Moreover, developers can write their own custom plugins.

Each Keycloak instance supports multiple domains, which, in Keycloak terminology, are known as **realms**. One thing that makes Keycloak easy to set up is that each realm can be easily exported as a JSON file. When we then set up a new instance of it, the JSON file can be imported, which will repopulate this instance with OIDC client applications, users, roles, and other settings. In this chapter, we will see an example of importing a Keycloak realm.

Now, we are ready to start learning how a Keycloak Docker container can be hosted inside an Aspire app.

## 2.3 Initial setup

The sample solution we will be talking about is available via the following address:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireWithKeycloakContainer/AspireApp>

As before, our setup is based on the starter Aspire project. This is done to make it easier for you to see what components have changed compared to the original setup.

Besides the Aspire host application, we have the following apps:

* An app with the name **webfrontend**, which is a front-end Blazor application
* An app with the name **apiservice**, which is a Web API ASP.NET Core application
* Keycloak Docker container with the name **idp**.

Before we launch our .NET Aspire host, we need to make sure the Docker environment is configured on the machine and it's running. Otherwise, the **idp** container will fail to start. If we launch our .NET Aspire host, our dashboard will look similar to Figure 2.1.

##### Figure 2.1 Aspire dashboard with a Keycloak container

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/02__image001.png)

We see that the **idp** resource has Container as its Type and its Source is **quay.io/keycloak/keycloak**, which is the fully qualified name of the official Keycloak Docker image.

If we click on its endpoint URL, we will see the page shown in Figure 2.2.

##### Figure 2.2 Keycloak admin console

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/02__image002.png)

On this page, we can click on the **Administration Console** option. This will take us to the login page for our admin account. By default, both the username and password are **admin**, as shown in Figure 2.3.

##### Figure 2.3 Keycloak admin login page

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/02__image003.png)

Once logged in, we can select the **WeatherApp** realm from the drop-down list in the top-left corner, as Figure 2.4 demonstrates.

##### Figure 2.4 Selecting Keycloak realm

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/02__image004.png)

If we then navigate the **Users** section, we will be able to see a user with the **test@example.com** username, as shown in Figure 2.5.

##### Figure 2.5 User management panel in Keycloak

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/02__image005.png)

This is the user we can use to log into our Blazor front-end app. The password for the user is **P@$$w0rd1**.

If we navigate back to the Aspire dashboard and click on the endpoint address of the **webfrontend** app, we will be redirected to the Keycloak login page. This is where we can use the above username and password to log in. Upon successful login, we will be redirected back to the Blazor UI page.

We are now familiar with how our authentication works. Let's now see the code that enables it.

## 2.4 Adding a Keycloak container to .NET Aspire host

Our implementation of the Keycloak integration mechanism is based on the GitHub lab created by Damian Edwards, which is available via the following address:

<https://github.com/dotnet-presentations/eshop-app-workshop/tree/main/labs/3-Add-Identity>

We start by putting a CS file with extension methods into the `Extensions` folder of the `AspireApp.AppHost` project. The file is called `KeycloakHostingExtensions.cs`. It contains the following internal class that represents an abstraction of a Keycloak container:

```cs
internal class KeycloakResource(string name) :
    ContainerResource(name),
    IResourceWithServiceDiscovery
{
    public string? ClientSecret { get; set; }
}
```

Please note that it inherits from the `ContainerResource` class, which is used as an abstraction for any Docker container resources. It also implements the `IResourceWithServiceDiscovery` interface, which forces it to use common methods used by Aspire-hosted services.

In the same file, we also have the `KeycloakHostingExtensions` class that contains various extension methods. The following method allows us to pass a service reference and the name of the environment variable that will contain the Keycloak client application secret:

```cs
public static IResourceBuilder<TResource>
    WithReference<TResource>(
        this IResourceBuilder<TResource> builder,
        IResourceBuilder<KeycloakResource> keycloakBuilder,
        string env)
    where TResource : IResourceWithEnvironment
{
    builder.WithReference(keycloakBuilder);
    builder.WithEnvironment(
        env, keycloakBuilder.Resource.ClientSecret);

    return builder;
}
```

We also have the extension method shown in Listing 2.1 that allows us to launch a Keycloak Docker container inside our app.

##### Listing 2.1 Adding a Keycloak container

```cs
public static IResourceBuilder<KeycloakResource>
    AddKeycloakContainer(
    this IDistributedApplicationBuilder builder,
    string name,
    int? port = null,
    string? tag = null)
{
    var keycloakContainer = new KeycloakResource(name) #A
    {
        ClientSecret = "some_secret"
    };

    var keycloak = builder
        .AddResource(keycloakContainer) #B
        .WithAnnotation(new ContainerImageAnnotation #C
        {
            Registry = "quay.io",
            Image = "keycloak/keycloak",
            Tag = tag ?? "latest"
         })
        .WithHttpEndpoint(port: port, #D
            targetPort: DefaultContainerPort)
        .WithEnvironment("KEYCLOAK_ADMIN", "admin") #E
        .WithEnvironment("KEYCLOAK_ADMIN_PASSWORD",
            "admin")
        .WithEnvironment("WEBAPP_CLIENT_SECRET",
            keycloakContainer.ClientSecret);

    if (builder.ExecutionContext.IsRunMode) #F
    {
        keycloak.WithArgs("start-dev");
    }
    else
    {
        keycloak.WithArgs("start");
    }

    return keycloak;
}
```

There's quite a lot to take in, so let's go through the code step-by-step.

First, we are creating a new instance of the `KeycloakResource` class we created earlier. Because this class has a property that stores the client's secret, this allows us to assign any arbitrary value to this property and pass it into both the client and the Keycloak configuration via environment variables.

Then, we register this instance via the `AddResource()` method. It's similar to the `AddProject()` method we use to register .NET projects as applications hosted by .NET Aspire, but this method is more generic. It allows us to register any type of resource as a hosted service.

For containers, we could use `AddContainer()` instead, but it gives us less control of the process. The `AddContainer()` method only accepts image name, registry name, and tag as parameters, while `AddResource()` allows us to pass any additional parameters that we want. In the above example, we were able to pass the client secret via a custom object.

The next method, `WithAnnotation()`, is used for specifying the details of the Docker image we want to build the container from. Please note that specifying a tag is optional. However, it's a good practice to use a specific version in the tag. Otherwise, the system will pull the latest version of the image with the latest tag. This version may contain some breaking changes that will make it incompatible with our application, and such an issue may not be easy to debug.

Then, we set some environment variable values. In particular, we set the username and password of the admin account and the secret of a specific client app. Finally, we pass some command-line arguments to the container launch command.

Our final extension method is shown in Listing 2.2.

##### Listing 2.2 Importing the Keycloak realms

```cs
public static IResourceBuilder<KeycloakResource>
    ImportRealms(this IResourceBuilder<KeycloakResource>
        builder,
    string source)
{
    builder
        .WithBindMount(source,
            "/opt/keycloak/data/import")
        .WithAnnotation(
            new CommandLineArgsCallbackAnnotation(
                args =>
        {
            args.Clear();
            if (builder.ApplicationBuilder
                .ExecutionContext.IsRunMode)
            {
                args.Add("start-dev");
            }
            else
            {
                args.Add("start");
            }
            args.Add("--import-realm");
        }));

    return builder;
}
```

This method allows us to bind-mount a specific folder to the **/opt/keycloak/data/** import folder inside the Docker container. This is the directory where Keycloak looks during the initial launch. If it contains JSON files with exported realm information, it will import those files and set up those realms. We also use it to demonstrate how bind mounts are set up in Aspire.

If you are new to Docker, a bind mount is a process of connecting a folder inside a Docker container to a folder in the host operating system.

Now, we can see where these extension methods are used by opening the `Program.cs` file in the same project. This is how we create our IdP container:

```cs
var idp = builder.AddKeycloakContainer(
    "idp", tag: "23.0")
    .ImportRealms("Keycloak")
    .WithExternalHttpEndpoints();
```

Please note that we have the `ImportRealms()` method pointing to the Keycloak folder. This folder contains the `import.json` file, which contains all the realm information. We don't need to go into details of how the content of this file is set up. However, what's useful to know is that some values are hardcoded, while other values are extracted from environment variables that we saw being referenced before.

This is how we pass the container reference to our API app:

```cs
var apiService = builder
    .AddProject<Projects.AspireApp_ApiService>(
        "apiservice")
    .WithReference(idp);
```

This is how we pass the container reference into our front-end app:

```cs
var webFrontend = builder
    .AddProject<Projects.AspireApp_Web>(
        "webfrontend")
    .WithExternalHttpEndpoints()
    .WithReference(apiService)
    .WithReference(idp,
        env:"Identity__ClientSecret");
```

Please note that we are using the version of the `WithReference()` method that uses the client secret, as we need to set up this client secret in the UI app for the implementation of the OIDC flow.

Finally, we need to pass the endpoint URLs of the web front-end app into the Keycloak container. Listing 2.3 shows what it looks like.

##### Listing 2.3 Passing Keycloak references in the Aspire host

```cs
if (builder.Environment.IsDevelopment()) #A
{
    var webAppHttp = webFrontend.GetEndpoint("http"); #B
    var webAppHttps = webFrontend.GetEndpoint("https"); #C

    idp.WithEnvironment("WEBAPP_HTTP", () =>
        $"{webAppHttp.Scheme}://{webAppHttp.Host}:{webAppHttp.Port}"); #D

    if (webAppHttps.Exists) #E
    {
        idp.WithEnvironment("WEBAPP_HTTP_CONTAINERHOST",
            webAppHttps); #F
        idp.WithEnvironment("WEBAPP_HTTPS", () =>
            $"{webAppHttps.Scheme}://{webAppHttps.Host}:{webAppHttps.Port}");
    }
    else
    {
        idp.WithEnvironment("WEBAPP_HTTP_CONTAINERHOST",
            webAppHttp);
    }
}
```

You may wonder why we only execute this code in the development environment. There is a good reason for it. Calling the `GetEndpoint()` method on a service instance to get its endpoint address always works in the development environment. However, in a deployed application, it only works after the host has already fully started and the service is already running. This means we would have a circular dependency here that's impossible to resolve:

* Keycloak needs to be launched before its client services are launched, as they won't be able to use the service discovery feature otherwise and won't be able to connect to it
* Keycloak container needs to know the endpoint addresses of its client services. Otherwise, the authentication mechanism will not work.

This can be easily solved. For example, instead of importing the realm upon the creation of the Keycloak container, the realm can be imported once all the client services are up. Nevertheless, the above way of passing endpoint references as environment variables upon the host launch is still valuable in the development environment, as it produces a ready-to-use Keycloak instance that will work with other hosted applications right away.

Also, this won't be as much of a problem in a real production environment because a production Keycloak instance won't be transient. Its data and configuration will remain even as the new application deployments happen. Therefore, it makes perfect sense to configure a production Keycloak realm in a completely separate step from the application deployment.

Now, let's see how authentication and authorization are configured on the client app. We can use the same principles we described in the previous chapter. However, there are several different ways of configuring authentication. This time, we will connect to the IdP endpoint via an `HttpClient` instance that relies on the .NET Aspire service discovery.

### 2.4.1 Configuring web front-end app

Keycloak realms become part of its URL. Therefore, if we want our OIDC-enabled applications to use well-known endpoints, we will need to first point at an appropriate realm in the address path.

To do so, we have the following helper method, which can be found in the `Extensions.cs` file inside the shared AspireApp.ServiceDefaults project:

```cs
public static Uri GetIdpAuthorityUri(
    this HttpClient httpClient)
{
    var idpBaseUri = httpClient.BaseAddress
        ?? throw new InvalidOperationException(
            $"HttpClient instance does not have a BaseAddress configured.");
    return new Uri(idpBaseUri, "realms/WeatherApp/");
}
```

Here, we are appending the **realms/WeatherApp/** path to the base URL that points to the Keycloak IdP. The realms part is a standard way to refer to the area containing different realms. **WeatherApp** is the name of our realm. Please note that it's case-sensitive.

We then register our `HttpClient` instance in the `Program.cs` file of the `AspireApp.Web` project:

```cs
builder.Services.AddHttpClient(
    Constants.OidcBackchannel,
    o => o.BaseAddress = new("http://idp"));
```

This will use the dependency injection (DI) mechanism to register the client. Other services within the application will be able to resolve this client and use it. Because we passed a reference to a service named **idp** into the API service, the **idp** path will allow us to resolve the endpoint address via the `HttpClient`.

Because we are using a DI-registered `HttpClient` instance, we will need to resolve it via an implementation of the `IHttpClientFactory`. One way of resolving it is to use an extension method for our `AuthenticationBuilder`. We can find this method in the `AuthExtensions.cs` file in the `AspireApp.Web` project. Listing 2.4 shows what it looks like.

##### Listing 2.4 Configuring OIDC authentication

```cs
public static void ConfigureWebAppOpenIdConnect(
    this AuthenticationBuilder authentication)
{
    // Named options
    authentication.Services
        .AddOptions<OpenIdConnectOptions>(
            OpenIdConnectDefaults.AuthenticationScheme)
        .Configure<
            IConfiguration,
            IHttpClientFactory,
            IHostEnvironment>(Configure);

    // Unnamed options
    authentication.Services.AddOptions<OpenIdConnectOptions>()
        .Configure<
            IConfiguration,
            IHttpClientFactory,
            IHostEnvironment>(Configure);

    static void Configure(
        OpenIdConnectOptions options,
        IConfiguration configuration,
        IHttpClientFactory httpClientFactory,
        IHostEnvironment hostEnvironment)
    {
        var backchannelHttpClient =
            httpClientFactory.CreateClient(
                Constants.OidcBackchannel);

        options.Backchannel = backchannelHttpClient;
        options.Authority =
            backchannelHttpClient
                .GetIdpAuthorityUri().ToString();
        options.ClientId = "webapp";
        options.ClientSecret =
            Environment
                .GetEnvironmentVariable(
                    "Identity__ClientSecret");
        options.ResponseType =
            OpenIdConnectResponseType.Code;
        options.SaveTokens = true;
        options.RequireHttpsMetadata =
            !hostEnvironment.IsDevelopment();
        options.MapInboundClaims = false;
    }
}
```

We register the `Configure()` method and map it to the authentication options. Inside this method, we resolve a named `HttpClient` instance we registered previously by invoking the `CreateClient()` method on the `IHttpClientFactory` instance. We then pass this client to the `Backchannel` property of the authentication options. We also extract the IdP Authority base address from this client and construct the IdP authority URL that we pass to the `Authority` property.

In this example, we are using a backchannel for communication with the Keycloak container. In the context of an HTTP client, a backchannel refers to a communication pathway used for secure, direct interactions between a client and a server that are not exposed to anything outside of this communication loop.

Unlike front-channel communication, where data is sent via the user's browser (e.g., through URL parameters, redirects, or cookies), backchannel communication occurs server-to-server or via a secure HTTP client. This approach is commonly used in authentication, API calls, and data synchronization processes. In this example, backchannel communication also allows us to use the endpoint address resolved from the service discovery rather than having to specify the exact address in the connection settings.

Because we are using a backchannel, our authority URL doesn't have to be the same as the publicly accessible address of the IdP. It can be the address that is used inside our internal network. This optimizes the usage of the network bandwidth and allows us to restrict public access to particular IdP endpoints.

The rest of the options are the standard configuration options that work with any type of IdP that relies on the OpenID Connect (OIDC) protocol, not just Keycloak. We will have a more detailed look into all of these in Chapter 8, which is dedicated to the security of both the .NET Aspire orchestrator and the applications hosted on it.

If we go back to the `Program.cs` file, this is how we invoke this extension method:

```cs
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme =
        CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme =
        OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie(
    CookieAuthenticationDefaults.AuthenticationScheme)
.AddOpenIdConnect()
.ConfigureWebAppOpenIdConnect();
```

Our OIDC setup is now complete. However, in our system, it's not only the web front-end app that requires authentication. The API endpoint is protected too. So, let's go ahead and ensure the API app has the right configuration.

### 2.4.2 Configuring API service

Our `AspireApp.ApiService` project also has the `AuthExtensions.cs` file with the extension method for authentication configuration. Because we are relying on a Bearer token authentication rather than OICD, our settings are slightly different. However, similar principles apply. Listing 2.5 shows what the main extension method looks like.

##### Listing 2.5 Configuring JWT authorization

```cs
public static void ConfigureApiJwt(
    this AuthenticationBuilder authentication)
{
    // Named options
    authentication.Services
        .AddOptions<JwtBearerOptions>(
           JwtBearerDefaults.AuthenticationScheme)
        .Configure<
            IConfiguration,
            IHttpClientFactory,
            IHostEnvironment>(Configure);

    // Unnamed options
    authentication.Services.AddOptions<JwtBearerOptions>()
        .Configure<
            IConfiguration,
            IHttpClientFactory,
            IHostEnvironment>(Configure);

    static void Configure(
        JwtBearerOptions options,
        IConfiguration configuration,
        IHttpClientFactory httpClientFactory,
        IHostEnvironment hostEnvironment)
    {
        var backchannelHttpClient =
            httpClientFactory.CreateClient(
                Constants.OidcBackchannel);

        options.Backchannel = backchannelHttpClient;
        options.Authority =
            backchannelHttpClient
                .GetIdpAuthorityUri().ToString();
        options.RequireHttpsMetadata =
            !hostEnvironment.IsDevelopment();
        options.MapInboundClaims = false;
        options.TokenValidationParameters =
            new TokenValidationParameters
            {
                ValidateAudience = false
            };
    }
}
```

As we can see, we are also using the `HttpClient` for the backchannel access of the IdP instance. We are still relying on the authority URL that contains the Keycloak realm information in the path.

This is how we invoke this extension method in the `Program.cs` file:

```cs
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme =
        JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme =
        JwtBearerDefaults.AuthenticationScheme;

})
.AddJwtBearer()
.ConfigureApiJwt();
```

Our Keyloak setup is now fully complete. But before we proceed further and talk about .NET Aspire integrations, let's briefly talk about other ways containerized services can be registered in .NET Aspire.

### 2.4.3 Other service types .NET Aspire can host

As well as hosting internal Docker containers, Aspire can connect to Docker containers hosted externally. This is the API we can use to add an external container reference to the Aspire host:

```cs
IDistributedApplicationBuilder
    .AddExternalContainer(
        "<resource name>",
        "<external container name or id>");
```

In this case, `IDistributedApplicationBuilder` is the type of builder variable in the `Program.cs` file of the Aspire host project. For more details, you can refer to a great article by Anthony Simmon available via the following address:

<https://anthonysimmon.com/referencing-external-docker-containers-dotnet-aspire-custom-resources>

Another way to host a service in .NET Aspire is to refer directly to an executable. This is the API for registering executables:

```cs
IDistributedApplicationBuilder
    .AddExecutable(
        "<resource name>",
        "<command>",
        "<working directory>",
        "<parameters>");
```

You now should have a fairly good understanding of how to work with a Keycloak Docker container in .NET Aspire. You should also now be equipped with an understanding of the general principles of how Docker containers are hosted, which you can apply to other containers. So now, we move on to an alternative way of hosting infrastructure components in .NET Aspire.

## 2.5 How .NET Aspire integration libraries differ from containers

As well as being able to orchestrate .NET projects, executables, and Docker containers, .NET Aspire can also orchestrate the so-called .NET Aspire integrations (also known as .NET Aspire components). These components are special libraries that add popular packages to our distributed application, which include the following:

* Databases (e.g., SQL Server, PostgreSQL, etc.)
* Message brokers (e.g., Kafka, Service bus, etc.)
* Distributed cache (e.g., Redis)

The integrations are mostly based on Docker containers. However, the libraries that enable them have a whole range of extension methods that make it much easier to host such components in .NET Aspire compared to working with Docker containers directly.

However, not all .NET Aspire integrations are based on Docker containers. For example, a .NET Aspire integration for a database provider, like SQL Server, may be configured to connect to a managed SQL Server instance that isn't hosted inside a container. In fact, it would be a terrible idea to host an SQL Server instance in a container, unless it is done purely for development or demonstration purposes. Containers are meant to be stateless, which makes them highly unsuitable for storing data. If anything happens to the server that hosts the container, the container will recover, but it will be reset to its original state, which means that you will lose all your data.

We will talk more about different modes of .NET Aspire integrations in the subsequent chapters. In this chapter, we will start with the basics. First, we will create a .NET Aspire starter project with the basic integration that's included in the project template. Then, we will create our own custom integration package so you can get familiar with how .NET Aspire integrations work under the hood.

The easiest way to start learning how .NET Aspire integrations work is to use the .**NET Aspire Starter Project** with the Redis output caching option.

This project uses Redis for output caching, which is a performance optimization technique used to store the dynamically generated output of a web page or a part of a web page so that it can be served more quickly on subsequent requests. This reduces the need to reprocess the same data and re-render the same content repeatedly, thereby improving the response time and reducing the load on the server.

By default, output caching is done in the memory of the application, which means that if the server restarts or if there are multiple instances of applications running behind a load balancer, output caching will no longer work. When the output is cached on Redis, on the other hand, it will persist even if the app server restarts and will be available to all instances of a distributed application.

For those who are new to Redis, it is an in-memory data structure store commonly used as a database, cache, and message broker. It is known for its high performance, flexibility, and rich set of features. While it stores data in memory, it is hosted separately from the apps that use it and has its own memory. This is why it acts as a distributed cache that many different apps can access.

## 2.6 Configuring .NET Aspire integrations on the host

An Aspire integration typically consists of two NuGet packages:

* A package that allows hosting an instance of the service on Aspire
* A client package that allows other apps hosted by Aspire to access the service

To install the Redis integration and host an instance of Redis on Aspire, we will need to reference the `Aspire.Hosting.Redis` package from the host project. In the example repo we previously referenced, the host project is called `AspireApp.AppHost`.

Once we have added the reference to the package, we will need to register it as a service. We are doing this in the `Program.cs` file of the `AspireApp.AppHost` project by executing the following code:

```cs
var cache = builder.AddRedis("cache");
```

Then, we need to add a reference to this service to the apps that we want to use it in. To do so in this example, we are passing the reference to this variable to the **webfrontend** service registration by passing it as a parameter into the `WithReference()` method. This is what the full registration of the **webfrontend** app looks like:

```cs
builder
    .AddProject<Projects.AspireApp_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WaitFor(cache)
    .WaitFor(apiService)
    .WithReference(cache)
    .WithReference(apiService);
```

Because the app registered under the name of **webfrontend** is a Blazor web application with an in-browser UI, this is exactly the kind of app where output caching is important.

Once we register the integration and pass its reference to a service, we can consume it from that service.

### 2.6.1 Connecting to an integration from a hosted service

Apps inside the host have their own NuGet libraries for connecting to specific components. To enable Redis output caching, we need to reference the `Aspire.StackExchange.Redis.OutputCaching` package, which is referenced in the `AspireApp.Web.csproj` file

Then, we register the output caching functionality in the `Program.cs` file in the `AspireApp.Web` project by invoking the following code:

```cs
builder.AddRedisOutputCache("cache");
```

Please note that the name that we refer to is the same name we registered the component under in the host app. Service discovery will be used to resolve its address.

With Redis caching enabled, the application will cache its output in Redis instead of the local in-memory cache.

### 2.6.2 Viewing integrations in the dashboard

If we launch our playground and wait for the applications to build, we will see the **cache** service listed on the dashboard, as shown in Figure 2.6.

##### Figure 2.6 Redis component shown on the .NET Aspire dashboard

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/02__image006.png)

This component is shown as a **Container**, just like a Docker container, if one is to be hosted by .NET Aspire. This is because this particular .NET Aspire integration is a Docker container, like most of the integrations are when run locally. This can also be seen in the **Source** tab, where the path starts with **docker.io**.

The setup steps we went through are similar to other integration types. However, what would be useful for you to know is how these integration libraries are structured internally. To do this, let's build our own integration.

## 2.7 Building a .NET Aspire integration library

In the previous chapter, we integrated our .NET Aspire setup with a Keycloak container for authentication and authorization. In modern apps that require authentication, it's typical for a user to receive an email upon registration. This serves two purposes:

1. Confirmation that the registration was successful, and the system now knows about the user
2. Verifying that the email belongs to the user by getting them to click on a confirmation link

Keycloak has this functionality too. Emails require a working SMTP server. One of the best ways to test this functionality is to have an SMTP server emulated in a local environment. So, the emails can be sent out, but nobody would accidentally receive them. They will all be visible only on a local development machine.

One of the best tools for this job is a MailDev Docker image, which can be found via the following address:

<https://hub.docker.com/r/maildev/maildev>

Let's wrap this image in a custom .NET Aspire component. Our starting point will be the following solution we used previously to build the Keycloak Docker container.

First, we will add a class library to the `AspireApp` solution and call it `AspireApp.MailDev.Hosting`. The way to do this on any operating system in any environment is to navigate to the solution folder and execute the following command from your favorite command line terminal:

```cs
dotnet new classlib -n AspireApp.MailDev.Hosting
```

Then, you can add this project to the solution by executing the following command:

```cs
dotnet sln AspireApp.sln add AspireApp.MailDev.Hosting/AspireApp.MailDev.Hosting.csproj
```

Now, let's populate it with the code necessary for turning it into a .NET Aspire integration.

### 2.7.1 Building an integration component

Any .NET Aspire integration package requires the `Aspire.Hosting` NuGet package. So let's add it to our newly created project by executing the following command in the CLI:

```cs
dotnet add AspireApp.MailDev.Hosting/AspireApp.MailDev.Hosting.csproj package Aspire.Hosting
```

Now, let's populate it with the necessary code. First, we will create the `MailDevResource.cs` file. We will populate it with the code shown in Listing 2.6.

##### Listing 2.6 MailDev container component

```cs
using Aspire.Hosting.ApplicationModel;

namespace AspireApp.MailDev.Hosting;

public sealed class MailDevResource(string name) :
    ContainerResource(name), IResourceWithConnectionString #A
{
    internal const string SmtpEndpointName = "smtp"; #B
    internal const string HttpEndpointName = "http"; #C

    private EndpointReference? _smtpReference;

    public EndpointReference SmtpEndpoint =>
        _smtpReference ??= new(this, SmtpEndpointName); #D

    public ReferenceExpression ConnectionStringExpression => #E
        ReferenceExpression.Create(
            $"smtp://{SmtpEndpoint.Property(EndpointProperty.Host)
                }:{SmtpEndpoint.Property(EndpointProperty.Port)}"
        );
}
```

Because this class extends the `ContainerResource` it can be used as a base for a Docker container. It also implements the `IResourceWithConnectionString`, which allows it to be connected to via a connection string. A connection string allows client apps to connect to an SMTP server so they can send emails via it.

We then go ahead and configure the connection string, the SMTP endpoint, and some other things we will use elsewhere, such as SMTP and HTTP endpoint names.

We will also add a `MailDevContainerImageTags.cs` file, which we will populate with the content outlined in Listing 2.7.

##### Listing 2.7 Tags for MailDev container

```cs
namespace AspireApp.MailDev.Hosting;

internal static class MailDevContainerImageTags
{
    internal const string Registry = "docker.io";

    internal const string Image = "maildev/maildev";

    internal const string Tag = "2.1.0";
}
```

This class stores constant fields containing the following information:

* The name of the registry that the image is downloaded from
* The name of the Docker image
* The exact version of the image

It is a good practice to specify the exact version of the image, so there is a one-to-one relationship between your integration component and the Docker image version it relies on. This is to ensure that your integration works consistently and doesn't suddenly start behaving differently, which may happen if we omit the version tag or specify `latest` as the version tag.

Finally, we will create a static `MailDevResourceBuilderExtensions` class. This class will contain the extension method that will allow this component to be hosted inside .NET Aspire. We will start by adding the method with the following signature:

```cs
public static IResourceBuilder<MailDevResource> AddMailDev(
    this IDistributedApplicationBuilder builder,
    string name,
    int? httpPort = null,
    int? smtpPort = null)
{
}
```

Next, we will create a Docker container resource by adding the following code:

```cs
MailDevResource resource = new(name);
```

Finally, we add a resource with all the Docker tags and endpoint configuration by adding this:

```cs
return builder.AddResource(resource)
              .WithImage(MailDevContainerImageTags.Image)
              .WithImageRegistry(MailDevContainerImageTags.Registry)
              .WithImageTag(MailDevContainerImageTags.Tag)
              .WithHttpEndpoint(
                  targetPort: 1080,
                  port: httpPort,
                  name: MailDevResource.HttpEndpointName)
              .WithEndpoint(
                  targetPort: 1025,
                  port: smtpPort,
                  name: MailDevResource.SmtpEndpointName);
```

We abstracted away the Docker container launch in this extension method. Now, we just need to invoke the `AddMailDev()` method from the Aspire Host startup.

### 2.7.2 Launching a custom integration from Aspire Host

Before we can launch the MailDev component from the Aspire Host, we need to reference the newly created class library from the `AspireApp.Host` project. However, it's a special type of project reference, so the easiest way to do it is to add it manually. To do so, add this XML element to your `AspireApp.Host.csproj` project file alongside other project references:

```cs
<ProjectReference
    Include="..\AspireApp.MailDev.Hosting\AspireApp.MailDev.Hosting.csproj"
    IsAspireProjectResource="false" />
```

The important part in this is the `IsAspireProjectResource` attribute, which is set to `false`. The significance of this attribute is that in the context of Aspire Host, any project is automatically treated as an app hosted as a .NET Aspire service. As a result, metadata is generated for it. But this is not what we need. However, we need to treat it as a standard class library. This attribute allows us to do it.

Now, we need to open the `Program.cs` file inside the `AspireApp.Host` project and add the following `using` statement at the beginning of it:

```cs
using AspireApp.MailDev.Hosting;
```

Finally, after we create the builder variable, we add the following line:

```cs
var maildev = builder.AddMailDev("maildev");
```

Now, if we launch the app, we should see the MailDev container running in our dashboard, as Figure 2.7 shows.

##### Figure 2.7 MailDev container running in the .NET Aspire dashboard

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/02__image007.png)

Now, if we click on the URL next to it, we will see our local email inbox along with the links to the additional documentation, as Figure 2.8 shows.

##### Figure 2.8 MailDev user interface

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/02__image008.png)

In this chapter, we looked at the common principles of hosting Aspire integrations. The example of an existing integration we looked at is a Redis component used for output caching, which is available in the Aspire started project. However, Aspire has many other integration types available.

In the next five chapters, we will talk about working with other integration types, such as databases and message brokers. We will start by covering the integrations that represent relational SQL databases.

## 2.8 Summary

* Docker containers are used to provide a consistent hosting environment for apps.
* They are typically used to host shared infrastructure components, such as IdPs for SSOs and databases.
* Docker containers can be added to the Aspire app host by using its native methods.
* Additional configuration can be implemented via extension methods.
* URLs resolved from various Aspire-hosted apps can be passed into Docker containers as environment variables.
* Aspire can also be configured to connect to externally hosted Docker containers.
* .NET Aspire integrations, also known as Aspire components, are special NuGet libraries that act as wrappers for Docker containers and references to managed resources.
* Aspire integrations are designed to be much easier to set up than raw Docker containers.
* A .NET Aspire integration would consist of a NuGet package referenced by the host project and a NuGet package referenced by the apps that connect to the container inside the integration.
* The .NET Aspire dashboard displays Aspire integrations as the types that they act as wrappers for, such as Docker containers.
* While there is a very extensive library of existing .NET Aspire integrations, custom ones can be created

