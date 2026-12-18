## Building Generative AI Features with Microsoft.Extensions.AI, Microsoft Agent Framework, and Ollama

In the previous chapter, we deployed the eShop Aspire application to Azure Container Apps and verified that its microservices, backing services, and communication flows worked successfully in a cloud environment. With the core distributed application now in place, we are ready to extend it with **generative AI** capabilities powered by **large language models** (**LLMs**).

In this chapter, we will use **Microsoft.Extensions.AI** to integrate LLM-based chat and semantic search capabilities into the eShop microservices. `Microsoft.Extensions.AI` provides a unified abstraction layer for working with AI services through interfaces such as `IChatClient` and `IEmbeddingGenerator`, allowing the application to remain largely independent of a specific model provider. We will also use **Microsoft Agent Framework**, the successor to Semantic Kernel, together with Aspire integrations such as `CommunityToolkit.Aspire.OllamaSharp` to connect LLM capabilities to the existing microservice architecture.

For local development, we will integrate **Ollama** and run an LLM such as Llama 3.2 locally, while the same abstractions can support cloud-hosted models when required. This provider-agnostic approach allows us to change the underlying LLM provider without rewriting the application's business logic, while giving us greater flexibility over cost, privacy, and deployment.

Building on this foundation, we will develop a customer-support **Q&A** capability that allows users to ask product-related questions and receive LLM-generated responses. We will also introduce **embeddings** and **vector storage** to support semantic product search and related retrieval scenarios. Finally, we will integrate these AI capabilities into the Blazor frontend so that users can interact with them directly from the eShop application.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_1.png)<br>
**Figure 13.1 – Architecture diagram showing WebApp, Catalog, and Basket microservices with AI backing services (Ollama, Microsoft Agent Framework, vector database) for QnA, support, and semantic search scenarios**

In this chapter, we'll be covering the following topics:

* Fundamentals and capabilities of large language models
* Running LLMs locally with Ollama
* Using AI services as cloud-native backing services
* Ollama integration in Aspire
* Downloading and managing LLMs in Ollama containers
* Consuming Ollama from the Catalog microservice
* Using Microsoft.Extensions.AI for provider-independent AI integration
* Registering the Ollama chat client
* Developing the AI-powered product support service
* Exposing and testing the AI support endpoint
* Integrating AI-powered support into the Blazor application
* Testing the Blazor AI support feature

# Fundamentals and capabilities of large language models

**LLMs** represent some of the most advanced AI systems available today. They are trained on massive amounts of text data from books, websites, research papers, conversations, and so on, enabling them to understand and generate human-like text. They can also interact with users in natural language, making them central to applications such as AI chatbots, content creation tools, translation services, and other intelligent language systems.

At their core, LLMs are specialized machine learning models designed to work with human language at a very large scale. Some models contain billions or even trillions of **parameters**, which allow them to capture complex patterns in language and perform a wide range of tasks. These tasks include text generation, summarization, question answering, translation, and complex dialogue management.

So, why are these models considered "large"?

The term "large" in large language models refers to both the size of the model in terms of the number of parameters and the breadth of the training data. These models are trained using billions of parameters, which are internal settings adjusted during training to improve language understanding. With billions or trillions of parameters, LLMs have an extensive capacity to store knowledge and understand context. This enormous scale allows them to produce accurate, contextually aware responses, making them highly effective for language-based tasks.

For example, GPT-3, one of the most well-known LLMs, has 175 billion parameters. The larger the number of parameters, the more complex and nuanced the model's understanding of language becomes. However, there is a trade-off: larger models require more computational resources to train and run, making them more expensive to operate. This trade-off makes the choice of where and how to run an LLM especially important. For development and experimentation, one option is to run models locally, which brings us to Ollama.

# Running LLMs locally with Ollama

Ollama enables you to run LLMs and **small language models** (SLMs) directly on your local machine without relying on cloud-hosted inference. By keeping model execution local, Ollama allows you to build AI applications without sending data to external cloud services. This can improve privacy, support offline use, reduce dependence on cloud infrastructure, and give you greater control over how your AI models are hosted and managed.

Ollama provides a wide selection of pre-built models for tasks such as conversational AI, code generation, creative work, and domain-specific applications. You can browse available models such as Llama 3.2, Llama 3.1, Gemma 2, Qwen, Phi, and Mistral, each offering different parameter sizes and capabilities.

For conversational applications, models such as Llama, Gemma, Qwen, Phi, and Mistral can support chat-based interactions. For code generation, models such as CodeGemma and Code Llama can assist with tasks such as generating code snippets and debugging. Ollama also supports models intended for creative, multimodal, and domain-specific use cases. Its model library therefore gives you the flexibility to select a model according to the requirements of your application.

Running models locally with Ollama can provide several benefits, including offline capability, greater control over data privacy, reduced reliance on cloud-based inference, and potentially lower cloud costs and latency. These characteristics make Ollama useful for scenarios such as software development, customer-support applications, educational tools, and creative workloads.

# Using AI services as cloud-native backing services

Running models locally is useful during development, but in a distributed application, we also need to consider how AI capabilities fit into the broader architecture. In cloud-native systems, traditional *backing services* such as databases, message brokers, and distributed caches provide storage, communication, and scalability. AI-powered applications can extend this backing-service pattern by treating LLMs and **vector databases** as additional services that provide intelligence, semantic understanding, and retrieval capabilities.

By integrating LLMs and vector databases in this way, you can introduce capabilities such as summarization, classification, chat-based Q&A, **similarity search**, and knowledge retrieval into your microservices architecture. LLMs provide language-based understanding and generation, while vector databases support **semantic search** and retrieval based on similarity. Together, these services can support scenarios such as automated customer support, recommendations, semantic search, and **retrieval-augmented generation**.

# Ollama integration in Aspire

With Ollama established as an AI backing service, the next step is to integrate it with the Aspire application so that its capabilities can be consumed by the existing microservices.

Ollama enables you to host LLMs such as Llama 3.2 locally within your Aspire microservices architecture. By integrating Ollama as a backing service, you can make AI capabilities such as Q&A and embedding generation available to your microservices through Aspire-managed configuration, references, and environment variables.

To integrate Ollama hosting with your Aspire solution, begin by installing the required package into your AppHost project. The package is `CommunityToolkit.Aspire.Hosting.Ollama`, and it provides the necessary extension methods for Ollama **container orchestration**.

1. Open your solution and navigate to the AppHost project.
2. Right-click on **Dependencies** and select **Manage NuGet Packages**.
3. Search for `CommunityToolkit.Aspire.Hosting.Ollama` and install it into your AppHost project.

After installation, verify the package reference by opening your project file. You should see the following line included:

```csproj
<PackageReference Include="CommunityToolkit.Aspire.Hosting.Ollama" Version="13.4.0" />
```

This package extends Aspire with Ollama hosting support, allowing you to use the `builder.AddOllama` extension method to add an Ollama resource to your distributed application.

Before configuring the resource, choose the model you want to run. You can browse the available models on the Ollama website and review their sizes and capabilities. In this example, we will use Llama 3.2, which is a small model requiring only 2 GB of space.

Next, open the AppHost project's `Program.cs` file and add the Ollama configuration in the *backing-services* section, before the project definitions. The following code adds the Ollama resource and configures the Llama 3.2 model:

```cs
var ollama = builder
    .AddOllama("ollama", 11434)
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent)
    .WithOpenWebUI();
var llama = ollama.AddModel("llama3.2");
```

* The `AddOllama` method declares an Ollama resource named `"ollama"` on port `11434`, which is the default port for Ollama. Specifying the port number ensures that you know exactly where the Ollama service is listening. If you omit this, Aspire might assign a random port, which can complicate integration.
* The `WithDataVolume` extension method provides persistent storage for Ollama data, allowing you to store the Llama 3.2 model inside the Ollama container.
* The `WithLifetime(ContainerLifetime.Persistent)` option ensures the container's data persists across restarts.
* The `WithOpenWebUI` extension method adds an Open WebUI container alongside the Ollama resource, providing a browser-based interface for interacting with and managing the available models.
* The `AddModel("llama3.2")` method adds Llama 3.2 as a model resource and ensures that the model is downloaded and made available to the Ollama resource.

Once Ollama and the Llama model are configured, you can reference them from other microservices. For example, to connect the Catalog microservice to the Llama model, add a reference using the `WithReference` keyword and the `llama` variable:

```cs
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WithReference(rabbitmq)
    .WithReference(llama)
    .WaitFor(catalogDb)
    .WaitFor(rabbitmq)
    .WaitFor(llama);
```

Adding the reference to the Llama model automatically injects environment variables, including the connection string for the Ollama Llama model, into the Catalog microservice. The `WaitFor(llama)` ensures that the Ollama container with the Llama model is fully up and running before the Catalog microservice starts.

This integration pattern allows your microservices to access LLMs as **backing services**, making AI-powered capabilities available throughout your distributed application. With the Ollama resource and Llama 3.2 model now defined in `AppHost`, the next step is to start the environment and allow Ollama to download the model locally.

# Downloading and managing LLMs in Ollama containers

When you start the Aspire application for the first time, Ollama downloads the Llama 3.2 model into its container. You can monitor the download and model status through the **Aspire dashboard**. Once the download completes, the model becomes available for use by the microservices that reference it.

To start the download and setup process, Right-click the `AppHost` project in your solution and set it as the startup project. **Run** the application, making sure that Docker Desktop is running in the background.

Once the application starts, the Aspire dashboard displays the resources and projects defined in `AppHost`. The Ollama container starts first, followed by the download of the Llama 3.2 model.

You can monitor the Ollama container and model download status in the **Resources** view of the Aspire dashboard.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_2.png)<br>
**Figure 13.2 – Ollama container and model download status**

To view the download progress in more detail, select the `ollama‑llama3‑2` resource. The resource details show the current download status and percentage.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_3.png)<br>
**Figure 13.3 – ollama-llama3-2 download progress**

As the download continues, the displayed percentage increases until the model has been downloaded completely.

The first download might take several minutes, depending on your network connection. Because the Ollama resource is configured with `WithDataVolume()`, the downloaded model data is persisted locally. On subsequent starts, the model can be reused from the **persistent volume** instead of being downloaded again.

After the download completes, you can connect to the Llama model from your Catalog microservice. To do this, check the environment variables for the Catalog microservice, where you will find the connection string for Ollama, including the model name `llama3.2`. This connection string is injected by Aspire when you added the reference for the Llama 3.2 model.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_4.png)<br>
**Figure 13.4 – Ollama connection string**

The value of the connection string includes an **endpoint** definition, which specifies the Ollama host address (`localhost`) and the port number defined in the AppHost, as well as the model name (`llama3.2`). This endpoint allows your Catalog microservice to communicate with the Llama model to send prompts or queries and receive responses for AI-driven features.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_5.png)<br>
**Figure 13.5 – Value of the connection string**

Because the Ollama resource also uses `WithOpenWebUI()`, the Aspire application includes a browser-based Open WebUI (`ollama‑openwebui`) for interacting with the available models. You can open this interface from the corresponding endpoint in the Aspire dashboard. From the interface, select the latest model (**Llama 3.2**), and send a test prompt such as:

```http
What are the microservices?
```

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_6.png)<br>
**Figure 13. 6 – WebUI showing test prompt with response**

Receiving a response confirms that the Llama 3.2 model has been downloaded successfully and is running through Ollama.

With the model running and available to the Catalog microservice, the next step is to add the client-side integration that allows Catalog to consume the Ollama service from application code.

# Consuming Ollama from the Catalog microservice

To integrate the Ollama client into your Aspire solution, you will need to add the necessary package to your Catalog microservice so they can consume AI services for tasks like semantic search and chat-based interactions with the LLM.

Open Visual Studio and navigate to your Catalog microservice project, go to **Dependencies** and select **Manage NuGet Packages. Search** for `CommunityToolkit.Aspire.OllamaSharp` and install the package. You may choose to install a pre-release version if available, but here you proceed with the stable version.

After installation, the package simplifies communication with the Ollama service by using the connection information provided by Aspire for the configured Llama 3.2 model.

The following code shows the updated `.csproj` file for your Catalog microservice, including the new package reference:

```csproj
<Project Sdk="Microsoft.NET.Sdk.Web">
<PropertyGroup>
<TargetFramework>net10.0</TargetFramework>
<Nullable>enable</Nullable>
<ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
<ItemGroup>
<PackageReference Include="Aspire.Npgsql.EntityFrameworkCore.PostgreSQL" Version="13.5.4" />
<PackageReference Include="CommunityToolkit.Aspire.OllamaSharp" Version="13.4.0" />
<PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="10.0.12">
<PrivateAssets>all</PrivateAssets>
<IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
</PackageReference>
</ItemGroup>
<ItemGroup>
<ProjectReference Include="..\ServiceDefaults\ServiceDefaults.csproj" />
</ItemGroup>
</Project>
```

The OllamaSharp integration works with `Microsoft.Extensions.AI`, which provides common **abstractions** for interacting with AI services. Before registering the Ollama chat client, it is useful to understand how these abstractions help separate your application logic from a specific AI provider.

# Using Microsoft.Extensions.AI for provider-independent AI integration

To understand how you can integrate generative AI into your Aspire application, you need to become familiar with the `Microsoft.Extensions.AI` library. This library provides a unified set of abstractions that allow you to build AI-powered solutions without being tied to a specific service provider.

`Microsoft.Extensions.AI` acts as an *abstraction layer* between your Aspire application and different AI services. Instead of writing application code directly against a provider-specific **API**, you can work with common interfaces such as `IChatClient` and `IEmbeddingGenerator`.

The following diagram illustrates the structure of `Microsoft.Extensions.AI` and how it fits into your application architecture.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_7.png)<br>
**Figure 13.7 – Architecture of Microsoft.Extensions.AI, showing application code working through common AI abstractions with different underlying AI services and providers**

By using these abstractions, you can implement features such as chat-based question answering, embedding generation for semantic search, and **tool calling** for AI-driven API integration in a consistent way across different LLM providers.

For example, the `IChatClient` interface allows you to select a chat client according to the environment. A local environment might use an Ollama client, while another environment could use a cloud-hosted AI client, with the calling code continuing to work through the same interface:

```cs
IChatClient client =
environment.IsDevelopment
? new OllamaChatClient(...)
: new AzureAIInferenceChatClient(...);
var response = await client.GetResponseAsync(messages, options, cancellationToken);
```

This approach allows you to keep your application flexible and future-proof, making it easy to change providers as your requirements evolve.

For this application, we will use the Ollama chat client during local development and register it with the Catalog microservice.

# Registering the Ollama chat client

To complete the client integration for your Catalog microservice, you need to register the `OllamaSharp` chat client using `Microsoft.Extensions.AI`. This step connects your Catalog microservice to the LLM module, allowing you to use the `IChatClient` interface in your business classes for AI-driven features.

First, make sure that you have added the required NuGet package to the Catalog microservice project. The following entry in the `.csproj` file confirms that the `CommunityToolkit.Aspire.OllamaSharp` package is installed:

```csproj
<PackageReference Include="CommunityToolkit.Aspire.OllamaSharp" Version="13.4.0" />
```

In the Catalog microservice, register the `OllamaSharp` chat client in `Program.cs` before building the application:

```cs
builder.AddOllamaSharpChatClient("ollama-llama3-2");
```

The connection name must exactly match the Ollama model resource name exposed by the AppHost. In this application, that name is `ollama‑llama3‑2`, which identifies both the Ollama resource and the `Llama 3.2` model. Using only `ollama` will not resolve the model-specific connection information and will result in an exception.

Your `Program.cs` file in the Catalog microservice should now include the chat client registration as shown here: :

```cs
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<ProductDbContext>(connectionName: "catalogdb");
builder.Services.AddScoped<ProductService>();
builder.Services.AddMassTransitWithAssemblies(Assembly.GetExecutingAssembly());
builder.AddOllamaSharpChatClient("ollama-llama3-2");
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
app.UseMigration();
app.MapProductEndpoints();
app.UseHttpsRedirection();
app.Run();
```

Once you have registered the OllamaSharp chat client, you can inject the `IChatClient` interface into your business service classes using dependency injection.

You are now ready to implement AI-driven business logic in your product AI service class using the registered chat client.

# Developing the AI-powered product support service

To develop the business logic for AI-powered product support, create a `ProductAIService` class in the business layer. This class uses the `IChatClient` interface to provide chat-based customer support and Q&A capabilities while preserving the *layered architecture* that separates domain models, data access, business services, and presentation endpoints.

Within `ProductAIService`, inject `IChatClient`, send the user's query to the LLM, and return the generated response. Let's begin:

1. Create a new file named `ProductAIService.cs` under the `Services` folder in your Catalog microservice.
2. Define the `ProductAIService` class and inject `IChatClient` through its primary constructor:

   ```cs
   using Microsoft.Extensions.AI;
   namespace Catalog.Services;
   public class ProductAIService(IChatClient chatClient)
   {
   }
   ```

3. Implement the `SupportAsync` method, which will handle incoming user queries and interact with the AI model:

   ```cs
   public async Task<string> SupportAsync(string query)
   {
       var systemPrompt = """
       You are a useful assistant.
       You always reply with a short and funny message.
       If you do not know an answer, you say 'I don't know that.'
       You only answer questions related to outdoor camping products.
       For any other type of questions, explain to the user that you only answer outdoor camping products.
       At the end, Offer one of our products: Hiking Poles-$24, Outdoor Rain Jacket-$12, Outdoor Camping Tent-$120.
       Do not store memory of the chat conversation.
       """;
       var chatHistory = new List<ChatMessage>
       {
           new ChatMessage(ChatRole.System, systemPrompt),
           new ChatMessage(ChatRole.User, query)
       };
       var resultPrompt = await chatClient.GetResponseAsync(chatHistory);
       return resultPrompt.Text;
   }
   ```

   The method begins by defining a *system prompt* that limits the assistant to questions about outdoor camping products and specifies that responses should be short and humorous. It then builds a chat history containing the system prompt and the user's query, and passes these messages to the injected `IChatClient` through `GetResponseAsync`. The generated response is returned as a string, ready to be exposed through an endpoint or minimal API.

The completed service therefore looks like this:

```cs
using Microsoft.Extensions.AI;
namespace Catalog.Services;
public class ProductAIService(IChatClient chatClient)
{
    public async Task<string> SupportAsync(string query)
    {
        var systemPrompt = """
        You are a useful assistant.
        You always reply with a short and funny message.
        If you do not know an answer, you say 'I don't know that.'
        You only answer questions related to outdoor camping products.
        For any other type of questions, explain to the user that you only answer outdoor camping products.
        At the end, Offer one of our products: Hiking Poles-$24, Outdoor Rain Jacket-$12, Outdoor Camping Tent-$120.
        Do not store memory of the chat conversation.
        """;
        var chatHistory = new List<ChatMessage>
        {
            new ChatMessage(ChatRole.System, systemPrompt),
            new ChatMessage(ChatRole.User, query)
        };
        var resultPrompt = await chatClient.GetResponseAsync(chatHistory);
        return resultPrompt.Text;
    }
}
```

This approach allows you to provide async AI-driven support logic in your microservice, using the abstractions provided by `Microsoft.Extensions.AI` and the Ollama-backed LLM.

Next, we have to register `ProductAIService` in the Catalog `Program.cs` file so that it can be resolved through dependency injection. Below the point where we registered `ProductService`, add the following:

```cs
builder.Services.AddScoped<ProductAIService>();
```

With the service registered, the next step is to expose its functionality through an HTTP endpoint.

# Exposing and testing the AI support endpoint

To expose an **HTTP** `GET` endpoint for AI-driven support queries, you need to add a new route to your `ProductEndpoints` class that injects the product AI service and delegates the query to it.

At the end of `ProductEndpoints.cs`, after the existing product endpoints, add a route that accepts a user query and delegates it to `ProductAIService`:

```cs
// Support AI
group.MapGet("/support/{query}", async (string query, ProductAIService service) =>
{
    var response = await service.SupportAsync(query);
    return Results.Ok(response);
})
    .WithName("Support")
    .Produces(StatusCodes.Status200OK);
```

This code defines a `GET` endpoint at `/support/{query}`. The endpoint receives the user-provided query as a route parameter and injects an instance of `ProductAIService`. Inside the handler, it calls `service.SupportAsync(query)` to generate an AI-powered response and returns the result with a `200 OK` status.

For example, if the user submits a query such as `"give me 1 outdoor activity"`, the endpoint forwards the query to `ProductAIService`, which sends it to the configured LLM and returns the generated response to the client.

To test the new support AI endpoint, open the `Catalog.http` file and navigate to the section where you define HTTP requests for testing the Catalog endpoints. Add a new request for the support endpoint:

```http
GET {{Catalog_HostAddress}}/support/give-me-1-outdoor-activity
Accept: application/json
```

Save the `Catalog.http` file after adding this request.

To run the test, follow these steps:

1. Right-click the `AppHost` project in **Solution Explorer** and select **Set as Startup Project**.
2. Run the project using **HTTPS** to start your Aspire environment.
3. Wait for all projects and backing services to start successfully.
4. In the `Catalog.http` file, send the `GET` request to the support endpoint.

The request is handled by the Catalog microservice, which passes the query to `ProductAIService`. The service then uses `IChatClient` to send the prompt to the Llama 3.2 model running through Ollama and returns the generated response. Pasted text

If the AI model takes longer than 20 seconds to respond, you might encounter a timeout exception. During local testing, you can remove or comment out the standard resilience configuration in your Service Defaults project to allow the request more time to complete.

You can also use the Aspire dashboard to verify that the integration is running correctly. In the **Resources** view, confirm that the Ollama resource, the Llama 3.2 model, and the Catalog microservice are all running.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_8.png)<br>
**Figure 13.8 – Aspire dashboard Resources view showing Ollama, ollama-llama3-2, Catalog, and the other application resources in the running state**

After sending the request from `Catalog.http`, the generated response appears in the HTTP client. For example, the model might return:

```markdown
"How about 'Rock Climbing'? It's an outdoor activity that gets your adrenaline pumping and offers a great workout."
```

You can further inspect the **Traces** view to examine the request flow from Catalog to Ollama and review the duration of the operation.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_9.png)<br>
**Figure 13.9 – Aspire dashboard Traces view showing a request to /products/support/{query} and the downstream call from Catalog to Ollama**

This confirms that the Catalog microservice can send requests to the locally hosted Llama 3.2 model and receive AI-generated responses.

With the backend integration working, we can now expose the same capability through the Blazor frontend.

# Integrating AI-powered support into the Blazor application

To make the AI support capability available to users, extend the Blazor WebApp with a dedicated support page. From this page, users can submit questions to the Catalog microservice, which forwards them to the Llama 3.2 model through `ProductAIService`.

This creates an end-to-end flow in which the user enters a question in the Blazor interface, the Catalog microservice processes it through the AI service, and the generated response is returned and displayed in the web app.

Begin by focusing on the `frontend` folder of your project and opening the web application. The first step is to update the API client to integrate with the Catalog microservice using an HTTP client. You will add a new method to the `CatalogApiClient` class to handle support queries. The existing client already retrieves products and product details:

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

Next, add a new method called `SupportProducts` to the `CatalogApiClient` class. This method takes a string query as a parameter, sends an HTTP `GET` request to the `/products/support/{query}` endpoint of the Catalog microservice, and returns the AI-generated string response.

The following code shows the addition of the `SupportProducts` method:

```cs
public async Task<string> SupportProducts(string query)
{
    var response = await httpClient.GetFromJsonAsync<string>($"/products/support/{query}");
    return response!;
}
```

This method enables your Blazor web application to send user queries to the Catalog microservice, which in turn interacts with the Ollama platform and returns the AI-generated support response.

Next, create a new Blazor component named `Support.razor` under the `Components/Pages` folder. The page defines the `/support` route, injects `CatalogApiClient`, accepts a question from the user, and displays the response returned by the Catalog microservice:

```razor
@page "/support"
@attribute [StreamRendering(true)]
@rendermode InteractiveServer
@inject CatalogApiClient CatalogApiClient
<PageTitle>Support</PageTitle>
<h1>Support</h1>
<p>Ask questions about our amazing outdoor products that you can purchase.</p>
<div class="form-group">
    <label for="query" class="form-label">Type your question:</label>
    <div class="input-group mb-3">
        <input type="text"
               id="query"
               class="form-control"
               @bind="queryTerm"
               placeholder="Enter your question" />
        <button id="btnSend"
                class="btn btn-primary"
                @onclick="DoSend"
                type="submit">
            Send
        </button>
    </div>
    <hr />
</div>
@if (response != null)
{
    <p><em>@response</em></p>
}
@code {
    private string queryTerm = default!;
    private string response = default!;
    private async Task DoSend(MouseEventArgs e)
    {
        response = "Loading...";
        await Task.Delay(500);
        response =
            await CatalogApiClient.SupportProducts(queryTerm);
    }
}
```

You begin building the support page by setting its route to `/support`, allowing users to navigate directly to it. The page also uses the `@attribute [StreamRendering(true)]` directive to enable streaming rendering and injects `CatalogApiClient` so that the client can call the `SupportProducts` method you created earlier.

The Razor markup defines the page title and provides a short description inviting users to ask questions about outdoor products. Within the main `div`, a form group contains a label and an input field bound to the `queryTerm` variable. When the user hits the **send** button, the `DoSend` method is triggered. Once the AI-generated answer is returned, it is displayed using the `response` variable below the form.

The code section defines two variables: `queryTerm`, which stores the user's question, and `response`, which stores the answer returned by the LLM. When `DoSend` runs, it first sets response to `"Loading..."`, briefly waits, and then calls `CatalogApiClient.SupportProducts(queryTerm)`. This sends the user's question to the Catalog microservice, which forwards it to the LLM through the AI service. The returned answer is then assigned to `response` and displayed on the page.

To make the support page accessible from the navigation menu, you update the `NavMenu.razor` file. You add a new navigation item that links to the support page, allowing users to easily find and use the AI-powered support feature:

```razor
<div class="nav-item px-3">
<NavLink class="nav-link" href="support">
<span class="bi bi-list-nested-nav-menu" aria-hidden="true"></span> Support
</NavLink>
</div>
```

With this addition, the support page appears in the navigation menu, enabling users to interact with the LLM through the Catalog microservice endpoints.

The **Support** option now appears in the application navigation. With the frontend wired to the Catalog endpoint, you can test the complete request path from the browser to the LLM.

# Testing the Blazor AI support feature

To test the integration of your Blazor web application's support page with the Catalog microservice for chat AI operations, you need to ensure that all required services are running and accessible.

To test the support page, follow these steps:

1. First, open Visual Studio.
2. Set the AppHost project as the startup project.
3. Run the application and ensure that Docker Desktop is running.
4. Wait until Ollama, the Llama 3.2 model, catalog, WebApp, and the required backing services are running.

You can monitor the startup process from the Aspire dashboard.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_10.png)<br>
**Figure 13.10 – Aspire dashboard showing Ollama, ollama-llama3-2, and other application resources starting**

Once all services are running, including Ollama and the Catalog microservice, open the WebApp endpoint.

The Blazor application should now include a **Support** option in its sidebar.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_11.png)<br>
**Figure 13.11 – Blazor web application home page with the Support menu in the left sidebar**

Select the **Support** menu item to open the support page. This page allows users to ask questions about outdoor products and interact with the LLM in chat mode.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_12.png)<br>
**Figure 13.12 – Blazor web application support page with a text input for user queries and a "Send" button**

To test the chat AI functionality, type a question in the input box, such as `"give me one outdoor activity."` Then, select the **Send** button.

The first request might result in a timeout exception, but the system will automatically retry and eventually receive a response from the LLM. For example, you might see a response like "get ready to pitch yourself into the adventure," that the LLM generates as a recommendation for an outdoor activity.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_13_13.png)<br>
**Figure 13.13 – LLM generating a response**

You can also inspect the **Traces** view in the Aspire dashboard to follow this request across the application. There, you can confirm the interaction between the frontend, Catalog microservice, and Ollama-backed LLM. Pasted text

# Summary

In this chapter, we established how to integrate generative AI capabilities into Aspire microservices using `Microsoft.Extensions.AI`, Ollama, and the `CommunityToolkit.Aspire.OllamaSharp` package. We began with the fundamentals of LLMs and explored how Ollama can be used to run models such as Llama 3.2 locally as AI backing services within the distributed application.

We then connected the Ollama-hosted model to the Catalog microservice and used the `IChatClient` abstraction from `Microsoft.Extensions.AI` to keep the application logic independent of a specific AI provider. Building on this integration, we created `ProductAIService`, defined a **system prompt** for product-related customer support, registered the service through **dependency injection**, and exposed an HTTP support endpoint that forwards user queries to the LLM and returns AI-generated responses.

Next, we integrated this chat support capability into the Blazor frontend by extending `CatalogApiClient`, creating a dedicated support page, and adding it to the application navigation. This gave users a complete end-to-end flow in which a question entered in the Blazor UI travels through the Catalog microservice to the Ollama-hosted Llama 3.2 model and the generated response is returned to the user. We also used the Aspire dashboard and traces to verify the interaction between the frontend, Catalog microservice, and Ollama service.

A key principle throughout the chapter was separating application logic from the underlying AI provider. By working through `Microsoft.Extensions.AI` abstractions such as `IChatClient`, the application can use a locally hosted Ollama model during development while retaining the flexibility to adopt other providers without rewriting the business logic.

With chat-based AI support now integrated into the eShop application, we have established the foundation for the next AI capability: semantic product search. In the next chapter, we will extend this architecture with vector embeddings and vector storage, use an **embedding model** to represent product information numerically, and compare traditional **keyword search** with semantic search that retrieves products based on the meaning of a user's query rather than exact text matches. We will then expose both search approaches through dedicated APIs and integrate them into the Blazor frontend so that users can switch between traditional and semantic search.

