# 1 Getting Started with .NET Aspire

### This chapter covers

* Overview of .NET Aspire
* Distributed applications and the challenges they face
* The concept of an orchestrator inside distributed applications
* The structure of the Aspire Host project
* Using service discovery in Aspire

In November 2023, the .NET community was taken by surprise. This is when .NET 8 was released along with C# 12. While these updates were completely expected, a thing that got released alongside them was completely unexpected. This thing was .NET Aspire. There were no announcements of it before its initial release. It was developed in total secrecy. However, once it was released, it had a huge impact on the .NET development community. Every .NET influencer and blogger started talking about it, and many businesses started adopting it.

The reason behind such a huge success was that Aspire provided an elegant solution to a problem that plagued software engineers for many years. It provided an easy way to develop and debug distributed applications locally.

Traditionally, building distributed applications was very hard. Developers had to launch different processes, emulate various services, and disable some parts of the application to make it even possible to run on a development machine. Aspire changed all of it. The whole distributed application can now be launched locally in a single process, and all of its services can be easily debugged. Just like Docker before it, Aspire enabled applications to run in a development environment the same way they can be run in production.

The goal of this book is to teach you how .NET Aspire works and how you can use it for building and deploying distributed applications of any complexity level. While it doesn't cover all possible things you can do with Aspire (as there are way too many of these things to cover in a single book), it does explain all of the fundamental principles that will allow you to become a competent user.

This chapter will provide a high-level overview of what .NET Aspire is. If you are new to the domain of distributed applications that .NET Aspire operates in, you will also learn, at a high level, how distributed applications operate in general.

Once you are familiar with how distributed applications work, you will learn how .NET Aspire fits into the picture. We will talk about what .NET Aspire is and how it makes the development of distributed applications way easier than any other tool.

## 1.1 Introduction to distributed systems

.NET Aspire is a type of orchestrator. Therefore, before we can start learning it, we will need to understand, at least at a high level, what orchestration is. Since orchestration is done in the context of distributed applications, let's start by learning what this term means.

A distributed application is a collection of autonomous services, each running in its own process and communicating with lightweight mechanisms, often HTTP APIs. These services are built around business capabilities and are independently deployable by separate teams. Each service within the distributed system is responsible for a specific aspect of the application's functionality and can be developed, deployed, and scaled independently. Figure 1.1 demonstrates the structure of a distributed system.

##### Figure 1.1 Example of a distributed application

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image001.png)

In this example, the request into the system is initiated via a Representation State Transfer (REST) API, which is a commonly used type of communication mechanism that allows external clients, such as mobile apps, web pages, etc. to communicate with services hosted on a server. Then, this request triggers a payment process. The payment process is done by separate services, each responsible for an individual action. There is a separate service that performs invoice collection. A separate service adjusts the product stock. Yet another service clears the payment. So, while each service is encapsulated in its own piece of software, they all act together as a whole.

While technically, each service in a distributed application is a separate application, it's meaningless on its own. It only serves its purpose as a part of a larger system. In a way, the system is a single application distributed across many components.

This is opposite to the so-called "monolithic" application, which is a single application that contains all the business logic. Such an application may still consist of many separate modules and libraries, but these would still work together as a single executable. A monolithic application with modularized inner logic is known as a "modular monolith". The structure of a modular monolith is displayed in Figure 1.2.

##### Figure 1.2 Modular monolith structure

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image002.png)

### 1.1.1 Advantages of using distributed systems

Here are the main benefits of using a distributed application consisting of many separate services:

* **Scalability:** Separate services can be scaled separately based on their specific needs. This means you can allocate resources precisely where they are needed, optimizing performance and cost-efficiency.
* **Flexibility and agility:** Teams can work on different services simultaneously, enabling faster development cycles. Since each service is independent, updates and changes can be made without affecting the entire system. This agility is crucial for organizations that need to respond quickly to market changes.
* **Technology diversity:** Different services within a distributed architecture can use different technologies, such as different programming languages, different frameworks, and so on. Communication interfaces between different services are abstract and completely technology-agnostic. This means we can choose the best tools for each specific task, rather than being limited to a single technology stack for the entire application.
* **Resilience and fault isolation:** If one service fails, it doesn't necessarily bring down the entire system. Other services can continue to function, and the impact is contained. This fault isolation makes the system more resilient.
* **Easier maintenance:** Since each service is relatively small and focused, it's easier to understand, maintain, and debug. Developers can work on one service without needing to understand the entire application, which can simplify onboarding new team members. Although with .NET Aspire, as you will shortly learn, the entire system can be debugged relatively easily too.
* **Scalable development:** Because distributed applications consist of multiple services, multiple teams can work on different services simultaneously. This can significantly speed up development time, as teams can operate independently with well-defined interfaces between services.
* **Improved deployment and continuous delivery:** With smaller, independent services, it's easier to deploy changes. Teams can adopt continuous delivery practices, releasing updates to one service without affecting others.

### 1.1.2 Disadvantages of using distributed systems

Distributed architecture has its disadvantages as well, which make it unsuitable in certain scenarios. Here are the main disadvantages:

* **Complexity:** Managing a large number of separate services can introduce complexity, especially when considering inter-service communication, data consistency, and orchestration.
* **Increased operational overhead:** Each service requires its own deployment, monitoring, and scaling. This can lead to increased operational complexity compared to a monolithic architecture.
* **Distributed systems challenges:** Separate services rely heavily on network communication, which introduces latency and the possibility of network failures. Dealing with these issues, such as ensuring data consistency across services, can be challenging.
* **Testing complexity:** Testing distributed systems can be more complex than testing a monolithic application. End-to-end testing requires coordinating tests across multiple services and ensuring each service behaves as expected in different scenarios.
* **Potential performance overhead:** The overhead of network communication between separate services can impact performance, especially if services are not designed efficiently or if there is excessive data transfer between services.
* **Security:** With multiple services interacting over networks, there are more potential points of vulnerability. Proper security measures must be implemented at each service level and in communication channels.
* **Initial development effort:** Breaking down an application into microservices requires careful planning and design. There is an initial overhead in developing the necessary infrastructure and defining service boundaries.

However, despite these disadvantages, .NET Aspire helps to significantly mitigate many of these challenges, particularly during development and deployment. This is precisely why it became so popular among the .NET community.

You should now have a sufficient conceptual understanding of what distributed systems are. Let's now go through the fundamentals of orchestration.

## 1.2 Overview of orchestration

Orchestration in the context of distributed applications refers to the management and coordination of individual services or components within a larger system. When building a distributed system composed of multiple services, containers, or other components, orchestration becomes crucial for ensuring that these elements work together seamlessly to achieve the desired outcome. Orchestration involves tasks such as deployment, scaling, health monitoring, and resource allocation across the distributed environment.

Figure 1.3 shows how the process of orchestration works.

##### Figure 1.3 Orchestrated system

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image003.png)

### 1.2.1 Key aspects of orchestration

Here are some key components of orchestration:

* **Deployment:** Orchestration systems handle the deployment of individual services or components across the distributed infrastructure. This includes starting, stopping, and updating services as needed. Orchestration automates many tasks related to managing distributed systems, reducing the need for manual intervention and improving operational efficiency.
* **Scaling:** As the demand on the system changes, orchestration tools can automatically scale services up or down based on predefined rules or metrics. This ensures that the system can handle varying loads efficiently. With automated scaling, orchestration platforms can quickly respond to changes in demand, ensuring that the system can handle varying workloads effectively.
* **Load balancing:** Orchestration can manage the distribution of incoming requests or traffic across multiple instances of a service. Load balancing helps optimize resource utilization and ensures high availability and responsiveness.
* **Health monitoring and self-healing:** Orchestration systems continuously monitor the health and status of services. If a service fails or becomes unresponsive, the orchestration tool can automatically restart it or redirect traffic to healthy instances, improving system reliability.
* **Configuration management:** Orchestration tools often provide mechanisms for managing configuration settings across the distributed system. This includes handling environment variables, secret management, and other configuration parameters.
* **Resource allocation:** Efficient resource allocation is critical in distributed environments. Orchestration platforms can manage the allocation of CPU, memory, storage, and other resources to ensure optimal performance and cost-effectiveness.

We will cover most of these aspects in this book. Now, let's briefly talk about what .NET Aspire is and what benefits it provides to the developers of distributed applications..

## 1.3 How .NET Aspire changes the game

.NET Aspire is a cloud-native application stack designed to simplify the development of modern distributed systems with .NET. While it's primarily tailored to developing cloud applications, it can be used to develop any applications hosted on the web that have at least one external component. For example, even a simple monolithic application will probably have some sort of a database connection and may be connected to a message broker. .NET Aspire allows for easy integration of these services inside a development environment. The principles we will talk about in this book will be equally applicable to distributed applications hosted in Aspire .NET Aspire and monolithic applications that rely on external components, such as databases and message brokers.

What makes .NET Aspire stand out is that it provides a streamlined experience for building, running, and monitoring applications that consist of multiple interconnected services. The Stack focuses on reducing complexity by offering a set of preconfigured components and tools that work seamlessly together, making it easier for developers to manage the entire application lifecycle. As well as making all the services of the distributed application talk to each other in the shared debugger process, it allows those services to be easily integrated with necessary infrastructure components, such as databases, message brokers, and so on. Figure 1.4 demonstrates this.

##### Figure 1.4 Hosting code and infrastructure components in the same Aspire process

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image004.png)

One of the standout features of .NET Aspire is its ability to simplify microservice orchestration. Traditionally, running and coordinating multiple services requires a significant amount of boilerplate code and configuration. Aspire addresses this challenge by introducing an intuitive application model that allows developers to define services and their dependencies declaratively. This approach not only minimizes repetitive code but also enhances the clarity and maintainability of the system's architecture.

Another advantage of .NET Aspire lies in its built-in support for observability. As applications grow in complexity, monitoring their behavior and diagnosing issues become increasingly critical. Aspire integrates with tools like OpenTelemetry to provide comprehensive tracing, logging, and metrics capabilities out of the box. Developers can track requests as they traverse multiple services, quickly identify performance bottlenecks, and maintain the overall health of their applications without the need for extensive manual instrumentation.

In addition to simplifying orchestration and observability, .NET Aspire is inherently cloud-ready. Applications built with this framework can be effortlessly deployed to cloud platforms such as Microsoft Azure. Amazon Web Services, or any other cloud host. The configuration system is designed to adapt to cloud environments, reducing the friction often associated with transitioning from local development to production deployment.

All of the above points result in a substantial gain in developers' productivity and improvement of the development experience. .NET Aspire helps teams stay focused on solving business problems rather than wrestling with infrastructure concerns.

## 1.4 Getting started with the Aspire Starter Project

Let's assume we created a new project based on the **Aspire Starter Project** template and called it `AspireApp`. The screenshot in Figure 1.5 shows what we would end up with.

##### Figure 1.5 The structure of the Aspire solution

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image005.png)

A complete example of the project we'll walk through can be found via the following link:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProject/AspireApp>

This setup consists of the following applications:

* *AspireApp.Web*, which is a Blazor web application with a user interface that pulls data from an external REST API endpoint.
* *AspireApp.ApiService*, which is the REST API application from which the Blazor application pulls data.
* *AspireApp.AppHost*, which is the Aspire orchestrator that coordinates the other two applications.

There is also a class library called `AspireApp.ServiceDefaults,` which provides some shared functionality to the applications that .NET Aspire orchestrates.

Next, let's have a look at how orchestration happens.

## 1.5 Orchestrating with .NET Aspire

To launch the distributed application hosted in Aspire, we will need to launch the host application, which is called. `AspireApp.AppHost` in our example. The host application will launch all other applications. If we launch it and wait for all the services to build, we will be able to see a dashboard that looks like Figure 1.6.

##### Figure 1.6 Aspire dashboard

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image006.png)

If we were to run it under an HTTP profile rather than HTTPS, we would see only one endpoint for each service rather than two. However, this scenario is only applicable to a local development environment.

This dashboard shows us what services we are running as part of an orchestrated distributed application. The dashboard contains the following information for each of the services:

* Service type
* Unique name used in the context of the Aspire environment
* The state tells us whether the service is running or not
* Source, which points us to the project that represents the service
* The service endpoint (if the service has one)
* Service logs
* Details of the service

We know that the above applications are running. Firstly, this is what the value under the **State** column on the dashboard tells us. Secondly, if we open the logs for either application by clicking on the **Console** tab, we should expect it to look similar to the screenshot in Figure 1.7.

##### Figure 1.7 Aspire console log

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image007.png)

If we go back to the **Resources** tab, we will be able to click on the endpoint URLs of any of the applications, and it will take us to the address associated with the endpoint. So, let's click on the endpoint of the **webfrontend** one, as shown in Figure 1.8.

##### Figure 1.8 Aspire Resources webfrontend link

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image008.png)

This should open a Blazor UI application, where we can navigate to the **Weather** tab. This tab contains data that the Blazor application retrieved from the API. It should look similar to Figure 1.9, although the exact values might vary.

##### Figure 1.9 Blazor app hosted in Aspire

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/01__image009.png)

So, this is how we can get UI and API to work together. Aspire allows us to see both of these applications and navigate to their corresponding addresses. But it's more than that. Let's quickly summarize the benefits of Aspire before having a deep dive into its project structure.

Next, let's have a look under the hood of .NET Aspire to see how it's doing the orchestration.

## 1.6 Setting Up .NET Aspire Orchestrator

.NET Aspire is a complex system with a lot to unpack. We will start with the basics. First, we will cover the fundamental dependencies that make .NET Aspire work. Then, we will move on to registering applications by the orchestrator.

### 1.6.1 Installing .NET Aspire dependencies

.NET Aspire applications require a specific set of NuGet packages. These packages will already have been installed inside the default Aspire Starter project template. Let's go over them to get familiar with what they do.

An Aspire application requires a host application, which acts as the orchestrator. In our playground above, the `AspireApp.AppHost` project plays this role. The Aspire host project requires the `Aspire.Hosting.AppHost` NuGet package. If we open the `AspireApp.AppHost.csproj` file, we will find this package being referenced.

The host application also needs to reference all applications that it's going to orchestrate. In our case, there are two:

* **AspireApp.Web**, which is a Blazor web application with a user interface that pulls data from an external REST API endpoint.
* **AspireApp.ApiService**, which is the REST API application from which the Blazor application pulls data.

Once we have all the dependencies, we can facilitate orchestration in the startup code of the host application.

### 1.6.2 Host application startup

The startup code of the `AspireApp.AppHost` application can be found in the `AppHost.cs` file, or `Program.cs` file, depending on the .NET Aspire template version. `Program.cs` file will be recognized as the file with the application entry point code by any .NET Aspire version, while `AppHost.cs` will only be compatible with the newer versions. We start by executing the following code to create the host builder:

```cs
var builder = DistributedApplication.CreateBuilder(args);
```

As with a standard ASP.NET Core app, we start by instantiating the host builder. However, this is a special host builder used by .NET Aspire. It comes from the `DistributedApplication` class, which is used specifically for building host applications.

We then have the following code to do it:

```cs
var apiService = builder.AddProject<Projects.AspireApp_ApiService>("apiservice");
```

This is how we register the API application. The builder object has the `AddProject()` method, which comes with a generic type specification in angle brackets, i.e., `<Projects.AspireApp_ApiService>`. This is an automatically generated type, and this is how its name is inferred:

* The `Project` part indicates that it's one of the projects from the solution.
* The `AspireApp_ApiService` part is inferred from the `AspireApp.ApiService` project name. The dots are replaced with underscores to make sure it's represented by a single type.

So, this type doesn't exist anywhere in any of our projects. This type is auto-generated and inferred from the names of one of our projects. This type will have all the code necessary for registering the said project as an app that the host can orchestrate.

The parameter is the name under which we register the service. In this case, the name we gave to it is **apiservice**.

### 1.6.3 Registering the UI application

After we register the API, we can register the UI. This is how it's done in our example project:

```cs
builder.AddProject<Projects.AspireApp_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WaitFor(apiService)
    .WithReference(apiService);
```

Initially, we are doing the same thing we did while registering the API service. We are invoking the `AddProject()` method with a type reference that was inferred from the `AspireApp.Web` project. We gave this project the name of **webfrontend**.

However, there is also an additional thing we are doing here. We are invoking the `WithExternalHttpEndpoints()` method to make sure the endpoints of the web application are accessible on the external network, such as the public internet. This is needed because, by default, the services hosted by .NET Aspire are only accessible via Aspire's own internal network.

If you look back at the API service registration, you will notice that we aren't invoking this method there. This means that the API will not be accessible on the public network, making it more secure. The only application that will connect to the API is our Web frontend application. And, since both the API and web frontend applications are hosted on the same .NET Aspire network, the API service will remain fully accessible to the frontend app even while it's not accessible to the outside world.

We are then invoking the `WithReference()` method, and we are inserting the previously registered API service reference into it. This is done so the Blazor UI application can refer to the API application via service discovery.

We also have the additional method, `WaitFor()`. This method ensures that the front-end service is only started once the API service is fully ready. After all, the front-end service pulls the data from the API, so some of its functionality won't be available without the API.

If we look at the dashboard again, we will see that the services shown on it have the names **webfrontend** and **apiservice**. These names are arbitrary, but they are the names we used while registering the services inside the startup code of the Aspire orchestrator.

## 1.7 Introducing Service Defaults

Service defaults in the context of .NET Aspire is a collection of extension methods that allow the apps to be added to the Aspire orchestrator. These extension methods come as a class library included in the .NET Aspire project template.

These extension methods are needed for the following purposes:

* Enabling service discovery
* Enabling the orchestrator to assess the health status of the applications
* Collecting metrics from the application
* Other common functionalities shared by the orchestrated apps

The reason these extension methods come as a class library inside the solution is so that they can be modified to fit specific business scenarios. For example, developers may want to choose a metrics library different from the default one. Or they may want to add new functionality.

In our setup, the server defaults are represented by the `AspireApp.ServiceDefaults` project. Because this project is a class library and its purpose is to add extension methods for the startup code of ASP.NET Core applications, this project will need to reference the `Microsoft.AspNetCore.App` framework package.

This package gives the library access to types used by ASP.NET Core, such as `IHostApplicationBuilder` and `WebApplication`.

We will also need to add references to other packages that enable the specific functionality we are looking for, such as service discovery and telemetry.

### 1.7.1 Adding extension methods

The extension methods can be found in the `Extensions.cs` file in the `AspireApp.ServiceDefaults` project. Listing 1.1 is what its content looks like.

##### Listing 1.1 The structure of the Extensions class

```cs
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Diagnostics.HealthChecks;
using Microsoft.Extensions.Logging;
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

namespace Microsoft.Extensions.Hosting;

public static class Extensions
{
    public static IHostApplicationBuilder
        AddServiceDefaults(
            this IHostApplicationBuilder builder)
    {
        builder.ConfigureOpenTelemetry();

        builder.AddDefaultHealthChecks();

        builder.Services.AddServiceDiscovery();

        builder.Services
            .ConfigureHttpClientDefaults(http =>
        {
            http.AddStandardResilienceHandler();
            http.AddServiceDiscovery();
        });

        return builder;
    }

    public static IHostApplicationBuilder
        ConfigureOpenTelemetry(
            this IHostApplicationBuilder builder)
    {
        builder.Logging.AddOpenTelemetry(logging =>
        {
            logging.IncludeFormattedMessage = true;
            logging.IncludeScopes = true;
        });

        builder.Services.AddOpenTelemetry()
            .WithMetrics(metrics =>
            {
                metrics.AddAspNetCoreInstrumentation()
                    .AddHttpClientInstrumentation()
                    .AddRuntimeInstrumentation();
            })
            .WithTracing(tracing =>
            {
                tracing.AddAspNetCoreInstrumentation()
                    .AddHttpClientInstrumentation();
            });

        builder.AddOpenTelemetryExporters();

        return builder;
    }

    private static IHostApplicationBuilder
        AddOpenTelemetryExporters(
            this IHostApplicationBuilder builder)
    {
        var useOtlpExporter = !string.IsNullOrWhiteSpace(
            builder
                .Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]);

        if (useOtlpExporter)
        {
            builder.Services.AddOpenTelemetry().UseOtlpExporter();
        }

        return builder;
    }

    public static IHostApplicationBuilder
        AddDefaultHealthChecks(
            this IHostApplicationBuilder builder)
    {
        builder.Services.AddHealthChecks()
            .AddCheck("self",
                () => HealthCheckResult.Healthy(),
                ["live"]);

        return builder;
    }

    public static WebApplication
        MapDefaultEndpoints(this WebApplication app)
    {
        if (app.Environment.IsDevelopment())
        {
            app.MapHealthChecks("/health");
            app.MapHealthChecks("/alive",
                new HealthCheckOptions
            {
                Predicate = r => r.Tags.Contains("live")
            });
        }

        return app;
    }
}
```

Inside this file, we have a combination of extension methods for both `IHostApplicationBuilder` and `WebApplication` types, both of which are used inside the startup code of ASP.NET Core applications.

The `IHostApplicationBuilder` is used for registering services that the application can use. The `WebApplication` type is used for adding HTTP endpoints to the application and adding steps to the request-processing pipeline.

We will cover each of these methods in detail in relevant lessons in this chapter. However, here is a quick summary of what each method is used for:

* The `ConfigureOpenTelemetry()` method is used for registering services that can collect metrics inside the application.
* The `AddOpenTelemetryExporters()` method configures the functionality that exports the metrics out of the application, so they can be used for monitoring the application.
* The `AddServiceDefaults()` method invokes these two methods and performs some additional dependency registration, such as adding services necessary for service discovery.
* The `MapDefaultEndpoints()` method adds the health check endpoints to the application.

Once we have these methods, we will need to invoke them from the startup code of the relevant applications.

### 1.7.2 Using the extension methods

If we open the Program.cs file inside the `AspireApp.Web` project, we will be able to find the following line:

```cs
builder.AddServiceDefaults();
```

This invokes the extension method we looked at previously. This is how we register all dependencies associated with .NET Aspire. This allows this app to be managed by the Aspire orchestrator.

We also have the following invocation further down the file:

```cs
app.MapDefaultEndpoints();
```

This is, once again, one of the extension methods we added in the service defaults.

If we open the `Program.cs` file inside the `AspireApp.ApiService` project, we will find the same extension methods being invoked.

## 1.8 Service discovery in .NET Aspire

Service discovery is a critical aspect of distributed systems and microservices architectures. It refers to the process of automatically detecting and registering available services within a network environment. In a microservices architecture, where applications are composed of numerous small, independent services that communicate with each other over a network, service discovery enables these services to locate and communicate with one another dynamically without manual configuration.

Service discovery involves several key components:

* **Service registration:** When a microservice starts up, it registers itself with a service registry or a discovery service. This registration typically includes information such as the service's network location (e.g., IP address and port), metadata, and possibly health status.
* **Service querying:** Other microservices or clients needing to interact with a particular service can query the service registry to discover its location and other relevant details. This querying can be performed dynamically at runtime, allowing services to adapt to changes in the network topology or the addition/removal of services.
* **Dynamic updates:** Service discovery systems support dynamic updates to the registry, allowing services to join or leave the network without causing disruptions. This ensures that the registry always reflects the current state of the system.
* **Load balancing:** While technically not being part of service discovery, it's closely related to it. Service discovery often integrates with load balancing mechanisms to distribute incoming requests among multiple instances of a service. This improves the scalability, fault tolerance, and performance of the system by evenly distributing the workload.

### 1.8.1 Registering service discovery components

Before we can enable service discovery with .NET Aspire, we need to install the `Microsoft.Extensions.ServiceDiscovery` NuGet package in the applications that we want to add to the orchestrator. We are doing so in the `AspireApp.ServiceDefaults` project.

### 1.8.2 Enabling service discovery

Next, we will need to enable service discovery so the applications can use it. In our example, this is done inside the `AddServiceDefaults()` method in the `Extensions.cs` file of the `AspireApp.ServiceDefaults` class library.

Here are the specific invocations inside this method that register all the dependencies necessary for service discovery:

* `builder.Services.AddServiceDiscovery();`
* `http.AddServiceDiscovery();`

Once we have registered all the required components, and can start using service discovery.

### 1.8.3 Using service discovery

If we open the `Program.cs` file under the **AspireApp.Web** project folder, we will find an example of service discovery usage.

First, we need to make sure we register all the relevant components, which we are doing by invoking the `AddServiceDefaults()` extension method. Then, inside a block where we are creating an HTTP client to connect to the API app, we have the following:

```cs
client.BaseAddress = new("https+http://apiservice");
```

Normally, we would use a standard URL as a base address, but not this time. Instead, we are pointing the HTTP client at the name of the service that we want to obtain the address of. The name is what we registered this service under in the .NET Aspire orchestrator.

In this example, we are defining the protocol as **https+http**. What this means is that we will try to connect to the service via HTTPS, but if we can't, we will use HTTP. However, HTTPS is preferred.

Then we have a standard colon followed by a double slash, which we use in any URL. Finally, we have the name of the service we want to connect to, which is **apiservice**.

In this setup, the application registered as **apiservice** can move to a different server. Its address may change. Its port may change. But to our client application, none of it matters, as it doesn't know its address and doesn't care about it. The Aspire host application will resolve the correct address for it to connect to.

In this chapter, we studied the structure of the default Aspire Started project and got familiar with the fundamental dependencies that make Aspire work. This knowledge will allow us to expand the capabilities of Aspire beyond what's offered in the Starter Project. This is what we will do in the following chapters. But first, we will go into more detail about how inbuilt monitoring tools are used in Aspire. This is what we will cover in the next chapter.

## 1.9 Summary

* .NET Aspire was created by Microsoft to make the process of developing distributed applications easy.
* Distributed applications are systems that consist of multiple independent services that interact with each other.
* Orchestration is the process of coordinating services inside a distributed system
* The main benefit of using .NET Aspire is that it allows running and debugging a distributed application in a single process on a development machine, which substantially simplifies the development process
* .NET Aspire consists of the Aspire Host project that all other projects can connect to
* Different applications hosted by .NET Aspire can pass each other's references to each other when they are registered by the orchestrator
* The Service Defaults project is used for shared dependencies that any Aspire-hosted apps can use
* Service discovery allows to resolve addresses of Aspire-hosted apps via the names the apps were registered under in the orchestrator
* Aspire orchestrator displays a dashboard, which shows the status of all running services

