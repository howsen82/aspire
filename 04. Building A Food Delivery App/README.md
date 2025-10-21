# 4 Building a Food Delivery App

### This chapter covers

* Using SignalR for real-time two-way communication between the client and the server.
* Using OpenLayers for displaying interactive maps in the browser.
* Building a system capable of handling delivery driver's location updates in real-time.

In this chapter, we will do something interesting with .NET Aspire. We will build a delivery-tracking app by using SignalR and OpenLayers.

Our app will work similarly to how existing popular food delivery tracking apps work, such as Just Eat, Uber Eats, and DoorDash. We will have a user interface with the map. The back end of the system will track the coordinates of the delivery driver. As soon as the driver moves, the marker on the map will be updated.

We won't have to do anything ourselves, such as refresh the screen. The map will be fully interactive and will update automatically, just like it would in a real delivery-tracking app.

To bring this real-time tracking feature to life, we need to solve two main challenges: pushing live data from the server to the browser and rendering that data on an interactive map. We will use two powerful, specialized libraries for this: Microsoft's SignalR to manage the real-time communication, and OpenLayers to display the map. Before we write the code to integrate them, let's get a better understanding of what each one does.

## 4.1 What is SignalR

SignalR is a real-time communication library provided by Microsoft as part of ASP.NET Core. It simplifies the process of adding real-time web functionality to applications, enabling server-side code to push content to connected clients in real time. This is particularly useful for building features like live chat, notifications, real-time dashboards, collaborative applications, and gaming.

SignalR enables bidirectional communication between the server and client over a single connection. This allows the server to push updates to the client instantly, without the client needing to poll for updates. However, there are cases where doing long polling, i.e., making constant HTTP requests from the client to check for changes on the server, instead of server-initiated pushes, is a more appropriate approach. In some systems, this is the only mechanism available due to various constraints, such as network restrictions. Fortunately, SignalR supports this too.

By default, SignalR works via a protocol known as WebSockets. However, if WebSockets cannot be used for whatever reason, SignalR can fall back to other transport mechanisms, such as server-sent events or the abovementioned long polling.

Using SignalR is much easier for developers than writing raw WebSockets code or even manually implementing the other supported transport mechanisms. SignalR introduces the concept of hubs, which are high-level APIs for remote procedure calls (RPCs). Hubs allow the server to call methods on the client and vice versa, making it easy to manage client-server interactions.

SignalR is also highly scalable, which makes it suitable for large distributed applications, such as the ones hosted by .NET Aspire. It supports scaling out across multiple servers using backplanes like Redis, Azure SignalR Service, or SQL Server. This ensures that all clients, regardless of the server they are connected to, receive updates.

The typical use cases for SignalR are as follows:

* **Live chat applications,** where SignaLR enables real-time messaging between users.
* **Live notifications,** as SignalR can push notifications to users instantly, e.g., stock price updates or social media alerts.
* **Live location tracking,** which we will build an example of shortly.
* **Collaborative tools,** such as real-time collaboration in apps like project management tools.
* **Real-Time dashboards,** as SignalR can update dashboards with live data feeds in applications like analytics or monitoring systems.

## 4.2 Introduction to OpenLayers

The map in our user interface will be using OpenLayers.

OpenLayers is an open-source JavaScript library used for displaying dynamic, interactive maps on web pages. It allows developers to build robust mapping applications by providing tools to work with geographic data and various map services. OpenLayers is feature-rich and supports multiple mapping formats, making it a versatile choice for web-based Geographic Information System (GIS) applications.

As with any fully fledged GIS system, OpenLayers supports the rendering of vector and raster layers. Examples of vector data are points, lines, polygons, etc. Examples of raster data are geographically referenced satellite images of the terrain, drawn and digitized maps, or any other images consisting of pixels that happen to have geographic coordinates. OpenLayers works seamlessly with tiles, vectors, images, and static maps.

Perhaps the biggest advantage of OpenLayers is that it is a freely available JavaScript library. The library can be used in any browser, and it has a wide range of functionality that allows developers to manipulate maps, add animations to them, integrate various types of data with the maps, etc.

Now that we've established the roles of SignalR and OpenLayers, it's time to put that theory into practice. We will begin by structuring the .NET Aspire solution and implementing the back-end service.

## 4.3 Building a delivery tracking system

We will now walk through the process of building the delivery tracking system from the ground up. Our first step is to define the structure of the .NET Aspire solution, which is composed of several interdependent projects.

The solution consists of the following projects:

* FoodDelivery.AppHost: Aspire host
* **FoodDelivery.ApiService:** back-end of the food delivery app
* **FoodDelivery.Web:** the front-end of the food delivery app that tracks the locations on the map.
* **FoodDelivery.ServiceDefaults:** the components shared between the back-end and the front-end apps

The complete solution can be found via the following link:

<https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/AppSamples/FoodDelivery>

There's not much to the Aspire host. It is as bare-bones as it can be. All we do is register the back-end and the front-end services. We are also passing the back-end service reference into the front-end service, so we can later do the service discovery for its address resolution:

```cs
var builder = DistributedApplication.CreateBuilder(args);

var apiService = builder
    .AddProject<Projects.FoodDelivery_ApiService>("apiservice");

builder.AddProject<Projects.FoodDelivery_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WithReference(apiService);

builder.Build().Run();
```

With the solution structured, we can now focus on the core of our application: the `FoodDelivery.ApiService` project. This back-end service has two primary responsibilities:

1. Host a SignalR hub for real-time communication
2. Simulate a stream of location updates.

Our first step is to create the SignalR hub.

### 4.3.1 Setting up a SignalR hub

The project that represents the back-end service is called `FoodDelivery.ApiService`. The project doesn't have any additional NuGet dependencies since SignalR is already included in the ASP.NET Core SDK.

We already briefly mentioned the concept of the SignalR hub. Listing 4.1 shows an example of a SignalR hub inside our back-end service, which can be found in the `LocationHub.cs` file in the `FoodDelivery.ApiService` project.

##### Listing 4.1 SignalR hub for a food location tracking

```cs
using Microsoft.AspNetCore.SignalR;

namespace FoodDelivery.ApiService;

public class LocationHub : Hub
{
    public async Task UpdateLocation(
        double latitude,
        double longitude)
    {
        await Clients.All.SendAsync(
            "ReceiveLocationUpdate",
            latitude,
            longitude);
    }
}
```

For those of you who are new to SignalR, here's the breakdown of the code.

The class, `LocationHub`, inherits from the `Hub` base class, which comes from the `Microsoft.AspNetCore.SignalR` namespace. We called the class `LocationHub` because its primary purpose is to update the location of the delivery driver. To make it obvious that the class represents a SignalR hub, it has the `Hub` suffix in the name.

Our hub class has a method called `UpdateLocation()`. This method takes two parameters representing the latitude and the longitude. This method can be invoked remotely by any connected clients.

Inside this method, we are invoking the `SendAsync()` method on all connected clients. With SignalR, we can send messages to specific clients too. However, to keep the matter simple for demonstration purposes, any connected client will receive the message with our setup.

Inside this method invocation, the first parameter is a string with the value of `ReceiveLocationUpdate`. This is the name of the event handler on a connected client. It's the event handler with this specific name that will be invoked remotely on the clients when we call the `SendAsync()` method on the server. The remaining parameters of the `SendAsync()` method are the parameters that will be passed to the client. We will see how this works on the client side later in this chapter.

To make this hub work, we will need to register it. This is what we'll do next.

### 4.3.2 Registering a SignalR hub

If we open the `Program.cs` file of the `FoodDelivery.ApiService` project, we have the following line that registers all the SignalR dependencies:

```cs
builder.Services.AddSignalR();
```

Then, we will also need to associate the hub with an HTTP endpoint. This is how it's done:

```cs
app.MapHub<LocationHub>("/locationHub");
```

In this example, **/locationHub** is an arbitrary URL path relative to the address of the service. For example, if our service is hosted at `example.com`, the above path would point to the following address:

```cs
example.com/locationHub
```

The path name can be anything, but we gave our path a name that can easily identify its association with the `LocationHub` class.

Our SignalR hub is now fully registered. Next, we will add some logic to the application that will simulate the periodic change in location. We will do so via a background service.

### 4.3.3 Simulating location updates

In our project, we have a class called `LocationUpdater`. We will register it as a background service. So, the signature of the class will be as follows:

```cs
using Microsoft.AspNetCore.SignalR;

namespace FoodDelivery.ApiService;

public class LocationUpdater(
    IHubContext<LocationHub> locationHub) :
    BackgroundService
{
}
```

You may have noticed that we are injecting an implementation of a generic `IHubContext` interface that points to the `LocationHub` type. This type allows us to interact with the SignalR clients connected to our hub from outside the hub itself. We don't need to do anything special to register it. The code we previously went through in the `Program.cs` file already registers all the required SignalR dependencies, including the implementation of the `IHubContext` interface.

Next, we have the following method:

```cs
private async Task UpdateLocation(
    double latitude,
    double longitude,
    CancellationToken cancellationToken)
{
    await locationHub.Clients.All.SendAsync(
        "ReceiveLocationUpdate",
        latitude,
        longitude,
        cancellationToken);
}
```

As we can see, the syntax for invoking event handlers on the connected clients is pretty much the same as we had it inside the `LocationHub` class. We just need to refer to the `Clients` property of the `locationHub` object.

Now, let's complete the class by adding the method that will automatically execute by the runtime in the background:

```cs
protected async override Task
    ExecuteAsync(
        CancellationToken cancellationToken)
{
    await Task.Delay(5000, cancellationToken);
    await UpdateLocation(
        51.5074, -0.1276, cancellationToken);

    await Task.Delay(5000, cancellationToken);
    await UpdateLocation(
        51.5074, -0.13, cancellationToken);

    await Task.Delay(5000, cancellationToken);
    await UpdateLocation(
        51.508, -0.14, cancellationToken);
}
```

As we can see, we send three location updates to the SignalR clients with delays in between. All we have to do now is register this class as a background service. We are doing so via the following code in the `Program.cs` file:

```cs
builder.Services.AddSingleton<LocationUpdater>();
builder.Services.AddHostedService(
    sp => sp
        .GetRequiredService<LocationUpdater>());
```

Now that our back-end is in place to simulate and transmit location data, our work is half done. We will now build the user-facing portion of the application, the `FoodDelivery.Web` project . Its purpose is to connect to the back-end service and translate the raw coordinate data into a dynamic marker on an interactive map.

## 4.4 Building the Front-end Map UI

Let's now open the `FoodDelivery.Web` project. The first thing we need to do is add the SignalR client library. While server-side SignalR components are automatically included with ASP.NET Core, the client-side components need to be explicitly installed. We will need to install the following NuGet package to enable a SignalR client:

**Microsoft.AspNetCore.SignalR.Client**

Next, we will add some JavaScript that will load the OpenLayers map and handle location updates from the server. We will create a **js** folder inside the **wwwroot** folder and create a file inside it called `site.js`.

Let's now see how this file is populated. First, we will declare the following variable. This is a global variable, which means that we will have access to the map object from any JavaScript function:

```cs
var map = null;
```

Next, we will have the following function that will initialize the map:

```cs
window.initializeMap = () => {
    map = new ol.Map({
        target: 'map',
        layers: [
            new ol.layer.Tile({
                source: new ol.source.OSM()
            })
        ],
        view: new ol.View({
            center: ol.proj.fromLonLat([-0.1276, 51.5074]),
            zoom: 12
        })
    });
}
```

The first thing we do is instantiate the `map` variable. We are doing so by invoking the `Map()` method of the `ol` object. This object comes from the OpenLayers reference library which we will add later.

We set the map layer which is what we need to do to display the map. In our example, we use OSM as the source, which stands for OpenStreetMap. This is an open-source map of city streets.

Next, we are setting our view. In our example, we are using the latitude and longitude coordinates of London. We also use the 12x zoom. Essentially, when the map loads, we will see the streets of London close up.

Next, we will add the following variable to our JavaScript file:

```cs
window.markerLayer = null;
```

This variable will represent the map layer containing the location marker on the map. Every time we receive the new coordinates of the delivery driver's location, the layer will be reset and the new marker will be created. This is why we are storing it in a global variable.

Finally, we have the following function:

```cs
window.addMarker = (lat, lon) => {
};
```

The function is invoked with the parameters representing the latitude and the longitude of the new location. Let's now populate it with the logic. The first thing we will insert is the following code that will remove the existing marker from the map:

```cs
if (window.markerLayer) {
    window.map.removeLayer(window.markerLayer);
}
```

Next, we will create the new marker based on the coordinates provided:

```cs
const marker = new ol.Feature({
    geometry: new ol.geom.Point(
        ol.proj.fromLonLat([lon, lat]))
});
```

We will make sure that the marker is clearly visible by applying appropriate styling to it:

```cs
const markerStyle = new ol.style.Style({
    image: new ol.style.Circle({
    radius: 10, // Radius of the circle in pixels
    fill: new ol.style.Fill({
        color: 'rgba(255, 0, 0, 0.8)'
    }), // Fill color (red with 80% opacity)
    stroke: new ol.style.Stroke({
        color: 'black',
        width: 2 }) // Optional stroke (black border)
    })
});
```

Next, we will apply the style to the marker:

```cs
marker.setStyle(markerStyle);
```

After this, we will create the vector source for the marker that will allow us to display it on the map:

```cs
const vectorSource = new ol.source.Vector({
    features: [marker]
});
```

Next, we will create a vector layer from the vector source:

```cs
window.markerLayer = new ol.layer.Vector({
    source: vectorSource
});
```

Finally, we will add the vector layer to the map:

```cs
window.map.addLayer(window.markerLayer);
```

Our JavaScript for updating the location is complete. Now, let's register all the appropriate JavaScript and CSS dependencies in the application.

### 4.4.1 Registering front-end dependencies

If we open the `App.razor` file in the `Components` folder, this is where we will have our front-end dependencies registered.

First, we will have this HTML element in the `head` tag that will pull the OpenLayers JavaScript library from a content delivery network (CDN):

```cs
<script src="https://cdn.jsdelivr.net/npm/ol@v10.3.1/dist/ol.js"></script>
```

Then, we will have the associated stylesheet in the `head` tag too:

```cs
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/ol@v10.3.1/ol.css">
```

The reference to our custom JavaScript file that we added goes immediately before the Blazor JavaScript library inside the `body` tag, like so:

```cs
<script src="js/site.js"></script>
<script src="_framework/blazor.web.js"></script>
```

Before we go, there's just another thing we need to do inside the file. By default, the Blazor server app provided in the Aspire template uses a static server rendering mechanism. While this mode of rendering makes the UI load faster, it has some disadvantages. The main disadvantage is that we won't be able to invoke JavaScript code from inside Blazor code.

To fix this, we will need to make sure that our Blazor components render dynamically. To do so, we will add the following attribute to the `HeadOutlet` and the `Routes` element references inside the `App.razor` file:

```cs
@rendermode="InteractiveServer"
```

The `HeadOutlet` element should now look like this:

```cs
<HeadOutlet @rendermode="InteractiveServer" />
```

This is what the Routes element will look like:

```cs
<Routes @rendermode="InteractiveServer" />
```

With our front-end dependencies registered and the interactive render mode enabled, we have laid the necessary groundwork. Now we can proceed to build the Razor component that will host our map and handle the real-time updates.

### 4.4.2 Building the interactive UI

Before we start building the UI, we need to add the class with an extension method shown in Listing 4.2. To add this class, we can create the Extensions folder in the `FoodDelivery.Web` project and create the `HubConnectionExtensions.cs` file inside it.

##### Listing 4.2 Extension class for SignalR service discovery

```cs
using Microsoft.AspNetCore.SignalR.Client;

namespace FoodDelivery.Web.Extensions;

public static class HubConnectionExtensions
{
    public static IHubConnectionBuilder WithUrl(
        this IHubConnectionBuilder builder,
        string url,
        IHttpMessageHandlerFactory clientFactory)
    {
        return builder.WithUrl(
        url, options =>
        {
            options.HttpMessageHandlerFactory =
                _ => clientFactory.CreateHandler();
        });
    }
}
```

This extension method is used by the SignalR connection builder. Remember that we are running an Aspire app, and the back-end we need to connect to is located in a separate service. At the time of writing, service discovery doesn't automatically work with SignalR; therefor,e we will need to know the IP address of the back-end service if we want to connect to the hub.

However, there's a better way. All we have to do is pass an instance of `IHttpMessageHandlerFactory`. We then associate the `CreateHandler()` method on this instance with the `HttpMessageHandlerFactory` property of the SignalR connection options. That's all we have to do. Now, if the URL that we pass into the builder refers to one of the named services hosted by Aspire, the service discovery will work correctly.

The question that you may ask is how do we register an instance of the `IHttpMessageHandlerFactory` type. Well, it's simple. All we have to do is execute the following code inside `Program.cs`:

```cs
builder.Services.AddHttpClient();
```

Let's now open the `Home.razor` file that represents our homepage. Its content starts with the following directives:

```cs
@page "/"

@using FoodDelivery.Web.Extensions
@using Microsoft.AspNetCore.SignalR.Client

@inject IJSRuntime JSRuntime
@inject IHttpMessageHandlerFactory ClientFactory
```

We are injecting an instance of the `IJSRuntime` type because it allows us to invoke JavaScript from the C# code. The concrete implementation is mapped automatically by the Blazor setup code. The `ClientFactory` is the `IHttpMessageHandlerFactory` service we already covered.

Next, we will have the following element:

```cs
<div id="map" style="width: 100%; height: 400px;"></div>
```

Next, we will add the following block that will contain our C# code:

```cs
@code {
    private HubConnection? hubConnection;

    protected override async Task OnInitializedAsync()
    {
        hubConnection = new HubConnectionBuilder()
            .WithUrl("https://apiservice/locationHub",
                ClientFactory)
            .Build();
    }
}
```

Here, we create an instance of a SignalR connection and configure it to connect to the hub endpoint on the server. Please note that we have **apiservice** in the URL. This is because we are executing the `WithUrl()` extension method we previously added. It will use service discovery and will resolve the actual address of the API service.

Our next step would be to add the following lifecycle event method override:

```cs
protected override async Task
    OnAfterRenderAsync(bool firstRender)
{
    if (firstRender)
    {
        await JSRuntime
            .InvokeVoidAsync("initializeMap");

        hubConnection?.On<double, double>(
            "ReceiveLocationUpdate",
            async (lat, lon) =>
            {
                await InvokeAsync(async () =>
                {
                    await JSRuntime.InvokeVoidAsync(
                        "addMarker",
                        lat,
                        lon);
                    StateHasChanged();
                });
            });

        await hubConnection?.StartAsync();
    }
}
```

This lifecycle event method executes automatically after the page has finished rendering. It's important for us to wait for the rendering to finish before we try to update the map. This is why we don't establish the physical SignalR connection until the page is ready.

Please note that this lifecycle event method would never execute if we left the static server-side rendering mode. This is why we made those changes in the `App.razor` earlier.

The first thing we do once the page has been rendered is invoke the `initializeMap` JavaScript function. This will initialize the map and make it display on the page.

We then associate some logic with the `ReceiveLocationUpdate` SignalR event handler. When we receive the updated coordinates from the server, we invoke the `addMarker` JavaScript function with these parameters. Please note that we are doing this inside the `InvokeAsync()` method to make sure the logic is associated with the UI thread. We are also invoking `StateHasChanged()` after executing the update to make sure the UI is partially re-rendered.

Finally, we establish the SignalR connection by calling the `StartAsync()` method on the `hubConnection` object.

If we launch the application and navigate to the Blazor app, we should see the map and it will take no time for a marker to appear on it, as Figure 4.1 shows.

##### Figure 4.1 Displaying the marker on the map upon receiving the location update

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/04__image001.png)

With a live marker now updating on your map, you have successfully built a complete, real-time distributed application with .NET Aspire. You've seen firsthand how to connect a back-end data source with a front-end UI using SignalR and how to leverage Blazor's JavaScript interop to control an interactive map.

Later in the book, we will take these skills to the next level. We will build a more complex e-commerce platform, demonstrating how .NET Aspire can orchestrate an even wider range of components in a sophisticated, multi-service architecture.

## 4.5 Summary

* In this chapter, we've built a fully interactive map where a user interface persistently connected to the back-end server can receive updated locations.
* The persistent connection is managed by SignalR, which is a library built into ASP.NET Core that facilitates two-way real-time communication between the client and the server.
* The location is displayed as a marker on an OpenLayers map, which can interact with JavaScript.
* An important point to remember is that, in order for Blazor to manage interactive map updates, it needs to render in an interactive mode.
* Interactive updates of an OpenLayers map in Blazor can be managed via Blazor JavaScript interop functionality.
* Any updates to the UI from the Blazor code can only be made after the Razor component has been fully rendered.

