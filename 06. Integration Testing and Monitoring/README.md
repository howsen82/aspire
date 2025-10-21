# 6 Integration Testing and Monitoring

### This chapter covers

* The fundamentals of application telemetry and how .NET Aspire processes logs, metrics, and traces.
* How health checks are managed by .NET Aspire.
* The fundamentals of setting up and running integration tests in .NET Aspire.
* Using different testing frameworks for integration tests.
* Testing the user interfaces of applications hosted by Aspire.

In this chapter, we will talk about making our application resilient by testing it before it's deployed to production and monitoring it when it's running in production. We will start with the monitoring, as the relevant dependencies are already included in the standard .NET Aspire starter project template.

Monitoring applications is crucial for several reasons. For example, Monitoring allows us to detect issues such as errors, failures, performance bottlenecks, or security breaches early on. Early detection enables proactive responses, minimizing the impact on users and the business.

Monitoring also helps ensure that our applications are reliable and available. By tracking uptime, response times, and error rates, we can identify areas for improvement and implement measures to enhance reliability and availability.

Monitoring can also help with the efficient use of the hardware resources by providing insights into the performance of our applications and infrastructure. By analyzing metrics such as CPU utilization, memory usage, and response times, we can identify performance bottlenecks, optimize resource allocation, and improve overall system performance.

Another reason we monitor our applications is that it helps us understand resource utilization patterns and trends over time. With this information, we can perform capacity planning and make informed decisions about scaling our infrastructure to meet current and future demands.

There are also direct financial implications. By analyzing metrics related to resource utilization and performance, we can right-size our infrastructure, eliminate unnecessary expenses, and maximize cost-effectiveness.

Monitoring helps detect and mitigate security threats and vulnerabilities in our applications and infrastructure. By monitoring access logs, audit trails, and security events, we can identify suspicious activities, enforce security policies, and protect sensitive data from unauthorized access.

Many industries have regulatory requirements and compliance standards that mandate monitoring and reporting of certain metrics and events. Monitoring helps ensure compliance with these requirements and facilitates auditing and reporting processes.

Finally, monitoring applications and maintaining high levels of reliability and performance contribute to a positive user experience. By proactively addressing issues and minimizing downtime, we can enhance customer satisfaction and loyalty.

Let's now look at the different types of monitoring available to us.

## 6.1 Components of monitoring systems

Logging, metrics, and traces are essential components of monitoring systems in distributed environments like microservices architectures. Each serves a distinct purpose in providing visibility into the behavior and performance of applications, as shown in Figure 6.1.

##### Figure 6.1 different components of a monitoring system

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image001.png)

Here's how each of them are used for monitoring:

### 6.1.1 Logging

Logging involves capturing and storing records of events that occur within an application or system. These events can include informational messages, errors, warnings, and debugging information.

Logging is used to track the execution flow of applications, record errors and exceptions, and provide diagnostic information for troubleshooting issues. Logs can contain timestamps, severity levels, contextual data, and other relevant details.

Log entries might include HTTP request/response details, database queries, service interactions, and application-specific events. Logs are typically written to files, databases, or centralized logging platforms like ELK (Elasticsearch, Logstash, Kibana) or Splunk.

### 6.1.2 Metrics

Metrics are quantitative measurements that provide insight into the performance, resource utilization, and behavior of applications and systems over time. Metrics are typically numerical values that are collected at regular intervals.

Metrics are used to monitor the health, performance, and efficiency of applications. They help identify trends, anomalies, and performance bottlenecks, and they enable capacity planning and resource optimization.

Common metrics include CPU utilization, memory usage, response times, throughput, error rates, and request latency. Metrics are often collected and aggregated using monitoring systems like Prometheus, Graphite, or Datadog.

### 6.1.3 Traces

Traces provide end-to-end visibility into the flow of requests as they traverse through a distributed system composed of multiple microservices. A trace represents a single request's journey and captures information about each service it interacts with.

Traces are used to diagnose latency issues, identify service dependencies, and understand the overall performance of distributed systems. They enable developers and operators to pinpoint bottlenecks, analyze request flows, and optimize system performance.

Traces consist of spans, which represent individual operations within a request. Spans capture timing information, contextual data, and metadata related to each operation. Distributed tracing systems like Jaeger, Zipkin, or OpenTelemetry are used to collect, visualize, and analyze traces.

Let's now look at how all of these types of monitoring are utilized in .NET Aspire.

## 6.2 Monitoring .NET Aspire applications

To learn the fundamentals of how monitoring is done inside a .NET Aspire application, it's sufficient to have a look at the .NET Aspire starter project. An example of a basic project created from this template can be found via the following link:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProject/AspireApp>

By default, .NET Aspire relies on OpenTelemetry for monitoring. OpenTelemetry is a standardized open-source technology for collecting metrics, traces, and logs.

Before we can get started, we will need to install the relevant dependencies for monitoring. The Service Defaults project, which is represented by the `AspireApp.ServiceDefaults` class library in the example referenced above has the following dependencies. All of these come as a standard:

* `OpenTelemetry.Exporter.OpenTelemetryProtocol`: This package contains the open telemetry protocol exporter (OTLP exporter). It serves as a standardized way for OpenTelemetry components (like SDKs and collectors) to communicate with each other and with backend observability platforms.
* `OpenTelemetry.Extensions.Hosting`: This package provides an automated way of starting and stopping the tracing mechanism of OpenTelemetry.
* `OpenTelemetry.Instrumentation.AspNetCore`: This package enables the integration of OpenTelemetry components with the ASP.NET Core middleware.
* `OpenTelemetry.Instrumentation.Http`: This package allows the users to collect telemetry and export it to their backend of choice via HTTP.
* `OpenTelemetry.Instrumentation.Runtime`: This package automatically collects metrics associated with the .NET runtime, such as garbage collection, memory usage, thread pools, etc.

The names of all these packages begin with `OpenTelemetry`, as they are related to the OpenTelemetry framework. This framework is an open-source project that aims to provide a set of standardized, vendor-agnostic tools and APIs for collecting, processing, and exporting telemetry data (metrics, logs, and traces) from distributed systems and microservices architectures. More information about OpenTelemetry can be found via this link:

<https://opentelemetry.io/>

Because it is a vendor-agnostic and standardized framework, the .NET Aspire project template uses it as a primary choice for enabling monitoring tools in the application. However, we can choose to use the alternatives instead, of which there are many.

Now, once we have added appropriate packages to enable logging, metrics, and tracing, we can configure them inside the orchestrated applications.

## 6.3 Configuring the telemetry

If we open the `Extension.cs` file in the `AspireApp.ServiceDefaults` project, we will be able to find the following invocation:

```cs
builder.ConfigureOpenTelemetry();
```

This is an invocation of the method that registers all dependencies related to the telemetry. The method itself also exists in our code. Let's examine it step-by-step.

It begins with the following code:

```cs
builder.Logging.AddOpenTelemetry(logging =>
{
    logging.IncludeFormattedMessage = true;
    logging.IncludeScopes = true;
});
```

This is how we register OpenTelemetry logging. This will allow us to collect the logs in such a format that we will be able to send the logs to a common OpenTelemetry endpoint.

```cs
Next, we have the following block of code:
builder.Services.AddOpenTelemetry()
    .WithMetrics(metrics =>
    {
        metrics.AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddRuntimeInstrumentation();
    })
```

This is how we enable OpenTelemetry metrics to be collected. After this, we are chain-invoking the following methods to allow the traces to be collected:

```cs
.WithTracing(tracing =>
    {
        tracing.AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation();
    });
```

We complete this method by performing the following invocation:

```cs
builder.AddOpenTelemetryExporters();
```

This method configures the mechanism for sending telemetry to a specific endpoint. If we search our code for the implementation of AddOpenTelemetryExporters(), we will see that it starts with the following:

```cs
var useOtlpExporter =
    !string.IsNullOrWhiteSpace(
        builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]);
```

Essentially, we will only export the telemetry to the specified OpenTelemetry endpoint if the address of the endpoint is set in the `OTEL_EXPORTER_OTLP_ENDPOINT` setting. However, despite not having this setting anywhere, this expression will still pull its value and we will have the OpenTelemetry endpoint to send the telemetry to. This is because, in the development environment, the value of this setting is set to `http://localhost:4318` by default.

Finally, we are configuring the telemetry exporters to export all three types of measurements:

```cs
if (useOtlpExporter)
{
    builder.Services.AddOpenTelemetry().UseOtlpExporter();

}
```

We are now familiar with how to configure our application to collect the telemetry. Let's now look at how we can view the telemetry that has been collected.

## 6.4 Viewing information on the dashboard

We can see all the measurements in the .NET Aspire dashboard once we launch the app. For example, we can open the Console tab to view the console logs for any of our services, as Figure 6.2 demonstrates.

##### Figure 6.2 Console logs for an individual service

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image002.png)

We can also open the **Structured** tab to view the structured logs for all services, as shown in Figure 6.3.

##### Figure 6.3 Structured logs in .NET Aspire

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image003.png)

The **Traces** tab will have information similar to what's shown in Figure 6.4.

##### Figure 6.4 Traces in .NET Aspire setup

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image004.png)

If we open the **Metrics** tab, we will have a very wide range of different metrics to view, as Figure 6.5 demonstrates.

##### Figure 6.5 Metrics tab in .NET Aspire

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image005.png)

This is how we can use .NET Aspire to monitor all applications in a single place.

As we saw in this chapter, .NET Aspire makes it easy to monitor the orchestrated application with its multi-functional dashboard. By default, it uses OpenTelemetry, which is a standardized and platform-agnostic way of collecting telemetry.

However, logging, traces, and metrics are not the only tools we need to monitor our applications. These tools allow us to see what happened in the application in the past, but we also need a mechanism for determining whether or not each of our applications is working correctly right now. This is what we will cover next.

## 6.5 Health checks in .NET Aspire

Assessing the health of microservices is crucial for maintaining the overall stability, reliability, and performance of a distributed system. Here's why it's important for the orchestrator to be involved in this assessment:

* *Automatic recovery:* By continuously monitoring the health of services in a distributed application, the orchestrator can automatically detect when a service becomes unhealthy or unavailable. This enables the orchestrator to take proactive measures such as restarting failed instances or redistributing the workload to healthy instances without manual intervention.
* *Fault tolerance:* In a distributed architecture, where services often rely on each other to fulfill requests, the failure of one service can cascade and impact the entire system. By assessing the health of individual services, the orchestrator can identify and isolate failing services, preventing widespread system failures and maintaining fault tolerance.
* *Service-level agreements (SLAs) enforcement:* Many distributed systems operate under specific SLAs, which define acceptable levels of service availability and performance. The orchestrator, by monitoring the health of microservices, can ensure that these SLAs are met and take corrective actions if necessary to avoid breaching them.
* *Dynamic scaling:* Health assessment plays a crucial role in dynamic scaling decisions. When the orchestrator detects increased demand or decreased performance, it can automatically scale up instances of healthy services to handle the load and scale down underutilized instances when demand decreases.
* *Optimized resource allocation:* By continuously evaluating the health of microservices, the orchestrator can optimize resource allocation based on the actual demand and performance of each service. This ensures that resources are efficiently utilized, minimizing costs and maximizing the system's overall efficiency.
* *Enhanced observability:* Health assessment provides valuable insights into the overall state of the system. By aggregating health metrics and status information from individual microservices, the orchestrator can provide comprehensive observability and monitoring capabilities, facilitating troubleshooting and performance optimization.

Now, let's look at how health checks are done in the apps hosted by .NET Aspire.

### 6.5.1 Service statuses on .NET Aspire dashboard

When we look at the **Resources** tab of the .NET Aspire dashboard, we find the **State** column in the table displayed there. This column shows the current status of each service managed by the .NET Aspire. Ideally, we want each of these services to be shown as **Running** with the green tick next to it, as the screenshot in Figure 6.6 demonstrates.

##### Figure 6.6 State of services in the Aspire dashboard

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image006.png)

We can check if this process works correctly by making one of the services throw an exception during the startup. For example, we may add the following line to the Program.cs file of the web front-end project before the `app.Run()` method is invoked:

```cs
throw new InvalidOperationException();
```

If we do this, then the dashboard will look as shown in Figure 6.7.

##### Figure 6.7 Service startup error shown in the Aspire dashboard

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image007.png)

So, the question you may ask is how .NET Aspire knows whether a particular service is running or not? Well, it's easy. Because Aspire hosts those services, it knows if any of them are still running or not.

However, the **State** column is very limited in its scope. It will show you that the service is running, but it will not tell you if it's in an unusable state. For example, it may be running, but it's so constrained on resources that nothing can access it.

To see if the service is not only running but also happens to be in a healthy state, you would need a mechanism to perform the so-called health checks. The standard health check mechanism will show you if your app happens to be in either of the following states:

* **Healthy:** The app is performing all its expected functions.
* **Unhealthy:** The app is not functioning as expected and may be unable to perform its primary functions.
* **Degraded:** The application is operational but performing below optimal levels. There might be issues that do not completely halt functionality but impair performance or user experience.

Fortunately, Aspire has an inbuilt mechanism for performing this type of health check.

### 6.5.2 Enabling health checks inside .NET Aspire apps

Healthcheck is done by the .NET Aspire orchestrator by sending HTTP requests to specific application endpoints. These endpoints generate a specific response to those requests.

We don't need to create those endpoints manually. We can just register relevant dependencies that will do it for us.

The .NET Aspire starter project has the `AddDefaultHealthChecks()` extension method inside its server defaults library. An example of this project can be found at the following address:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProject/AspireApp>

This is what the implementation of this method looks like:

```cs
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), ["live"]);
```

Here is what's happening:

1. We are adding the health check logic by invoking the `AddHealthChecks()` method on the Services property of the builder object.
2. We are adding a specific health check by invoking the `AddCheck()` method.
3. Inside this method, we have a Lambda expression that returns the response indicating that our application is healthy.
4. We are also adding the live tag to the response, which we will come back to later.

This is the simplest health check logic we can implement. The health check endpoint will always return the healthy status while the application is running. If something is wrong with the application, the endpoint becomes inaccessible, and no such status is returned.

Now, to make it work, we just need to map the appropriate health check endpoints.

### 6.5.3 Mapping health check endpoints

To map the health check to appropriate HTTP endpoints, we have the `MapDefaultEndpoints()` method. This method is invoked in the middleware of all HTTP-enabled applications hosted by Aspire. It is used for adding any default endpoints to the applications, including the health check endpoints. The health check endpoints are added by invoking the `MapHealthChecks()` method on the app object. This is how it's invoked:

```cs
app.MapHealthChecks("/health");
```

This is a pretty standard way of registering the **/health** path as the basic health check endpoint. But there is also another health check endpoint registration, which allows other applications to have a more detailed look into the health state of the application. It looks like this:

```cs
app.MapHealthChecks("/alive", new HealthCheckOptions
    {
        Predicate = r => r.Tags.Contains("live")
    });
```

This time, we are registering the **/alive** path, which the orchestrator knows about. This endpoint is more complicated. We are not only checking whether we receive the correct response. We are also verifying that the response contains the live tag.

When we registered our health check logic previously, we accounted for both of these scenarios. While we are returning a valid response, we are also returning the live tag.

### 6.5.4 Monitoring app health in production

If we look closely at the code in the Aspire starter project, we will see that all health check endpoints are registered inside the development environment condition, which looks like this:

```cs
if (app.Environment.IsDevelopment())
```

Does this mean that we only do health checks in the development environment? Well, the answer is no.

We must do health checks in any environment, especially production. Moreover, we would need to use the same endpoints with the same paths. However, the production environment will have caveats.

Because health check endpoints are accessible just like any other public HTTP endpoint, the developers will need to apply appropriate protections to the production version of it. The reason that such examples aren't included in the standard project template is that each scenario will have its own implementation based on the specific requirements.

On the other hand, since the health check endpoints don't typically share any sensitive information and merely indicate that the application is alive, the developers may opt to enable the same health check logic in production as they have in the development environment.

### 6.5.5 Viewing health check information

The custom health checks endpoints we just discussed are not part of the .NET Aspire dashboard. The .NET Aspire dashboard uses its own inbuilt mechanism for assessing the state of the services. The endpoints are primarily designed so the services can assess each other's health status before engaging in any form of interaction. For example, one service can assess the health status of another service before deciding whether or not to send a critical data payload to it.

The simplest way to see how this works is by sending a simple GET request to the endpoint via an HTTP client. For example, we already registered the health check endpoints in both the API and front-end service. We already registered an instance of an `HttpClient` inside the front-end service to connect to the API. We already have a class called `WeatherApiClient` where the client is used. So, perhaps what we can do is send a request to the API and log the result. To do so, we can inject the logging provider into the constructor of the `WeatherApiClient` class, so it looks like this:

```cs
public class WeatherApiClient(HttpClient httpClient, ILogger<WeatherApiClient> logger)
```

Then, just before we invoke the `GetFromJsonAsAsyncEnumerable()` method on the httpClient object, we add the following code:

```cs
var response = await httpClient.GetAsync("/health", cancellationToken);
var responseContent = await response.Content.ReadAsStringAsync(cancellationToken);

logger.LogInformation("The status of the API is {HealthStatus}", responseContent);
```

Now, if we want to see how the health check endpoint works, we need to launch our application. Once it's up, we would open the web front-end and navigate to the weather forecasts page. Now, we would need to go back to the .NET Aspire dashboard and navigate to the console logs next to the web front-end service. We should see the information about an HTTP request being made to the health check endpoint of the API service and the custom log message that we added, as Figure 6.8 demonstrates.

##### Figure 6.8 Logging health check status

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image008.png)

This was a brief introduction to health checks inside distributed applications and how they are configured in .NET Aspire. Next, we will cover the topic of integration testing distributed systems hosted by .NET Aspire.

## 6.6 Setting up integration tests in Aspire

Before an application can be released in production, it needs to be thoroughly tested to make sure that it works as expected. It's better to discover the bugs before the application is released to the user and fix them before the release than to release broken software and ruin your reputation in the process.

.NET Aspire comes with mechanisms for automating the test process of the entire distributed system hosted inside it. This is what we will cover in this chapter.

Having automated test coverage for our software apps is very important. Although manual tests sometimes have their place, automated tests allow us to verify the validity of our application logic much more efficiently than any manual tests would.

Automated tests also allow us to check if a change in one part of the codebase hasn't accidentally broken anything anywhere else, which would be next to impossible to do manually in a complex application. While we add a test for any new functionality we implement (or even use the TDD approach to add the test before we implement the functionality), we will still have all the previously added tests for all the previous functionality we added.

Integration tests are a special category of automated tests that allow us to verify that the application, or a module, works as intended with other components. These types of tests may use real networks, real HTTP requests, real database connections, etc.

Traditionally, integration tests were fairly hard to apply to orchestrated distributed applications. This is because such applications have many moving components that have to be coordinated with each other. Running all these components is typically computationally expensive; therefore, the scope of integration testing in distributed applications is usually limited to interaction between only a small number of components.

However, .NET Aspire solved this problem quite neatly. Its developers at Microsoft thought ahead of time about integration tests. Therefore, running integration tests against it is almost as easy as running low-level component/unit tests.

Moreover, Aspire even comes with a template for an integration testing project, so we don't have to search the internet every time we need to add the tests to a new distributed application.

### 6.6.1 Adding a test project

The easiest way to set up a test project is to select the **Create test project** option while creating a new **Aspire Starter Project** application in Visual Studio, as Figure 6.9 demonstrates.

##### Figure 6.9 Adding a test project to .NET Aspire app

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image009.png)

If you prefer to use .NET CLI, you can execute the following command to create a new Aspire test project with all the dependencies:

```cs
dotnet new aspire-xunit
```

By default, the Aspire test project template uses **xUnit**. However, all the concepts we will discuss can also be implemented in **NUnit** and **MSTest**. Aspire testing libraries are framework-agnostic and will work with any of these.

We don't even have to use the default test template. We can create a standard test project in .NET by using any of the testing frameworks and then install the dependencies specific to Aspire integration testing.

### 6.6.2 Installing required dependencies for testing

In the following GitHub repository, we have an example of an Aspire project created from the Aspire starter project template:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AspireStarterProjectWithTests/AspireApp>

It has a test project added, which is called `AspireApp.Tests`. If we open the `AspireApp.Tests.csproj` file, we will find the `Aspire.Hosting.Testing` NuGet package referenced there. This is the package with all the components required for Aspire integration testing.

The remaining packages referenced by the project are related to the testing framework and aren't specific to Aspire. If we were to use a different testing framework, we would have seen different packages being referenced.

So, we have all the dependencies we need to start writing our tests. It would be a good idea to start with a test method provided by default when we create a new Aspire starter project. It's simple enough to get our heads around, but it also demonstrates the core functionality of the Aspire test library.

### 6.6.3 Examining an Aspire test method

If we open the `WebTests.cs` file inside the `AspireApp.Tests` project, we will find the following test method there:

```cs
[Fact]
public async Task GetWebResourceRootReturnsOkStatusCode()
{
    // Arrange
    var appHost = await DistributedApplicationTestingBuilder
        .CreateAsync<Projects.AspireApp_AppHost>();
    await using var app = await appHost.BuildAsync();
    await app.StartAsync();

    // Act
    var httpClient = app.CreateHttpClient("webfrontend");
    var response = await httpClient.GetAsync("/");

    // Assert
    Assert.Equal(HttpStatusCode.OK, response.StatusCode);
}
```

This is a fairly standard example of the arrange-act-assert testing pattern. This pattern dictates that each test method contains these distinct sections:

* **Arrange:** We set up all the required services to run our test.
* **Act:** We perform the action that we are testing.
* **Assert:** We verify the outcomes of this action.

In this example (and as it's commonly applied in C#), we mark each section with a comment to make the test method as easy to understand as possible.

Let's go through this method line by line to understand what it's doing. The first action we take is the following:

```cs
var appHost = await DistributedApplicationTestingBuilder
        .CreateAsync<Projects.AspireApp_AppHost>();
```

This expression uses the `DistributedApplicationTestingBuilder` type from the `Aspire.Hosting.Testing` library. We invoke the static `CreateAsync<T>()` method to initialize a distributed and orchestrated Aspire application.

The type we specify when we invoke this method is `Projects.AspireApp_AppHost`, which is the automatically generated representation of our Aspire Host project. We are, essentially, creating a test version of our entire Aspire application.

We don't need to delve too deeply into the difference between the test host and a normal host, but what is helpful to know is that the test host is much more lightweight. But don't be deceived by the fact that it's lightweight. We will still be able to test all the core functionality of our Aspire app and how its orchestrated services interoperate with one another. The test version of the host still uses real networking and other real dependencies. More information about how this test host works is available via the following address:

<https://learn.microsoft.com/en-us/dotnet/aspire/testing/write-your-first-test>

In the next two lines, we build the host and start it:

```cs
await using var app = await appHost.BuildAsync();
await app.StartAsync();
```

Please note that we are wrapping up the app object (which represents the whole Aspire app) in a `using` scope. This is because it's a disposable object that relies on various unmanaged resources, such as network connections. As soon as the code exits the using scope, it cleanly disposes of these resources.

The next expression we have is this:

```cs
var httpClient = app.CreateHttpClient("webfrontend");
```

This expression creates an instance of the `HttpClient` class from the Aspire test host. Because we create it from the Aspire host, we use Aspire service discovery to set its base URL. In this example, we register a Blazor app under the name of **webfrontend**. Our HTTP client will be configured with the base URL of that app.

Next, we send a GET HTTP request to the base address of the app, which is denoted with the forward slash:

```cs
var response = await httpClient.GetAsync("/");
```

Finally, we verify that we received the OK (200) response:

```cs
Assert.Equal(HttpStatusCode.OK, response.StatusCode);
```

This was our overview of a basic example test method implemented by using xUnit. Let's now see how the same method can be implemented by using alternative testing frameworks.

### 6.6.4 Using different testing frameworks

If we wanted to use NUnit instead of xUnit, we would need to instantiate the test project by executing the following command:

```cs
aspire-nunit
```

With NUnit our test method would look like this:

```cs
[Test]
public async Task GetWebResourceRootReturnsOkStatusCode()
{
    // Arrange
    var appHost = await DistributedApplicationTestingBuilder
        .CreateAsync<Projects.AspireApp_AppHost>();
    await using var app = await appHost.BuildAsync();
    await app.StartAsync();

    // Act
    var httpClient = app.CreateHttpClient("webfrontend");
    var response = await httpClient.GetAsync("/");

    // Assert
    Assert.AreEqual(HttpStatusCode.OK, response.StatusCode);
}
```

The main difference between xUnit and NUnit in this case is the use of `[Test]` instead of `[Fact]` and `Assert.AreEqual()` instead of `Assert.Equal()`. Otherwise, the structure and logic of the test remain the same.

If our preferred testing framework is MSTest, the test project will be instantiated via the following CLI command:

```cs
dotnet new aspire-mstest
```

The method would look like this:

```cs
[TestMethod]
public async Task GetWebResourceRootReturnsOkStatusCode()
{
    // Arrange
    var appHost = await DistributedApplicationTestingBuilder
        .CreateAsync<Projects.AspireApp_AppHost>();
    await using var app = await appHost.BuildAsync();
    await app.StartAsync();

    // Act
    var httpClient = app.CreateHttpClient("webfrontend");
    var response = await httpClient.GetAsync("/");

    // Assert
    Assert.AreEqual(HttpStatusCode.OK, response.StatusCode);
}
```

In MSTest, the attribute `[TestMethod]` is used to indicate a test method. The assertion is done using `Assert.AreEqual()`, similar to NUnit. The rest of the test remains consistent with the structure and logic of the original test.

## 6.7 Expanding test functionality

One thing you may have noticed about the test method we looked at is that it's very simple. It is so simple, in fact, that it probably has very limited usefulness. All we are doing is sending a very basic HTTP request to the homepage of the application and verifying that we receive the 200 response code.

One way we can improve the test is by looking at the content returned in the response. This applies to both in-browser applications with a user interface and headless API applications. There are many ways to do it in .NET, and each methodology has its pros and cons.

We will use the `AngleSharp` NuGet package that allows us to parse HTML on web pages and easily search through its content. Once we referenced this NuGet package from our test project, we can create the helper class shown in Listing 6.1 with a method that will allow us to read the HTTP response object and parse its content:

##### Listing 6.1 A helper class for parsing HTML

```cs
using AngleSharp;
using AngleSharp.Html.Dom;
using AngleSharp.Io;
using System.Net.Http.Headers;

namespace AspireApp.Tests.Helpers;

public class HtmlHelpers
{
    public static async Task<IHtmlDocument>
        GetDocumentAsync(HttpResponseMessage response)
    {
        var content = await response
            .Content.ReadAsStringAsync(); #A
        var document = await BrowsingContext.New()
            .OpenAsync(
                ResponseFactory, CancellationToken.None); #B

        return (IHtmlDocument)document;

        void ResponseFactory(VirtualResponse htmlResponse)
        {
            htmlResponse
                .Address(response.RequestMessage.RequestUri) #C
                .Status(response.StatusCode); #D

                MapHeaders(response.Headers); #E
                MapHeaders(response.Content.Headers); #F

                htmlResponse.Content(content); #G

                void MapHeaders(HttpHeaders headers) #H
                {
                    foreach (var header in headers) #I
                    {
                        foreach (var value in header.Value) #J
                        {
                            htmlResponse.Header(
                                header.Key, value);
                        }
                     }
                 }
         }
    }
}
```

Our distributed Aspire app is set up in such a way that a Blazor application fetches data from a separate REST API application to populate its weather page shown in Figure 6.10.

##### Figure 6.10 Weather page in the Blazor UI app hosted by Aspire

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image010.png)

Let's write a test to see if the weather page has the content we expect to see:

```cs
[Fact]
public async Task GetWeatherReturnsRightContent()
{
    // Arrange
    var appHost = await
        DistributedApplicationTestingBuilder
            .CreateAsync<Projects.AspireApp_AppHost>();
    await using var app = await appHost.BuildAsync();
    await app.StartAsync();

    // Act
    var httpClient = app.CreateHttpClient("webfrontend");

    var response = await httpClient
        .GetAsync("/weather");
    var responseBody = await HtmlHelpers
        .GetDocumentAsync(response);
    var descriptionElement = responseBody
        .QuerySelector("p");

    // Assert
    Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    Assert.NotNull(descriptionElement);
    Assert.Equal(
        "This component demonstrates showing data loaded from a backend API service.",
    descriptionElement.InnerHtml);
}
```

In this test method, we aren't simply checking whether the page exists and returns an appropriate response code. We also read the content of the page by passing it to the helper method we created earlier. Then we search for the first `p` HTML element and check whether its content is the following:

**This component demonstrates showing data loaded from a backend API service**.

Now, our test is much more informative. As well as checking the response status, the test verifies that we get the right output.

## 6.8 What about component testing?

While integration tests are beneficial and we would probably need them in distributed applications, we could also benefit from testing individual components. These types of tests are much faster since they don't rely on any real networking. They test the code directly.

One of the best ways to write component tests against a Blazor application is by using the `Bunit` NuGet package. This package is even endorsed by Microsoft and is mentioned on its pages, although it's made by the open-source community.

We will need to install two NuGet packages in our application: `Bunit` and `Bunit.TestDoubles`. Please note that the `Bunit` NuGet package uses the previously installed `AngleSharp` as one of its dependencies. Therefore, to prevent a dependency conflict, it's better to uninstall the existing version of `AngleSharp` before installing `Bunit`.

Now, let's see how this package can be used for testing the counter page shown in Figure 6.11.

##### Figure 6.11 Counter page in Aspire-hosted Blazor application

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/06__image011.png)

This is a standard **Counter** page from the Blazor project template. It has a button that increments the count on the screen when clicked. We can use `Bunit` to test this functionality. Listing 6.2 shows the examples of such tests. We can add this file to our test project.

##### Listing 6.2 bUnit test setup

```cs
using AspireApp.Web;

public class CounterTests : Bunit.TestContext
{
    [Fact]
    public void CounterStartsAtZero()
    {
        // Arrange
        var cut = RenderComponent<Counter>();

        // Assert
        cut.Find("p")
            .MarkupMatches(
                "<p role=\"status\">Current count: 0</p>");
    }

    [Fact]
    public void ClickingButtonIncrementsCounter()
    {
        // Arrange
        var cut = RenderComponent<Counter>();

        // Act
        cut.Find("button").Click();

        // Assert
        cut.Find("p")
            .MarkupMatches(
                "<p role=\"status\">Current count: 1</p>");
    }
}
```

The first test method, `CounterStartsAtZero()`, checks that the initial counter value is zero. It does it by directly rendering the Counter component and checking that the corresponding HTML contains 0 as the count value.

The other test method, `ClickingButtonIncrementsCounter()`, checks that the counter gets incremented when the button is clicked.

To recap, in this chapter, we covered the process of setting up and running integration tests in .NET Aspire that can validate the entire distributed workflows end-to-end. We also looked at how we can test individual components, which is also important for detailed behavior validation inside our applications.

In the next chapter, we will look into another important topic and how to enable it in .NET Aspire. We will go into details of application security and how we can use it to protect both the Aspire dashboard and the applications hosted by the Aspire orchestrator.

## 6.9 Summary

* By default, .NET Aspire uses OpenTelemetry, which is a standardized and platform-agnostic way of collecting telemetry.
* Logging is used for recording relatively detailed information about the events happening inside an application.
* Metrics are used for recording simple data, such as event counts and event durations.
* Traces are used to link several recorded events together, so the sequence of events can be traced.
* The .NET Aspire dashboard can show all these telemetry types.
* Health checks are needed to determine whether an app is in a good enough state to interact with.
* The .NET Aspire host has its own internal health-checking mechanism, which allows us to immediately see if any services aren't running as expected.
* The .NET Aspire starter project has placeholders for creating health check endpoints in HTTP-enabled applications hosted by .NET Aspire.
* The exact health check endpoint implementation is typically environment-specific due to various factors, such as security implications.
* .NET Aspire not only allows developers to build distributed orchestrated applications relatively easily compared to other equivalent technologies, but it also makes it easy to write integration tests against these applications.
* There are special libraries that allow developers to add tests to Aspire.
* The Aspire test libraries are fully compatible with any testing framework available in .NET.
* Lower-level tests, such as unit tests, can also be applied to individual services hosted by Aspire.
* Any library can be used for testing individual apps hosted by Aspire, including those that parse HTML and Blazor components.

