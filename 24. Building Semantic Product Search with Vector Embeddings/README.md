## Building Semantic Product Search with Vector Embeddings

In the previous chapter, we extended the eShop application with generative AI by integrating Ollama and Llama 3.2 into the Catalog microservice through `Microsoft.Extensions.AI`. We used the `IChatClient` abstraction to build an AI-powered customer-support capability and exposed it through the Blazor frontend. With the application now able to generate natural-language responses, we can build on the same AI foundation to improve how users search for products.

In this chapter, we will move beyond traditional keyword matching and implement **semantic product search** using **vector embeddings** and **vector storage**. Instead of searching only for exact words in product names or descriptions, semantic search represents both product information and user queries as **numerical vectors**, allowing the application to retrieve products based on meaning and contextual similarity.

We will use an Ollama-hosted `all‑minilm` embedding model to generate vector embeddings and integrate it with the Catalog microservice. We will also use `Microsoft.Extensions.VectorData` to work with vector records through a consistent abstraction and create a `ProductVector` model that stores product metadata together with its embedding.

For the hands-on implementation, we will use the `CommunityToolkit.VectorData.InMemory` provider so that we can focus on the semantic-search workflow without introducing another external service. Because this provider works through the `Microsoft.Extensions.VectorData` abstractions, the same application design can later be adapted to a persistent **vector database** when durable or larger-scale vector storage is required.

Building on this foundation, we will implement both traditional keyword search and semantic search, expose them through separate Catalog endpoints, and integrate them into a Blazor search page that allows users to switch between the two approaches. By the end of the chapter, the eShop application will be able to retrieve products not only by the words users type, but also by the meaning behind their queries.

In this chapter, we'll be covering the following topics:

* Understanding semantic product search, **vector databases**, and embeddings
* Configuring the embedding model with Ollama
* Adding vector-search integrations to the Catalog microservice
* Creating the `ProductVector` model
* Implementing traditional and semantic product search
* Exposing and testing the search endpoints
* Integrating and testing search in the Blazor frontend

# Understanding semantic product search, vector databases, and embeddings

After adding AI-powered customer support in the previous chapter, the next step is to improve product discovery with semantic search. We will begin by establishing the concepts behind vector databases and vector embeddings before configuring the implementation with `Microsoft.Extensions.AI` and `Microsoft.Extensions.VectorData`.

At the heart of this approach are vector embeddings, which allow the application to compare products and queries based on meaning rather than exact wording. Semantic search uses these embeddings to determine how closely a user's query relates to the available product information.

In this chapter, Ollama hosts the `all‑minilm` embedding model, `Microsoft.Extensions.AI` generates the embeddings, and `Microsoft.Extensions.VectorData` provides the abstractions used to store and search product vectors.

Before looking more closely at how these embeddings are generated, it is useful to understand where they are stored and how they can be searched efficiently. This brings us to the role of vector databases. A vector database is a specialized database designed to store, manage, and query high-dimensional vectors. These vectors are numerical representations that capture the semantic meaning of data, such as text, images, or audio. A vector database indexes and stores vector embeddings for fast retrieval and **similarity search**, enabling you to search for information based on concepts or context rather than exact keywords. Traditional databases cannot capture these nuances in the same way, while vector databases are designed specifically for similarity-based retrieval.

The following figure shows where vector storage and the AI backing services fit within the eShop microservices solution, supporting customer support, semantic search, and related retrieval scenarios.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_14_1_docx.png)<br>
**Figure 14.1 – Architecture diagram showing WebApp, Catalog, and Basket microservices connected to AI backing services (Microsoft Agent Framework, Ollama, and vector storage) for Q&A, support, semantic search, and related retrieval scenarios**

With the role of vector storage in the wider architecture established, we can now look more closely at the concepts that make semantic search possible. We will first compare traditional and vector databases to understand why similarity-based retrieval requires a different approach to storing and searching data. We will then examine vectors and vector embeddings, including how they represent meaning and enable semantic comparisons between product information and user queries.

## Comparing traditional and vector databases

To understand how data storage and search have evolved, compare traditional databases with vector databases. Traditional databases store data in structured formats such as rows and columns. While they are effective for specific tasks, traditional databases fall short when you need to perform **semantic searches** and search based on the meaning of data rather than exact words.

In a traditional database, searching for "`laptop`" might retrieve only records containing the exact word "`laptop`." But a vector database could understand that "`notebook computer`" has the same meaning and include those results too. Instead of storing structured raw data such as strings or integers, vector databases store **unstructured data** such as documents, images, audio, and video by converting it into numerical **embeddings**. These are dense, high-dimensional vectors created using AI models, allowing the database to understand the relationship between pieces of data.

## Understanding vectors and vector embeddings

Vectors are a foundational concept in AI, allowing you to represent complex data such as text, images, or audio as compact numerical summaries that models can process.

A **vector** is a mathematical object that has both magnitude and direction, and it is typically represented as a list of numbers, for example: `[1.2, 3.4,‑0.8]`. In two-dimensional space, you can visualize a vector as an arrow pointing in a certain direction, but in AI, vectors often exist in high-dimensional space, which is harder to visualize but useful for computations.

Instead of describing an object like a fruit with words such as "round, orange, and sweet," you encode these features numerically in a vector, for example: `[roundness: 0.9, color: 0.8, sweetness: 0.7]`.

So, how do vectors relate to vector embeddings? A vector is a numerical representation made up of a sequence of values. A vector embedding is a vector generated by an embedding model to represent the characteristics or semantic meaning of data, such as text, images, or audio. In other words, all vector embeddings are vectors, but in AI, an *embedding* specifically refers to a vector whose values encode meaningful relationships in the original data.

Because embeddings capture these relationships numerically, semantically similar data tends to produce vectors that are positioned close together in the embedding space. This proximity allows applications to compare meaning rather than rely only on exact words or values.

To understand how vector embeddings are created, consider the following three-step process:

1. Start with raw data, such as a sentence, an image, or a sound file.
2. Pass the data through an AI embeddings model, such as a Transformer model.
3. The embedding model transforms the input into a vector embedding – a list of numbers representing the data's features and meanings.

For example, you can use the **OpenAI Tokenizer** tool ([https://platform.openai.com/tokenizer)](https://platform.openai.com/tokenizer%29) to see how a phrase such as "*artificial intelligence*" is divided into tokens and to view the total number of tokens it contains. The tool also shows the token IDs assigned to each token by the selected encoding.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_14_2_docx.png)<br>
**Figure 14.2 – OpenAI Tokenizer tool**

If you replace "*intelligence*" with another word, such as "*knowledge*," the tokenization changes for the modified part of the phrase, while tokens corresponding to unchanged text may remain the same. This illustrates how a model breaks text into units for processing. The token IDs themselves do not represent semantic similarity; they are identifiers for tokens.

Therefore, if two sentences have similar meaning, their embeddings will be close together in high-dimensional space.

Embeddings are important because they allow you to compare and analyze data based on semantic meaning, not just surface-level features. By encoding complex relationships between data points in hundreds or thousands of dimensions, embeddings enable AI to move beyond exact matches and understand synonymous relationships and contextual meanings. This means you can ***find similar vectors***: if two sentences have similar meaning, their embeddings will be close together in high-dimensional space.

As *Figure 14.**3* illustrates, embeddings for semantically similar words such as "cat" and "kitten" appear closer together, while less closely related terms appear farther apart.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_14_3_docx.png)<br>
**Figure 14.3 – Visualization of word embeddings showing similar words (cat, kitten) close together and others (dog, houses, man, woman, king, queen) at varying distances (Rozado D (2020) Wide range screening of algorithmic bias in word embedding models using large sentiment lexicons reveals underreported bias types. PLoS ONE 15(4): e0231189. <https://doi.org/10.1371/journal.pone.0231189>)**

We now have the conceptual foundation for semantic search: vector embeddings provide the numerical representations used to capture meaning, while vector storage enables those representations to be searched by similarity. The next step is to put these concepts into practice by configuring the embedding model that will generate vectors for both product information and user queries.

# Configuring the embedding model with Ollama

Now that you understand how embeddings support semantic similarity, the next step is to configure the embedding model that will be used by the eShop application. We will use the `all‑minilm` model through Ollama to generate vector representations of product data and user queries.

You can browse the available embedding models from the **Models** section on the Ollama website (<https://ollama.com/>). In the **Models** section, select **Embedding** to get the list of embedding models.

Select the `all‑minilm` model; you will see its details, including the command to pull the model:

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_14_4_docx.png)<br>
**Figure 14.4 – The all-minilm model details page on the Ollama website, showing model information and the ollama pull all-minilm command**

Copy the model name `all‑minilm` for use in your application configuration.

Next, verify that the Aspire AppHost project already includes the Ollama hosting integration. Open the project file and confirm that the `CommunityToolkit.Aspire.Hosting.Ollama` package is referenced:

```csproj
<PackageReference Include="CommunityToolkit.Aspire.Hosting.Ollama" Version="13.4.0" />
```

Before configuring the embedding model, make sure the AppHost project is set as the startup project. This ensures that running the solution starts the Aspire application model and all of the resources defined in AppHost.

To add the `all‑minilm` model to Ollama, open the AppHost `Program.cs` file and locate the existing Ollama resource, which already hosts the `Llama 3.2` chat model:

```cs
var ollama = builder
    .AddOllama("ollama", 11434)
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent)
    .WithOpenWebUI();
var llama = ollama.AddModel("llama3.2");
```

Add a new line to register the `all‑minilm` embedding model:

```cs
var embedding = ollama.AddModel("all-minilm");
```

This adds the `all‑minilm` embedding model to the same Ollama resource so that Aspire can download and manage it alongside the `Llama 3.2` chat model.

Next, update your Catalog microservice configuration to reference the embedding model. In the Catalog project registration, add `WithReference` and `WaitFor` for the embedding model:

```cs
var catalog = builder
    .AddProject<Projects.Catalog>("catalog")
    .WithReference(catalogDb)
    .WithReference(rabbitmq)
    .WithReference(llama)
    .WithReference(embedding)
    .WaitFor(catalogDb)
    .WaitFor(rabbitmq)
    .WaitFor(llama)
    .WaitFor(embedding);
```

This injects the environment variable for the connection string to the `all‑minilm` model, making it available to the Catalog microservice.

The connection string value for the `all‑minilm` embedding model is exposed in the following form:

```markdown
ConnectionStrings__ollama-all-minilm="Endpoint=http://localhost:11434;Model=all-minilm"
```

When you run the Aspire application, the Ollama resource automatically downloads the `all‑minilm` model. You can monitor the download progress in the **Aspire dashboard**. Because the model is relatively small, the download is typically quick.

With the embedding model available through Ollama, the next step is to connect it to the Catalog microservice and provide the vector-storage capability required for semantic search.

# Adding vector-search integrations to the Catalog microservice

To support semantic search, the Catalog microservice uses `Microsoft.Extensions.VectorData.Abstractions` together with `CommunityToolkit.VectorData.InMemory`.

Earlier versions of this implementation used Semantic Kernel for the in-memory vector-store connector. In the current version, semantic search is implemented directly with `Microsoft.Extensions.AI` for embedding generation and `Microsoft.Extensions.VectorData` for vector storage and similarity search, so an agent framework is not required.

`Microsoft.Extensions.VectorData` provides a common abstraction for working with vector data without coupling the application directly to a specific vector database or storage provider. In this respect, it plays a role similar to Entity Framework Core for relational data: your application can create, read, update, and search vector records through a consistent API while the underlying storage implementation can vary.

Vector-store providers implement these abstractions for particular storage systems. In this chapter, we will use `CommunityToolkit.VectorData.InMemory`, which provides an in-memory vector store and keeps the focus on the semantic-search workflow without introducing another external service. Because the application works through `VectorStore` and `VectorStoreCollection<TKey, TRecord>`, the same overall design can later be adapted to another vector-store provider when persistent storage is required.

Before adding this capability to the Catalog microservice, first verify that the `CommunityToolkit.Aspire.OllamaSharp` client package used for the existing Q&A functionality is already installed. Then, add and `CommunityToolkit.VectorData.InMemory`.

The Catalog project already targets .NET 10 and includes the current Aspire, Ollama, and Entity Framework Core integrations. Before adding the vector-search packages, its relevant package references look as follows:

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

Install the `Microsoft.Extensions.VectorData.Abstractions` and `CommunityToolkit.VectorData.InMemory` packages (by right-clicking **Dependencies**, selecting **Manage NuGet Packages**, and searching for the relevant packages). After installation, your project file should include references to `Microsoft.Extensions.VectorData.Abstractions` and `CommunityToolkit.VectorData.InMemory`:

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
<PackageReference Include="Microsoft.Extensions.VectorData.Abstractions" Version="10.10.0" />
<PackageReference Include="CommunityToolkit.VectorData.InMemory" Version="1.0.1" />
</ItemGroup>
<ItemGroup>
<ProjectReference Include="..\ServiceDefaults\ServiceDefaults.csproj" />
</ItemGroup>
</Project>
```

These additions provide the vector-data abstractions and the in-memory vector-store implementation used throughout the chapter. With them in place, the Catalog microservice can generate embeddings through Ollama, store product vectors in memory, and perform similarity searches against user queries.

The next step is to define how each product and its embedding will be represented in the vector store. For this, you will create a `ProductVector` class in the Catalog microservice.

# Creating the ProductVector model

With the embedding and vector-store integrations in place, we now need a record type that represents each product in the vector store. For this, we will create a `ProductVector` class in the Catalog microservice to hold the product metadata together with its embedding.

This also marks the first step in extending the existing layered architecture for semantic search. We will proceed through the application in the following order:

1. **Models**: Create the `ProductVector` class to represent product metadata and vector embeddings.
2. **Services**: Implement traditional keyword search and semantic search.
3. **Endpoints**: Expose both search approaches through minimal **API** routes in the Catalog microservice.
4. **Frontend**: Add a Blazor search page with a checkbox that users can select to switch between traditional and semantic search.

We will begin with the **Models** layer. In Visual Studio, navigate to the Catalog microservice, expand the `Models` folder, and add a new class file named `ProductVector.cs`. Keeping the vector representation separate from the existing `Product` entity allows the semantic-search functionality to evolve without changing the core domain model.

Begin by defining the class:

```markdown
namespace Catalog.Models;
public class ProductVector
{
}
```

Next, add the necessary `using` directives at the top of the file for vector data annotations:

```markdown
using Microsoft.Extensions.VectorData;
using System.ComponentModel.DataAnnotations.Schema;
```

Now, implement the attributes for the `ProductVector` class. The `Id` property is marked with `[VectorStoreKey]`, indicating it as the primary key for vector records. The `Name`, `Description`, `Price`, and `ImageUrl` properties are each decorated with `[VectorStoreData]`, indicating that they should be stored as record data rather than used as vector fields.

The `Vector` property is where the actual embedding array is stored, using a `ReadOnlyMemory<float>` type. This property is annotated with `[VectorStoreVector(384, DistanceFunction = DistanceFunction.CosineSimilarity)]`, specifying a 384-dimensional embedding and cosine similarity as the distance function for vector operations. The `[NotMapped]` attribute ensures this property is not mapped to a traditional database column.

The complete `ProductVector` class is as follows:

```markdown
using Microsoft.Extensions.VectorData;
using System.ComponentModel.DataAnnotations.Schema;
namespace Catalog.Models;
public class ProductVector
{
    [VectorStoreKey]
    public int Id { get; set; }
    [VectorStoreData]
    public string Name { get; set; } = default!;
    [VectorStoreData]
    public string Description { get; set; } = default!;
    [VectorStoreData]
    public decimal Price { get; set; }
    [VectorStoreData]
    public string ImageUrl { get; set; } = default!;
    [NotMapped]
    [VectorStoreVector(
        384,
        DistanceFunction = DistanceFunction.CosineSimilarity)]
    public ReadOnlyMemory<float> Vector { get; set; }
}
```

Keeping vector-specific data in `ProductVector` gives the semantic-search implementation a dedicated record shape while leaving the core Product entity unchanged. The `Microsoft.Extensions.VectorData` attributes define how each property participates in vector storage by identifying the record key, stored metadata, and embedding vector. With the vector model defined, we can now move to the Services layer and implement the two search approaches used by the application.

# Implementing traditional and semantic product search

We will begin with a conventional keyword search to establish a baseline, then prepare the dependencies required for semantic search, and finally implement the semantic-search workflow in `ProductAIService`.

The two approaches solve the same user-facing problem in different ways. Traditional search matches the text supplied by the user against product data, while *semantic search* compares vector representations to retrieve products based on meaning. Implementing them side by side makes it easier to see how the behavior of the application changes when vector search is introduced.

## Adding traditional keyword search

Before we implement the semantic search, we'll add a traditional keyword search to establish a clear baseline. *Traditional search* matches the user's query against the text stored in the application, typically using exact or partial keyword matches rather than comparing semantic meaning.

In this application, we'll implement the traditional search in the existing `ProductService` class. The search will use **Entity Framework Core** to filter product names based on the supplied query. This approach works well when the user enters an exact product name or a recognizable part of the name. It is less effective when the wording differs from the text stored in the product data.

To implement traditional search in the `ProductService` class, open Visual Studio and navigate to the Catalog microservice. Expand the **Services** folder and locate the `ProductService` class. At the end of this class, create a new method for searching products by keyword.

The following code defines the `SearchProductsAsync` method, which filters products by name using the `Contains` operation:

```markdown
public async Task<IEnumerable<Product>> SearchProductsAsync(string query)
{
    return await dbContext.Products
        .Where(p => p.Name.Contains(query))
        .ToListAsync();
}
```

This method uses `dbContext` to access the `Products` entity and applies the query to the `Name` property. It returns the products whose names contain the supplied search term.

For a production implementation, you could extend the search to include product descriptions or introduce indexes for larger datasets. Here, however, the focus remains on a simple name-based search so that it can serve as a clear baseline for comparison with semantic search.

## Implementing the semantic search

With the keyword-search baseline in place, the next step is to implement semantic search in `ProductAIService`. Unlike traditional keyword search, semantic search requires an **embedding generator** to convert product information and user queries into vectors, along with a **vector store** for storing and comparing those representations.

Before implementing `SearchProductsAsync`, we need to make sure the existing AI functionality uses the current `Microsoft.Extensions.AI` APIs and then register the additional dependencies required for semantic search.

If you are updating an earlier version of the project, first verify that the existing `SupportAsync` method uses `GetResponseAsync`:

```markdown
var resultPrompt = await chatClient.GetResponseAsync(chatHistory);
return resultPrompt.Text;
```

This keeps the customer-support functionality compatible with the same `Microsoft.Extensions.AI version` used by the semantic-search implementation. With the existing **AI** integration aligned, we can now register the additional services that semantic search depends on: the embedding generator and the vector store.

### Registering the embedding generator and vector store

The `AppHost` already defines and references the `Llama 3.2` chat model and the `all‑minilm` embedding model, allowing Aspire to make their connection information available to the Catalog microservice at runtime.

The relevant AppHost references in `Program.cs` are

```markdown
    .WithReference(llama)
    .WithReference(embedding)
```

These references make the corresponding model connections available to `Catalog`:

* `ollama‑llama3‑2` for chat
* `ollama‑all‑minilm` for embedding generation

Because Aspire supplies this connection information at runtime, the `Catalog` microservice does not need to hardcode the Ollama host addresses.

With the model resources available, configure `Program.cs` of the `Catalog` microservice to register the Ollama chat client, embedding generator, and in-memory vector store:

```markdown
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<ProductDbContext>(
    connectionName: "catalogdb");
builder.Services.AddScoped<ProductService>();
builder.Services.AddScoped<ProductAIService>();
builder.Services.AddMassTransitWithAssemblies(
    Assembly.GetExecutingAssembly());
// Register Ollama-based chat and embedding services
builder.AddOllamaSharpChatClient("ollama-llama3-2");
builder.AddOllamaSharpEmbeddingGenerator("ollama-all-minilm");
// Register the in-memory vector store
builder.Services.AddInMemoryVectorStore();
var app = builder.Build();
// Configure the HTTP request pipeline.
app.MapDefaultEndpoints();
app.UseMigration();
app.MapProductEndpoints();
app.UseHttpsRedirection();
app.Run();
```

This configuration registers the components required by the AI functionality:

* `AddOllamaSharpChatClient` registers the chat client used by the existing **Q&A** functionality.
* `AddOllamaSharpEmbeddingGenerator` registers the `all‑minilm` model for embedding generation.
* `AddInMemoryVectorStore` registers the in-memory vector-store provider used for semantic search.

With these services registered, `ProductAIService` can receive the embedding generator and vector store through dependency injection.

### Implementing semantic search in ProductAIService

With the required dependencies registered, we can now implement the semantic-search workflow itself. `ProductAIService` uses `ProductDbContext` to retrieve product data, `IEmbeddingGenerator<string, Embedding<float>>` to generate vectors, and `VectorStore` to access the in-memory collection of product vectors.

Define `ProductAIService` with these dependencies and obtain a typed `VectorStoreCollection<int, ProductVector>` named `products` from the registered `VectorStore`:

```markdown
public class ProductAIService(
    ProductDbContext dbContext,
    IChatClient chatClient,
    IEmbeddingGenerator<string,
    Embedding<float>> embeddingGenerator,
    VectorStore vectorStore)
{
    private readonly VectorStoreCollection<int, ProductVector> productVectorCollection =
        vectorStore.GetCollection<int, ProductVector>("products");
}
```

Next, implement `SearchProductsAsync`. The method first checks whether the product-vector collection exists. If it does not, it calls `InitEmbeddingsAsync` to generate embeddings for the products and populate the vector store.

```markdown
public async Task<IEnumerable<Product>> SearchProductsAsync(string query)
{
    if (!await productVectorCollection.CollectionExistsAsync())
    {
        await InitEmbeddingsAsync();
    }
    var queryEmbedding = await embeddingGenerator.GenerateVectorAsync(query);
    var results = productVectorCollection.SearchAsync(queryEmbedding, top: 1);
    List<Product> products = [];
    await foreach (var resultItem in results)
    {
        products.Add(new Product
        {
            Id = resultItem.Record.Id,
            Name = resultItem.Record.Name,
            Description = resultItem.Record.Description,
            Price = resultItem.Record.Price,
            ImageUrl = resultItem.Record.ImageUrl
        });
    }
    return products;
}
```

The `InitEmbeddingsAsync` helper method initializes the vector collection, retrieves the products from PostgreSQL, generates a descriptive text representation for each product, converts that text into an embedding, and stores the resulting `ProductVector` record:

```markdown
private async Task InitEmbeddingsAsync()
{
    await productVectorCollection.EnsureCollectionExistsAsync();
    var products = await dbContext.Products.ToListAsync();
    foreach (var product in products)
    {
        var productInfo = $"{product.Name}] is a product that costs [{product.Price}] and description is [{product.Description}]";
        var productVector = new ProductVector
        {
            Id = product.Id,
            Name = product.Name,
            Description = product.Description,
            Price = product.Price,
            ImageUrl = product.ImageUrl,
            Vector = await embeddingGenerator.GenerateVectorAsync(productInfo)
        };
        await productVectorCollection.UpsertAsync(productVector);
    }
}
```

This approach ensures that on the first semantic-search request, the vector store is populated if the product embeddings have not yet been generated. Subsequent searches only need to generate an embedding for the user's query, compare it with the stored product vectors, and return the closest match.

Generating all product embeddings during the first search keeps the example simple, but it is not ideal for a production environment. In a larger application, embeddings would typically be generated ahead of time or updated in the background when product data changes, avoiding the latency of initializing the vector store during a user request.

With the semantic-search workflow complete, both search approaches are now available in the Services layer: `ProductService` handles traditional keyword matching, while `ProductAIService` handles vector-based semantic retrieval. The next step is to expose both through the `Catalog` API.

# Exposing and testing the search endpoints

In this section, we will add separate endpoints for traditional search and semantic search, keeping the two approaches clearly distinguishable at the API level. We will then test both endpoints from `Catalog.http` and use the Aspire dashboard to observe how the semantic-search request flows through `Catalog` to the Ollama embedding model.

## Adding the Catalog search endpoints

To expose the two search strategies, open the `ProductEndpoints` class in the `Endpoints` folder. Add one **HTTP** `GET` endpoint for traditional keyword search and another for semantic search.

The following code shows the relevant endpoint mappings within `MapProductEndpoints`:

```markdown
public static class ProductEndpoints
{
    public static void MapProductEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/products");
        // GET all
        group.MapGet("/", async (ProductService service) =>
        {
            var products = await service.GetProductsAsync();
            return Results.Ok(products);
        })
            .WithName("GetAllProducts")
            .Produces<List<Product>>(StatusCodes.Status200OK);
        // GET by ID
        group.MapGet("/{id}", async (int id, ProductService service) =>
        {
            var product = await service.GetProductByIdAsync(id);
            if (product is null) return Results.NotFound();
            return Results.Ok(product);
        })
            .WithName("GetProductById")
            .Produces<Product>(StatusCodes.Status200OK)
            .Produces(StatusCodes.Status404NotFound)
            .Produces(StatusCodes.Status204NoContent);
        // Support AI
        group.MapGet("/support/{query}", async (string query, ProductAIService service) =>
        {
            var response = await service.SupportAsync(query);
            return Results.Ok(response);
        })
            .WithName("Support")
            .Produces(StatusCodes.Status200OK);
        // Traditional Search
        group.MapGet("search/{query}", async (string query, ProductService service) =>
        {
            var products = await service.SearchProductsAsync(query);
            return Results.Ok(products);
        })
            .WithName("SearchProducts")
            .Produces<List<Product>>(StatusCodes.Status200OK);
        // AI Semantic Search
        group.MapGet("aisearch/{query}", async (string query, ProductAIService service) =>
        {
            var products = await service.SearchProductsAsync(query);
            return Results.Ok(products);
        })
            .WithName("AISearchProducts")
            .Produces<List<Product>>(StatusCodes.Status200OK);
    }
}
```

These mappings expose two distinct search endpoints:

* `GET /products/search/{query}` uses `ProductService` to perform traditional keyword matching.
* `GET /products/aisearch/{query}` uses `ProductAIService` to perform semantic search based on vector similarity.

Although both endpoints call a method named `SearchProductsAsync`, the underlying implementations are different. The traditional endpoint searches product names in the relational database, while the semantic endpoint generates an embedding for the query and compares it with the stored product vectors.

With both search strategies now exposed through the Catalog API, we can test how they respond to different types of queries.

## Testing the Catalog search endpoints

To test the endpoints, we use the `Catalog.http` file in the Catalog project. Make sure Docker Desktop is running, set **AppHost** as the startup project, and start the Aspire application so that Catalog, Ollama, and the other required resources are available.

First, you scroll to the end of the `Catalog.http` file and add two new HTTP `GET` methods for invoking your search endpoints. One is for traditional search and the other for AI search. The traditional search endpoint uses `/search/{query}` and the AI search endpoint uses `/aisearch/{query}`.

```http
### Traditional Search
GET {{Catalog_HostAddress}}/search/Hiking
Accept: application/json
### AI Search
GET {{Catalog_HostAddress}}/aisearch/Something_for_rainy_days
Accept: application/json
```

You then right-click **AppHost** and run the application.

Start with the traditional-search request. Send the following request:

```http
GET {{Catalog_HostAddress}}/products/search/Hiking
```

The request is routed to `ProductService`, which searches product names for the supplied term. If the catalog contains a product named `Hiking Poles`, the response resembles the following:

```json
[
  {
    "id": 2,
    "name": "Hiking Poles",
    "description": "Ideal for camping and hiking trips",
    "price": 24.99,
    "imageUrl": "product2.png"
  }
]
```

This demonstrates the behavior of *conventional keyword search*: the query succeeds because the product name contains the word `Hiking`.

Next, send the semantic-search request:

```http
GET {{Catalog_HostAddress}}/products/aisearch/Something_for_rainy_days
```

This request is routed to `ProductAIService`. On the first semantic search, the service initializes the product-vector collection if it does not already exist, generates embeddings for the products, and stores them in the in-memory vector store. It then generates an embedding for the user's query and compares it with the stored product vectors.

Because semantic search compares meaning rather than exact wording, a query such as `"something for rainy days"` can return a relevant product such as an `Outdoor Rain Jacket`, even though the query does not contain the product name itself. The first request may take longer because the product embeddings are initialized during that call.

You can use the **Traces** view in the Aspire dashboard to follow the semantic-search request through the Catalog microservice and observe the calls made to Ollama for embedding generation. Subsequent semantic searches reuse the initialized product vectors for as long as the in-memory store remains available.

With both endpoints verified, the backend now supports traditional and semantic product search through separate API routes. The next step is to integrate these endpoints into the Blazor frontend so that users can choose between the two search modes.

# Integrating search into the Blazor frontend

With both Catalog search endpoints working, the next step is to expose them through the Blazor frontend. The client will use one API method to route each query to either the keyword or semantic endpoint based on the search mode selected by the user.

To build the Blazor frontend application for your semantic product search, you start by opening Visual Studio and navigating to the `frontend` folder to access the web application project. The first step is to arrange your API clients to integrate with the Catalog microservice.

Open the `CatalogApiClient` class, which already contains the HTTP integration with the Catalog microservice. Add a `SearchProducts` method that accepts the user's query and a **Boolean** `aiSearch` value. This value determines which Catalog endpoint the client calls:

```markdown
public async Task<List<Product>?> SearchProducts(string query, bool aiSearch)
{
    if (aiSearch)
    {
        return await httpClient.GetFromJsonAsync<List<Product>>($"/products/aisearch/{query}");
    }
    else
    {
        return await httpClient.GetFromJsonAsync<List<Product>>($"/products/search/{query}");
    }
}
```

When `aiSearch` is `true`, the method sends the query to the semantic-search endpoint. Otherwise, it uses the traditional keyword-search endpoint. With this client-side routing in place, we can now build the page that allows users to enter a query and choose between the two search modes.

In the `Components/Pages` folder, add a new **Razor component** named `Search.razor`. This page will provide the user interface for the search functionality and connect the controls on the page to the `CatalogApiClient` method you just added. The page should do the following:

* Expose the `/search` route through the @page directive
* Inject `CatalogApiClient` to access the Catalog search endpoints
* Provide a text field for the user's search query
* Include a checkbox for switching between traditional and semantic search
* Provide a **Search** button that submits the query using the selected search mode
* Display the returned products in a table

The following code defines the search page:

```razor
@page "/search"
@attribute [StreamRendering(true)]
@rendermode InteractiveServer
@inject CatalogApiClient CatalogApiClient
<PageTitle>Search Products</PageTitle>
<h1>Search Products</h1>
<p>Search our amazing outdoor products that you can purchase.</p>
<div class="form-group">
<label for="search" class="form-label">Type your question:</label>
<div class="input-group mb-3">
<input type="text" id="search" class="form-control" @bind="searchTerm" placeholder="Enter your search term" />
<button id="btnSearch" class="btn btn-primary" @onClick="DoSearch" type="submit">Search</button>
</div>
<div class="form-check form-switch mb-3">
<InputCheckbox id="aiSearchCheckBox" @bind-Value="aiSearch" />
<label class="form-check-label" for="aiSearch">Use Semantic Search</label>
</div>
<hr />
</div>
@if (products == null)
{
    <p><em>Loading...</em></p>
}
else if (products.Count == 0)
{
    <p><em>No product found.</em></p>
}
else
{
    <table>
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
        <!-- Simulating images being hosted on a CDN -->
        <td><img height="80" width="80" src="https://raw.githubusercontent.com/MicrosoftLearning/mslearn-dotnetmicroservices/main/images/products/@product.Id.png" /></td>
        <td>@product.Name</td>
        <td>@product.Description</td>
        <td>@product.Price.ToString("C2")</td>
        </tr>
    }
    </tbody>
    </table>
}
@code {
    private string searchTerm = default!;
    private bool aiSearch = false;
    private List<Product>? products = [];
    private async Task DoSearch(MouseEventArgs e)
    {
        await Task.Delay(500);
        products = await CatalogApiClient.SearchProducts(searchTerm, aiSearch);
    }
}
```

The `aiSearch` value bound to the checkbox determines which endpoint `CatalogApiClient` calls. When the user selects **Use Semantic Search**, the query is sent to `/products/aisearch/{query}`; otherwise, it is sent to `/products/search/{query}`. After the request completes, the returned `products` are assigned to products, causing the Blazor UI to render the results table.

With the search page implemented, add it to the WebApp navigation so that users can access it from the main menu. Open `NavMenu.razor` and add a new navigation item for the `/search` route:

```razor
<div class="nav-item px-3">
    <NavLink class="nav-link" href="search">
        <span class="bi bi-list-nested-nav-menu"
              aria-hidden="true"></span>
        Search
    </NavLink>
</div>
```

With the frontend now connected to both search endpoints, the complete search workflow is in place. The final step is to run the application and compare how traditional and semantic search respond to the same user queries.

# Testing the complete search experience

The backend and frontend pieces are now connected, so the final step is to test the complete user flow and compare traditional keyword search with semantic search.

Start the `AppHost` project and use the **Aspire dashboard** to confirm that the required application resources are running. Wait for the **Catalog** microservice and **Blazor WebApp** to become ready, along with their supporting resources. Catalog references both the Ollama-hosted `Llama 3.2` and `all‑minilm` models; the semantic-search workflow specifically uses `all‑minilm` to generate embeddings.

The Aspire dashboard provides a convenient overview of these resources as they transition from **Starting** or **Waiting** to **Running**. Confirm that resources such as **ollama-all-minilm**, **ollama-llama3-2**, **catalogdb**, **Catalog**, and the **WebApp** are ready before continuing.

Once the application is ready, open the WebApp endpoint from the Aspire dashboard. The main navigation includes the existing pages together with the new **Search** option.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_14_5_docx.png)<br>
**Figure 14.5 – Blazor WebApp navigation showing the Search page alongside the existing application pages.**

Select **Search** to open the interface. The page provides a search field, a **Search** button, and a toggle for switching between traditional and semantic search.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_14_6_docx.png)<br>
**Figure 14.6 – Blazor WebApp Search page**

Begin by testing traditional keyword search:

1. Enter a query such as `hiking`.
2. Leave **Use Semantic Search** disabled.
3. Select **Search**.

The application returns a matching product such as **Hiking Poles**, demonstrating that traditional search works when the supplied term appears directly in the product name.

Next, try a more descriptive query such as `something for rainy days` while leaving semantic search disabled. In this case, the traditional search returns no matching product because the product name does not contain the words in the query.

Now, test the same query using semantic search:

4. Enter `something for rainy days`.
5. Enable **Use Semantic Search**.
6. Select **Search**.

This time, the application can return a relevant product such as **Outdoor Rain Jacket**. Rather than looking for the exact words in the query, semantic search generates an embedding for the query and compares it with the stored product vectors to find the closest semantic match.

The first semantic search may take longer because the application initializes the product embeddings if the in-memory vector collection has not yet been created. Subsequent searches reuse those vectors for the lifetime of the application process.

You can try additional descriptive queries to observe how the returned results change based on semantic similarity, even when the query does not contain the product name itself.

At this point, you have verified the complete search workflow from the Blazor frontend through the Catalog API and `Services` layer to either PostgreSQL-backed keyword search or Ollama-powered vector search. The eShop application can now support both exact text matching and meaning-based product discovery.

# Summary

In this chapter, we built an end-to-end semantic product search workflow using `Microsoft.Extensions.AI`, `Microsoft.Extensions.VectorData`, the `CommunityToolkit.VectorData.InMemory` provider, the `ProductVector` model, dedicated Catalog endpoints, and a Blazor search interface.

We began by comparing keyword and semantic search and then examined how vector embeddings represent meaning. We configured the Ollama-hosted `all‑minilm` model, connected it to Catalog through Aspire, and used the current `Microsoft.Extensions.VectorData` abstractions to store and search product vectors. We then implemented a keyword-search baseline, added semantic search in `ProductAIService`, exposed both strategies through separate endpoints, and integrated them into a single Blazor page.

The final comparison showed the key distinction: keyword search relies on text matches, while semantic search retrieves products according to contextual similarity. The implementation uses an in-memory vector store for simplicity, but the same abstraction can be replaced with a persistent vector database when the application requires durable or larger-scale vector storage.

With this final capability in place, the eShop application now brings together the full set of concepts developed throughout the book: independently focused microservices, PostgreSQL and Redis backing services, synchronous and asynchronous communication, RabbitMQ and MassTransit messaging, Keycloak-based security, Blazor integration, Azure deployment, observability through Aspire, and generative AI capabilities for both customer support and semantic product search. You have taken the application from a basic distributed system to a cloud-native, AI-enabled solution in which infrastructure, communication, security, deployment, and intelligent features work together as one coherent architecture.

This completes the journey we began in *[Chapter 1](https://subscription.packtpub.com/book/programming/9781808492778/1)*. You now have a practical foundation for designing, building, securing, observing, deploying, and extending distributed applications with Aspire—and for adding AI capabilities where they provide meaningful value rather than treating them as separate from the rest of the system.

