# 9 Deploying Aspire apps to production

### This chapter covers

* Scaling out individual services in .NET Aspire
* Generating .NET Aspire manifest for distributed application deployment.
* Deploying Aspire applications to Azure Container Apps.
* Using Aspire8 to deploy Aspire apps to a Kubernetes cluster on any cloud environment.

So far, we looked at how .NET Aspire apps can be orchestrated while being built and debugged on a development machine. However, eventually, we will need to deploy the app to production.

Aspire has some built-in mechanisms for doing this. We will look at them in this chapter. The code samples we will use are available via the following address:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireScaleoutAndDeployment/AspireApp/AspireApp.AppHost>

Before we jump into deploying Aspire apps, let us delve into some modifications of our .NET Aspire setup that would make it easier for us to manage the application once it's been deployed.

## 9.1 Pre-deployment modifications of Aspire-hosted systems

Why would we need to modify our system further before deploying it? Well, there may be multiple reasons to do so. For example, we may anticipate that, for certain types of services, we will always run multiple replicas. Perhaps, we are expected to deal with high user throughput, and a single replica just won't cut it. In .NET Aspire, this can be configured in the host, as we shall see shortly.

Another reason is that we may want to run local substitutes for cloud-hosted services that cannot be emulated locally. For example, while we may use Service Bus as our message broker in Azure, we may replace it with RabbitMQ or emulated Azure Queue Storage while the app is running locally. The .NET Aspire host can run different code paths for local and deployed versions of the application.

Something else that we may want to consider is database migrations. If we host a database, we may occasionally have to update its schema – the structure of its tables. This is especially relevant to SQL databases. .NET Aspire can be configured in such a way that every deployment automatically applies such changes without any downtime every time a new version of it is deployed.

The next modification we can make is to add new functionality to the dashboard. For example, when we use message brokers, our message queues may end up with way more messages than the application can handle. We can solve this problem by adding a custom command that can be executed from the .NET Aspire dashboard that will clear the queues in the message broker.

Let's now discuss each of these topics in more detail.

### 9.1.1 Running multiple instances of a service

In a distributed application, it is often expected to have the ability to scale specific services out by running multiple replicas of them. For example, a particular service may experience a high number of requests from users. To make sure that the service doesn't grind to a halt, these requests can be distributed among several replicas of the service. A special front-facing service called a load balancer will then decide which specific replica each request should go to.

In a .NET Aspire app, we can run multiple replicas of a service by invoking the `WithReplicas()` method while registering the service in the Host application. The number of replicas that we need is passed into the method as a parameter.

In the example below, we are configuring the host to run three replicas of the **webfrontend** service:

```cs
builder.AddProject<Projects.AspireApp_Web>("webfrontend")
   .WithExternalHttpEndpoints()
   .WithReference(cache)
   .WithReference(apiService)
   .WithReplicas(3);
```

If we then launch the application, we will see three separate instances of the service listed, as Figure 12.1 shows.

##### Figure 9.1 Hosting multiple services in Aspire

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/09__image001.png)

However, you may have noticed a strange thing about these instances. All of them have exactly the same endpoint URLs. So, how are they different instances if they share the same address and the same port?

Well, what we are seeing is load balancing in action. The addresses we see in the dashboard are just the front-facing addresses. The reason it's the same address is that it's the address of the load balancer, which then routes the request to a specific application instance.

If we open the logs for any of these service instances, we will be able to see the actual HTTP port the application instance is listening on, as Figure 9.2 shows.

##### Figure 9.2 Looking at the internal HTTP ports of individual instances

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/09__image002.png)

If we look at the logs for the other instances of the **webfrontend** service, we will see that each has its own unique address.

Now that we know how to scale out individual application instances, let's look at how to publish an Aspire app.

### 9.1.2 Running environment-specific services

Your .NET Aspire instance may have to interact with services that you won't be able to emulate locally. Therefore, in order to run and debug your application locally, you will have to find the closest substitute.

A good example of it is using Azure SQL Server. The service is Azure-specific. And, if you integrate it with .NET Aspire, it will be set up automatically for you once you deploy the application for the first time. It will be placed in the same resource group that your application is hosted in (as we shall see later). Therefore, if you intend to run you application in Azure, Azure SQL is the easiest way of setting up your SQL Server database.

The service is Azure-specific, so it cannot be emulated locally. However, its just a variant of SQL Server. The standard SQL Server libraries work with it. It uses teh same schema to store data. Therefore, we can substitute it locally with the standard containerized version of SQL Server and the behavior of the system will be almost identical, regardless of whether it's deployed in Azure or launched locally.

Here's how you do it. In your .NET Aspire host, you will need to reference the following NuGet packages:

* `Aspire.Hosting.SqlServer` for the standard SQL Server integration.
* `Aspire.Hosting.Azure.Sql` for Azure SQL integration.

Then, the code in your .NET Aspire host will look like this:

```cs
if (builder.ExecutionContext.IsRunMode)
{
    var sql = builder.AddSqlServer("sql")
        .WithLifetime(ContainerLifetime.Persistent);

    var sqldb = sql.AddDatabase("sqldb");

    var apiService = builder
        .AddProject<Projects.AspireApp_ApiService>(
            "apiservice")
        .WaitFor(sqldb)
        .WithReference(sqldb);

    builder.AddProject<Projects.AspireApp_Web>("webfrontend")
        .WithExternalHttpEndpoints()
        .WithReference(cache)
        .WithReference(apiService)
        .WaitFor(apiService)
        .WithReplicas(3);
}
else
{
    var sql = builder.AddAzureSqlServer("sql");
    var sqldb = sql.AddDatabase("sqldb");

    var apiService = builder
        .AddProject<Projects.AspireApp_ApiService>(
            "apiservice")
        .WaitFor(sqldb)
        .WithReference(sqldb);

    builder.AddProject<Projects.AspireApp_Web>("webfrontend")
        .WithExternalHttpEndpoints()
        .WithReference(cache)
        .WithReference(apiService)
        .WaitFor(apiService)
        .WithReplicas(3);
}
```

As we can see, we are checking whether the value of the `IsRunMode` property on the `ExecutionContext` property of the builder is set to true. If it is, it means that we are running our application locally; therefore, we are setting up a standard containerized version of SQL Server. Otherwise, we set up Azure SQL by invoking the `AddAzureSqlServer()` method on the builder.

We can also invert the logic by looking at the `IsPublishMode` property instead of `IsRunMode`. These two Boolean properties will have the opposite values.

Otherwise, all client libraries will remain the same. We won't have to modify the hosted services that connect to the SQL Server instance. The .NET Aspire service discovery and automatic connection string construction mechanism will still work.

### 9.1.3 Managing database migrations

If you use any databases with a rigid schema in your application, such as any SQL-based relational databases, you will need to put a reliable mechanism in place for updating such a schema in a reliable and safe way. .NET has a number of such mechanisms, and they all can be made compatible with .NET Aspire.

One of the popular schema update mechanisms is database migrations, which is built into Entity Framework. This is how it works:

1. When the database is first created, a snapshot of its schema, known as a migration, is taken and given a unique name and a timestamp.
2. When the application is deployed for the first time, the schema is applied as per this migration, and the database tracks the name of the migration that was applied.
3. Any modifications are made to the schema (e.g. new field is added to an entity model representing a table record).
4. The migration is taken of the new modifications.
5. The re-deployment process will only apply the new migration, as the previous one has already been applied and recorded.
6. Upon applying the new changes, the name of the new migration is recorded.

So, in a nutshell, we are keeping track of those database schema changes that were already applied, so any new changes are applied in the same order they were made.

In .NET Aspire, we can set up our system to apply migrations automatically every time a new version of the application is deployed. This is how it's done.

First, we will need to install the following NuGet package in the .NET project that represents the application which relies on the SQL database:

**Microsoft.EntityFrameworkCore.Design**

Then, we will need to generate our first migration. To do so, we will need to have the following:

1. Entity Framework CLI tools are installed in our environment.
2. Entity Framework's database context class exists.
3. At least one entity type is present.

Also, an important thing to know is that using migrations is incompatible with databases that were created by executing the `EnsureCreated()` method on the DB context. Such databases will lack a special table for storing the migration versions. Therefore, special manual modifications need to be made to such a database to make it updatable by using migrations.

Let's see how it all works. To install the tool globally on your development machine, you can execute the following CLI command in a terminal:

```sh
dotnet tool install --global dotnet-ef
```

Then, we will need to add our database context and at least one table. So, if we are building a weather service, like we had before, we can have the following entity representing a database table:

```cs
public class WeatherForecast
{
    [Key]
    public int Id { get; set; }

    public DateOnly Date { get; set; }
    public int TemperatureC { get; set; }
    public string? Summary { get; set; }

    [NotMapped]
    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
}
```

And our database context will look as follows:

```cs
public class WeatherDbContext : DbContext
{
    public WeatherDbContext(
        DbContextOptions<WeatherDbContext> options) : base(options)
    {
    }

    public DbSet<WeatherForecast> WeatherForecasts { get; set; }
}
```

Now, once we have these in place, we can open the folder that contains our .NET project with the startup code in a CLI terminal and execute the following command:

```sh
dotnet ef migrations add InitialCreate
```

Please note that in this example, `InitialCreate` is an arbitrary name we've given to our migration. While it's arbitrary, it should still sufficiently describe what the migration is doing. In our case, it's clear from the name that it's the very first migration that we added.

This command should create the Migrations folder inside the project. In this folder, you will find three files:

* `WeatherDbContextModelSnapshot.cs`, which represents the snapshot of the latest version of the database schema.
* `{timestamp}_InitialCreate.cs`, which represents the set of changes specific to the individual migration and has the same name suffix as the migration name we specified in the command.
* `{timestamp}_InitialCreate.Dsigner.cs`, which has a more detailed definition of the schema changes applied with the migration.

Let's now see how we can update the migration. Let's add the following property to our WeatherForecast class:

```cs
public string? Location { get; set; }
```

Now, we will execute the following CLI command to add this change as a migration:

```sh
dotnet ef migrations add AddWeatherForecastLocation
```

This will have updated the snapshot and will have added a new migration with the following code:

```cs
protected override void Up(MigrationBuilder migrationBuilder)
{
    migrationBuilder.AddColumn<string>(
        name: "Location",
        table: "WeatherForecasts",
        type: "nvarchar(max)",
        nullable: true);
}
```

So, our migrations are in place. The next step is to configure .NET Aspire to apply them automatically with every deployment. How do we do it?

Well, the easiest way to do it is via a background service attached to the application that uses the database. This solution isn't specific to .NET Aspire, but it works brilliantly with it.

Let's assume we have a background service called `DataSeederService`, which inherits from the `BackgroundService` base class. We can register this service in the startup code of our API application like this:

```cs
builder.Services.AddSingleton<DataSeederService>();
builder.Services.AddHostedService(sp => sp.GetRequiredService<DataSeederService>());
```

This will automatically launch the service in the background when the application starts, which also happens when the application is redeployed. The method inside this service that will be executed upon startup is `ExecuteAsync()`. In order for this method to execute database migrations, we just need to make sure that the method invokes the following code:

API application like this:

```cs
var strategy = context.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    await context.Database.MigrateAsync(cancellationToken);
});
```

In order to make this code executable, we just need to make sure that our database context class is injected into our service.

That's it. This is all you need to set up automated schema updates with .NET Aspire.

### 9.1.4 Modifying the dashboard

Sometimes you need to add new functionality to the .NET Aspire dashboard. There are many use cases for custom functionality. One of them is resetting the Redis cache. For example, your distributed locks may be blocking some critical part of your application, or your cache needs to be invalidated, as the data in the application has changed. Let's see how we can do it. While what we look at will be specific to this task, the principles for adding any custom functionality will be the same.

First, we will need to add a static class to our .NET Aspire host project. Let's call it `RedisResourceBuilderExtensions`. Next, we will add the following private method to this class:

```cs
private static async Task<ExecuteCommandResult> RunAsync(
    IResourceBuilder<RedisResource> builder)
{
    var connStr = await builder.Resource.GetConnectionStringAsync()
        ?? throw new InvalidOperationException(
            "Could not resolve Redis connection string.");

    await using var mux = await ConnectionMultiplexer.ConnectAsync(connStr);
    var db = mux.GetDatabase();

    // Clear everything across all DBs. Prefer FLUSHDB if you only want the current DB.
    await db.ExecuteAsync("FLUSHALL");

    return CommandResults.Success();
}
```

This method will verify the current Redis connection and, if an active connection is found, it will clear all data across all Redis databases by executing the `FLUSHALL` command.

Next, we will need to add the following extension method that will allow us to bind the command to the dashboard and configure how it's displayed in the menu:

```cs
public static IResourceBuilder<RedisResource> WithClearCacheCommand(
    this IResourceBuilder<RedisResource> builder)
{
    var options = new CommandOptions
    {
        IconName = "Broom",
        IconVariant = IconVariant.Filled,
        UpdateState = ctx =>
            ctx.ResourceSnapshot.HealthStatus == HealthStatus.Healthy
                ? ResourceCommandState.Enabled
                : ResourceCommandState.Disabled
    };

    builder.WithCommand(
        name: "clear-cache",
        displayName: "Clear cache",
        executeCommand: _ => RunAsync(builder),
        commandOptions: options);

    return builder;
}
```

The `CommandOptions` instance configures what icon is displayed next to the command in the menu and whether or not the command is enabled. In this example, we use the `Broom` icon. The `WithCommand()` invocation adds the title to the command and binds it with the actual command code we added earlier and the command options.

To enable this command, we need to execute the extension method while we are configuring the Redis cache resource in the .NET Aspire startup code:

```sh
var cache = builder.AddRedis("cache")
    .WithClearCacheCommand();
```

Now, if we launch the application and wait for the dashboard to load, we will be able to expand the menu next to the cache resource and see our command there, as Figure 9.3 demonstrates.

##### Figure 9.3 Accessing a custom command from the .NET Aspire dashboard

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/09__image003.png)

This concludes a brief overview of pre-deployment modifications we can make to a .NET Aspire setup. Now, it's time to see how it's deployed.

## 9.2 Preparing .NET Aspire for deployment

.NET Aspire applications use the so-called manifest files that represent the first step to publishing the applications. These files describe the application and all its services in JSON format. To generate such a file, we will need to run the following command in the terminal while we are in the folder of the Aspire Host project:

```sh
dotnet run --publisher manifest --output-path manifest.json
```

This should generate the file called `manifest.json` inside the same folder (or a file with a different name if we specify a different value for the `--output-path` option). Let's look at its structure.

It begins with the outer `schema` element that looks like this:

```sh
"$schema": "https://json.schemastore.org/aspire-8.0.json",
```

Since our JSON needs to adhere to a specific structure, this element ensures this structure.

Next, we have the `resources` element, which contains all the individual services our application consists of. For example, this is how it describes the resource called `cache`, which in our example application is represented by a Redis component:

```json
"cache": {
  "type": "container.v0",
  "connectionString": "{cache.bindings.tcp.host}:{cache.bindings.tcp.port}",
  "image": "docker.io/library/redis:7.4",
  "bindings": {
    "tcp": {
      "scheme": "tcp",
      "protocol": "tcp",
      "transport": "tcp",
      "targetPort": 6379
    }
  }
}
```

Please note how this definition points to a Docker image for the source of the service. Please also note that the type of the service is `container.v0`, which is used by the Aspire manifest to represent a service running as a Docker container.

Then, we have the service called **apiservice**. Please note how this definition points to the `AspireApp.ApiService` project of our application. Please also note that the type is now `project.v0`.

```json
"apiservice": {
  "type": "project.v0",
  "path": "AspireApp.ApiService/AspireApp.ApiService.csproj",
  "env": {
    "OTEL_DOTNET_EXPERIMENTAL_OTLP_EMIT_EXCEPTION_LOG_ATTRIBUTES": "true",
    "OTEL_DOTNET_EXPERIMENTAL_OTLP_EMIT_EVENT_LOG_ATTRIBUTES": "true",
    "OTEL_DOTNET_EXPERIMENTAL_OTLP_RETRY": "in_memory",
    "ASPNETCORE_FORWARDEDHEADERS_ENABLED": "true",
    "HTTP_PORTS": "{apiservice.bindings.http.targetPort}"
  },
  "bindings": {
    "http": {
      "scheme": "http",
      "protocol": "tcp",
      "transport": "http"
    },
    "https": {
      "scheme": "https",
      "protocol": "tcp",
      "transport": "http"
    }
  }
},
```

Finally, we have the description of the **webfrontend** service:

```json
"webfrontend": {
  "type": "project.v0",
  "path": "AspireApp.Web/AspireApp.Web.csproj",
  "env": {
    "OTEL_DOTNET_EXPERIMENTAL_OTLP_EMIT_EXCEPTION_LOG_ATTRIBUTES": "true",
    "OTEL_DOTNET_EXPERIMENTAL_OTLP_EMIT_EVENT_LOG_ATTRIBUTES": "true",
    "OTEL_DOTNET_EXPERIMENTAL_OTLP_RETRY": "in_memory",
    "ASPNETCORE_FORWARDEDHEADERS_ENABLED": "true",
    "HTTP_PORTS": "{webfrontend.bindings.http.targetPort}",
    "ConnectionStrings__cache": "{cache.connectionString}",
    "services__apiservice__http__0": "{apiservice.bindings.http.url}",
    "services__apiservice__https__0": "{apiservice.bindings.https.url}"
  },
  "bindings": {
    "http": {
    "scheme": "http",
    "protocol": "tcp",
    "transport": "http",
    "external": true
  },
  "https": {
    "scheme": "https",
    "protocol": "tcp",
    "transport": "http",
    "external": true
  }
}
```

Let's now see how this manifest can be used for deploying the app.

## 9.3 Deploying to Azure Container Apps

Although .NET Aspire is designed as a cloud-agnostic system, at the time of writing, the Aspire manifest on its own can be used only for deploying the services into Azure Container Apps. There are ways to deploy it to other types of environments and on different cloud providers, but we will cover this later.

For the time being, let's talk about Azure Container App deployments. To do such a deployment, you will need to install a tool called Azure Developer CLI. This tool can be downloaded and installed via the following link:

<https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/install-azd>

Otherwise, this is what you need to do to install it. If you are a Windows user, execute the following command:

```sh
winget install microsoft.azd
```

If you use Linux for development, it can be installed by executing the following command:

```sh
curl -fsSL https://aka.ms/install-azd.sh | bash
```

To install it on a Mac machine, execute the following command:

```sh
brew tap azure/azd && brew install azd
```

Once we have downloaded it and installed it by following the instructions, we can use it to deploy our app.

### 9.3.1 Using the Azure Developer CLI

The first thing we need to do before we can deploy our application is run the following terminal command inside the Aspire Host project folder:

```sh
azd init
```

This will create some additional files we will need for deployment to the Azure Container App. We can follow the on-screen instructions. However, setting the default options should be sufficient.

As long as we have our Azure Container App instance configured, we can then execute the following command:

```sh
azd up
```

Once again, we can follow the prompt and get the application deployed to the correct Container App instance.

If you prefer not to use the command line, there's a way to deploy the Aspire app to an Azure Container App resource via Visual Studio. You will still need the Azure Developer CLI installed, but now you can do the deployment via a graphical user interface.

### 9.3.2 Deploying From Visual Studio

To deploy the app from Visual Studio, you can right-click on the App Host project in Visual Studio and select the **Publish** option, as Figure 9.4 shows.

##### Figure 9.4 Publishing Aspire apps from Visual Studio

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/09__image004.png)

Then, the Azure Container App option should appear, as Figure 9.5 shows.

##### Figure 9.5 Selecting Azure Container App as a deployment target

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/09__image005.png)

We can then follow the instructions on the screen by selecting the right Azure subscription, the right Container App instance, and so on. The instructions on the screen should be very straightforward to navigate.

### 9.3.3 Obtaining the deployment files

By default, .NET Aspire applies all deployment files in memory. However, if you want to see what these files are, you can execute the following command:

```sh
azd infra generate
```

You can also use `azd infra gen` as an alias. This command will generate a folder called infra where all deployment scripts are placed. There are multiple ways of deploying services to Azure. The AZD CLI utility uses Bicep files, which you will be able to examine in the `infra` folder.

This concludes the overview of deploying .NET Aspire by using the default tools. However, as we covered earlier, the Azure Container App is not our only option for deploying .NET Aspire apps. We just need to convert our Aspire manifest into alternative Infrastructure as Code (IaC) formats. Let's look at an example of how to deploy Aspire apps via Terraform.

### 9.3.4 Converting Aspire manifest to Terraform

Terraform is an alternative to Bicep. However, unlike Bicep, it's not Azure-specific. It can be used for deploying services in any cloud, including Google Cloud and AWS.

Converting Bicep to Terraform is fairly straightforward. There are several tools that can do it. For example, Microsoft Copilot has been trained to handle such a task pretty well. However, it's also possible to convert a raw .NET Aspire manifest file directly into Terraform without even having to produce the Bicep files in the first place!

A tool called `Aspire.Terraform` can do it. However, before you use this tool, there is a caveat. It's not officially supported by Microsoft; therefore, it may have some functionality missing or produce unpredictable results. Therefore, if you ever need to use this tool, make sure you verify the outputs.

To install this tool, execute the following command in CLI:

```sh
dotnet tool install --global Aspire.Terraform
```

Then, go to your .NET Aspire host project folder and execute the following command to scaffold the necessary folders and initial files:

```sh
aspire-tf init
```

Finally, to generate the Terraform files based on the current .NET Aspire manifest, execute this command:

```sh
aspire-tf generate
```

Now, your Terraform scripts should be ready for deployment. Of course, Terraform is not the only IaC technology we can use to deploy our .NET Aspire apps. We can deploy it to a Kubernetes cluster, too. Let's see how it's done.

## 9.4 Converting .NET Aspire manifest to Kubernetes

In case you are new to Kubernetes, it is an open-source platform for automating the deployment, scaling, and management of containerized applications. It groups containers into logical units, called **pods**, and provides tools to manage their lifecycle across a cluster of machines. Key features include:

* **Scaling:** it automatically adjusts the number of running containers based on demand.
* **Load balancing:** it distributes traffic across containers to ensure high availability.
* **Self-healing:** it restarts failed containers and replaces unresponsive ones.
* **Service discovery:** it provides DNS and IP management for locating services within the cluster.
* **Declarative configuration:** it uses YAML/JSON files to define desired states, which Kubernetes continuously works to maintain.

It's widely used for building and managing modern, cloud-native applications.

To deploy our .NET Aspire application to a Kubernetes cluster, we need to convert our Aspire manifests into a format that Kubernetes can understand. To do so, we can use the tool called **Aspir8**.

### 9.4.1 Using Aspir8

Aspir8 is an open-source tool designed to streamline the deployment of .NET Aspire applications to Kubernetes clusters. It automates the generation of Kubernetes deployment YAML files based on a .NET Aspire App Host manifest.

The tool can be installed via the following CLI command:

```sh
dotnet tool install --global aspirate
```

Once installed, we can use the tool by executing the following command inside the Aspire App Host project folder. We can leave all default options selected.

```sh
aspirate init
```

This should create the `aspirate.json` file. If we selected the default options, this is what its content should look like:

```sh
{
 "TemplatePath": null,
 "ContainerSettings": {
   "Registry": null,
   "RepositoryPrefix": null,
   "Tags": [
     "latest"
   ],
   "Builder": "docker"
 }
}
```

Now, to do the conversion between the Aspire manifest and Kubernetes deployment files, we will need to execute the following command:

```sh
aspirate generate
```

This should create the **aspirate-output** folder. The folder will contain a hierarchy of folders filled with YAML and JSON files. The top-level folder should contain the following files:

* `dashboard.yaml`, which contains the configuration for the Aspire dashboard.
* `kustomization.yaml`, which describes the hierarchy of the entire setup by pointing to the `dashboard.yaml` and all the subfolders inside the folder.

The folder also contains subfolders, each named after an individual service hosted by our Aspire app. In our case, it's **apiservice**, **cache**, and **webfrontend**.

Each of these folders has some additional YAML files. These files describe the service in such a way that Kubernetes can understand it.

Now, we need to use these files to deploy the services to a Kubernetes cluster.

### 9.4.2 Deploying to a Kubernetes cluster

To deploy resources to a Kubernetes cluster, we will need a tool called Kubectl. Kubectl is the CLI tool used to interact with Kubernetes clusters. It allows users to manage Kubernetes resources, deploy applications, inspect and troubleshoot issues, and perform cluster maintenance tasks.

Detailed instructions on how to install Kubectl on any supported operating system can be found via the following link:

<https://pwittrock.github.io/docs/tasks/tools/install-kubectl/>

Once installed, we can configure it to connect to a specific Kubernetes cluster. The exact command and its parameters will differ depending on what kind of Kubernetes cluster we want to connect to.

If we want to connect to a Kubernetes cluster hosted in Azure, we can use the following command (assuming we have the AZ CLI tool installed):

```sh
az aks get-credentials --resource-group <resource-group> --name <cluster-name>
```

If our Kubernetes cluster is hosted by Amazon Web Services (AWS), we will need to install the AWS CLI tool, and the command will adhere to the following format:

```sh
aws eks update-kubeconfig --region <region> --name <cluster-name>
```

For Google Cloud, we would use the GCLOUD CLI tool, and the command will look as follows:

```sh
gcloud container clusters get-credentials <cluster-name> --region <region>
```

To verify that the connection was made successfully, we can execute the following command to get the connection information:

```sh
kubectl config get-contexts
```

Then, the following command will give us more information about the specific Kubernetes nodes, which are typically virtual machines (although they can be real hardware machines):

```sh
kubectl get nodes
```

Once we have configured our Kubectl instance to connect to a Kubernetes cluster and the verification commands have been executed with no errors, we can deploy the Aspire resources. All we need to do is point our Kubectl tool to the appropriate YAML files and execute the `apply` command.

If we are in the root of the **aspirate-output** folder, we can execute the following command to deploy the entire setup to a Kubernetes cluster:

```sh
kubectl apply -k .
```

The `kustomization.yaml` file in the folder should help the Kubectl tool figure out the hierarchy of our distributed app, so we don't need to execute any other commands. This single command should be sufficient to deploy the entire distributed app.

This chapter concludes this part of the book where we have described the technical details of .NET Aspire and its associated libraries. In the next three chapters, we will talk about how .NET Aspire can be used to build the types of distributed applications we all see in the real world. We will start by building a system that can track the live location of a delivery driver on a map.

## 9.5 Summary

* .NET Aspire has the ability to scale individual services out by running multiple instances of them.
* You can have separate logic for the local .NET Aspire instance and the deployed application.
* The .NET Aspire dashboard can be extended with additional custom commands.
* When hosting multiple instances of a service in Aspire, the load balancing is handled automatically.
* .NET Aspire can be integrated with a variety of other tools to be deployed on various cloud environments, such as the Azure Developer CLI.
* JSON files known as .NET Aspire manifests provide descriptions of all individual services hosted by Aspire.
* Aspire can be deployed in Azure Container Apps via the Azure Developer CLI.
* If we want to deploy it to a Kubernetes cluster in a cloud-agnostic fashion, we can convert Aspire manifests into YAML files that Kubernetes can understand by using a tool called Aspire8.

