## Building an eShop Distributed Microservices Architecture with Aspire

In the previous chapter, you built and explored your first Aspire application, gaining practical experience with `AppHost`, `ServiceDefaults`, **service discovery**, shared configuration, and orchestration. With those fundamentals in place, you are now ready to apply them to a more realistic distributed application: an eShop built around independently managed **microservices** and supporting infrastructure.

In this chapter, we will lay the foundation for the eShop distributed microservices architecture. You will begin by planning the overall architecture and identifying how the Catalog and Basket microservices will interact with supporting services such as **PostgreSQL**, **Redis**, and **RabbitMQ**. You will then create a blank Visual Studio solution and organize it into dedicated folders for Aspire projects, microservices, and the frontend application. Within this structure, you will set up the AppHost project for orchestration and the ServiceDefaults project for shared **cross-cutting concerns**.

You will also define the development plan that will guide the eShop implementation through the chapters ahead. This roadmap covers building the Catalog and Basket microservices, enabling **synchronous and asynchronous communication**, securing services with **Keycloak** and **JWT** bearer tokens, developing the **Blazor** frontend, deploying the application to **Azure Container Apps**, and eventually introducing generative AI capabilities such as customer support Q&A and semantic product search.

By the end of this chapter, you will have a clearly organized solution, the core Aspire projects in place, and a development roadmap for the complete eShop system. Establishing this structure before implementing the individual microservices is important because it gives each component a clear responsibility and provides a consistent foundation for orchestration, communication, security, deployment, and future AI capabilities. In the chapters that follow, you will build on this foundation to implement each part of the architecture step by step.

In this chapter, we'll be covering the following topics:

* Planning and setting up the eShop distributed architecture
* Setting up the eShop solution structure
* Setting up the AppHost and ServiceDefaults projects
* Planning the eShop distributed microservices development

# Planning and setting up the eShop distributed architecture

In this chapter, we are going to start building the eShop distributed microservices architecture with Aspire. We'll start by creating a new solution, organizing the solution into specific folders, and setting up the initial projects. The architecture begins with the development of the **Catalog microservice**, which uses a PostgreSQL database for product storage and management and publishes product price change integration events to RabbitMQ.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_5_1.png)<br>
**Figure 5.1 – Catalog microservice with PostgreSQL and RabbitMQ integration**

Next, we will develop the **Basket microservice**, which uses Redis as a distributed cache for user baskets. When you add items to a basket, the Basket microservice synchronously calls the Catalog microservice and also consumes product price change integration events from RabbitMQ to keep basket prices up to date.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_5_2.png)<br>
**Figure 5.2 – Catalog and Basket microservices with PostgreSQL, Redis, and RabbitMQ**

You will then secure the Basket endpoints with Keycloak, a robust, open-source identity-management server. You will use **JWT** (**JSON Web Token**) bearer tokens to verify API requests; the tokens will authorize those requests securely without maintaining session state. After that, you will develop the web application frontend, which consumes internal microservices using API clients and Aspire service discovery.

You will implement a **Products** page in the Blazor frontend to display data retrieved from the internal microservices and add output caching to improve the page's performance.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_5_3.png)<br>
**Figure 5.3 – Full eShop architecture with WebApp frontend, secured Basket, and service integrations**

Finally, you will deploy the application to Azure Container Apps by containerizing the microservices and using the `azd up` and `azd down` commands with Aspire. You will also explore generative AI development in .NET using the `Microsoft.Extensions.AI` library, implementing customer support Q&A and semantic product search with a vector store.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_5_4.png)<br>
**Figure 5.4 – High-level architecture of the eShop solution, showing the client application, core microservices, messaging and data components, and AI backing services orchestrated with Aspire and deployed on Azure Container Apps**

With Aspire, you will orchestrate all these services into a cohesive system that can scale in the cloud. Specifically, you will:

1. Create a new blank solution named `eshop‑distributed` to act as a container for all projects and distributed containers.
2. Organize your Visual Studio solution structure by creating three main folders: `aspire`, `services`, and `frontend`.
   * The `aspire` folder will include Aspire projects such as AppHost and ServiceDefaults.
   * The `services` folder will include individual microservices such as Catalog and Basket.
   * The `frontend` folder will include the Blazor web application.
3. Develop your Aspire projects in the `aspire` folder, including the AppHost project for orchestrating your distributed application and ServiceDefaults for centralized cross-cutting concerns for each microservice.
4. Make a step-by-step development plan for building your eShop distributed microservices architecture.

# Setting up the eShop solution structure

To begin building your distributed eShop application, you first need to create a new blank solution and then organize its folder structure in Visual Studio. This section guides you through setting up the foundational solution and folders that will contain your Aspire projects, microservices, and frontend application.

Start by opening Visual Studio and selecting **Create a new project**. In the project template selection, choose **Blank Solution** so you can develop everything from scratch and add projects one by one.

After selecting the blank solution template, select the **Next** button. Enter the **solution name** as `eshop‑distributed` and choose your preferred **location** for the solution files. Select the **Create** button to generate your root solution. This solution will serve as the container for your entire distributed application.

Once you create the solution, you will see it in **Solution Explorer** with no projects yet added.

Next, organize your solution by creating three main folders. Right-click the solution (`eshop‑distributed`) in **Solution Explorer**, select **Add** and then **New Solution Folder**. Name the first folder `aspire`. This folder will contain your Aspire projects, such as `AppHost` and `ServiceDefaults`, which bootstrap the distributed application locally.

After creating the `aspire` folder, repeat the process to add a second folder named `services`. This folder will hold your individual microservices, such as `Catalog` and `Basket`, each corresponding to a **bounded context**.

Finally, add a third folder named `frontend`. This folder will contain your frontend web application, which consumes the internal microservices to perform eShop use cases.

The **Solution Explorer** will now display the three main folders: `aspire`, `services`, and `frontend`.

With this structure in place, you are ready to begin adding and developing your Aspire projects within the appropriate folders.

# Setting up the AppHost and ServiceDefaults projects

You will now create the core Aspire projects for orchestrating your distributed microservices solution and providing its cross-cutting concerns.

To begin, open your solution in Visual Studio, navigate to the `aspire` folder, right-click, and select **Add|New Project**. In the project template search box, filter by `aspire` to locate the available Aspire project templates.

Select the **Aspire AppHost** project template and select the **Next** button. On the configuration screen, set the **project name** to `AppHost` and confirm the **location** is within your solution directory. Select **Next**. Then, choose **.NET 10.0** as the **framework** and select **Create** to generate the project.

After creation, you will see the AppHost project under the `aspire` folder in **Solution Explorer**.

Double-click the AppHost project file to inspect its contents. In Aspire 13, the AppHost **SDK** is declared directly in the `Project` element and targets `.NET 10`:

```cs
<Project Sdk="Aspire.AppHost.Sdk/13.0.0">
<PropertyGroup>
<OutputType>Exe</OutputType>
<TargetFramework>net10.0</TargetFramework>
<ImplicitUsings>enable</ImplicitUsings>
<Nullable>enable</Nullable>
<UserSecretsId>e75a5779-1e13-440d-abe5-c82f601c2792</UserSecretsId>
</PropertyGroup>
</Project>
```

Open the `Program.cs` file in the AppHost project to start planning your distributed services. Initially, it contains the following code to create and run the distributed application builder:

```cs
var builder = DistributedApplication.CreateBuilder(args);
builder.Build().Run();
```

You will need to add references to each microservice and declare cloud-native backing services such as Redis and PostgreSQL in this file. For now, add a comment to indicate where these resources will be declared:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// add projects and cloud-native backing services here
builder.Build().Run();
```

Next, add the `ServiceDefaults` project to centralize cross-cutting concerns. Right-click the `aspire` folder, select **Add|New Project**, and again filter by `aspire` in the templates.

Select the **Aspire Service Defaults** template, select **Next**, and name the project `ServiceDefaults`. Select **Next**. Choose **.NET 10.0** as the **framework**, and select **Create**. The `ServiceDefaults` project will now appear under the `aspire` folder.

Each microservice will reference this project to ensure consistency across the solution. If you open the project file, you will see it is defined as an Aspire shared project and includes several cross-cutting NuGet packages. The included **extension method**, `AddServiceDefaults`, will be called in each microservice's `Program.cs` to register these concerns and map service defaults endpoints.

With the Aspire projects in place, you are ready to proceed with building your microservices under the `services` folder.

# Planning the eShop distributed microservices development

In this section, you will map out the development plan for the eShop distributed microservices architecture. You will first review the overall architecture and then break the implementation into a sequence of steps covering the core microservices, service communication, security, frontend development, cloud deployment, and generative AI features.

The architecture includes client applications, core eShop microservices, and AI backing services. The Catalog and Basket microservices use PostgreSQL and Redis and communicate via RabbitMQ, while Aspire orchestrates them. The web frontend consumes these microservices, and AI features like Q&A and semantic search use Ollama and a vector database.

The development plan consists of the following steps:

1. **Setting up core microservices**: Develop the Catalog and Basket microservices, integrate Catalog with PostgreSQL and Basket with Redis, implement **CRUD** operations, and expose **HTTP** endpoints.
2. **Enabling microservice communication with Aspire**: Implement synchronous communication between Catalog and Basket using Aspire for service discovery and asynchronous messaging using RabbitMQ for events such as product price changes.
3. **Implementing authentication and security**: Secure the Basket microservice with Keycloak by creating the `eshop` realm, registering the `eshop‑client`, adding a test user, and configuring JWT bearer authentication and authorization to protect the Basket endpoints..
4. **Developing the frontend application**: Build a Blazor web application frontend with a Razor page for product listing and basket functionality, using HTTP clients to call the Catalog and Basket microservices.
5. **Deploying to Azure Container Apps**: Containerize each microservice, push images to Azure Container Registry, and deploy the application to Azure Container Apps using the `azd up` and `azd down` commands.
6. **Adding generative AI features**: Integrate Ollama and a vector database to provide a **Q&A** chatbot and implement semantic search using **LLMs** and vector storage.

Now, let's follow this plan and start developing the core microservices in the next chapter.

# Summary

In this chapter, we laid the foundation for the eShop distributed microservices architecture using Aspire. We began by defining the overall architecture and understanding how the Catalog and Basket microservices will work with supporting services such as PostgreSQL, Redis, and RabbitMQ, alongside the Blazor frontend and planned AI capabilities.

We then created and organized the Visual Studio solution into dedicated folders for Aspire projects, microservices, and the frontend application. Within this structure, we set up the AppHost project to orchestrate the distributed application and the ServiceDefaults project to provide shared cross-cutting concerns. Finally, we established a step-by-step development plan covering microservice implementation and communication, authentication and security, frontend development, deployment to Azure Container Apps, and generative AI features.

With the solution structure, Aspire projects, and development roadmap now in place, we are ready to begin implementing the individual microservices. In the next chapter, we will start with the Catalog microservice, where we will model the product domain, connect the service to PostgreSQL using Entity Framework Core and Aspire integrations, organize the application into distinct layers, and expose CRUD operations through minimal **API** endpoints.

