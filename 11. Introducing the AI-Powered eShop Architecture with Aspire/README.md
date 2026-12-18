## Introducing the AI-Powered eShop Architecture with Aspire

Modern applications rarely operate as a single, self-contained service. They depend on databases, caches, messaging systems, identity providers, external services, and, increasingly, **generative AI** capabilities. As these applications grow, the challenge is no longer simply writing individual services. It is designing, connecting, running, observing, securing, and deploying all of these components as one **distributed system**.

This book takes a practical approach to that challenge. You will build an AI-powered e-commerce application incrementally, using **Aspire** to orchestrate the distributed application and bring its services and infrastructure together. Rather than studying each technology in isolation, you will see how the pieces work together as part of one evolving system.

The application you will build is an eShop that allows customers to browse products, view product information, and manage items in a shopping basket. As the application evolves, you will extend these core capabilities with secure access, **event-driven updates**, cloud deployment, **semantic product search**, and AI-powered customer support.

Behind this user-facing experience is a distributed architecture centered on Catalog and Basket **microservices** and a Blazor web application. As the architecture develops, you will integrate PostgreSQL for product data, Redis for basket storage and caching, RabbitMQ for asynchronous communication, and Keycloak for **authentication and authorization**. You will also explore synchronous service-to-service communication, **observability**, **containerization**, and deployment to Azure Container Apps.

In the later stages of the book, you will extend the same application with generative AI capabilities. Using `Microsoft.Extensions.AI`, **Microsoft Agent Framework**, and **Ollama**, you will add customer-support capabilities and semantic product search. In this way, the book moves from the foundations of distributed application development through communication, security, deployment, and finally AI-enabled application experiences.

The emphasis throughout is on building the system step by step. Each chapter adds another part of the architecture. This progression helps you understand each technology, its purpose, and its interaction with the components already in place. By the end of the book, you will have followed the evolution of a complete distributed application from its initial architecture through to cloud deployment and AI integration.

Before we begin building the individual services, however, we need a clear picture of the system we are going to create and the architectural principles that guide it. In this chapter, we will introduce the eShop application that we will develop throughout the book, examine its major components and their responsibilities, and see how Aspire brings these resources together as a distributed application.

We will also look at how the architecture evolves throughout the book, giving you a roadmap for the chapters that follow. By the end of the chapter, you will have a clear understanding of the target architecture, the **cloud-native principles** that shape it, Aspire's role in orchestration and observability, and how the solution is organized for the implementation that follows.

In this chapter, we'll be covering the following topics:

* Understanding the eShop application
* Applying cloud-native principles
* Understanding Aspire's role
* Following the architecture as it evolves
* Understanding the solution organization
* Building the application step by step

To access the code for this book, follow the repository instructions provided in the **Download the example code files** section of the *Preface*.

# Understanding the eShop application

The book follows one practical project from beginning to end: an eShop distributed application composed of independently focused services and the backing resources they need. At the user level, the application supports common e-commerce activities such as browsing the product catalog, viewing product details, and managing a shopping basket. As the project develops, these core capabilities are extended with security, event-driven communication, cloud deployment, and AI-powered features.

Using the same application throughout gives you a consistent context for understanding service boundaries, communication patterns, persistence, security, observability, deployment, and AI integration.

At the heart of the system are the Catalog and Basket microservices, each responsible for a distinct part of the eShop domain.

The Catalog microservice owns product information. It stores product data in PostgreSQL and exposes operations for listing, retrieving, creating, updating, and deleting products. Because Catalog owns this data, other parts of the application treat it as the authoritative source for product details such as names and prices.

Working alongside Catalog, the Basket microservice manages shopping-cart data and uses **Redis** as a **distributed cache**. When basket operations need current product information, Basket can retrieve it from Catalog rather than relying on values supplied by an incoming request. This creates a clear separation of responsibility: Catalog owns product data, while Basket owns the customer's cart.

The services communicate in two distinct ways. **Synchronous communication** is used when one service needs an immediate response from another. For example, the Basket microservice calls the Catalog microservice over **HTTP** when it needs the latest product information before updating a basket. The calling service waits for that response before continuing.

**Asynchronous communication**, by contrast, is used when an update needs to be propagated without requiring an immediate response from the receiving service. **RabbitMQ** provides this messaging path. For example, when a product price changes in Catalog, Catalog publishes an **integration event** that Basket can consume and use to update the corresponding prices stored in baskets.

Communication is only one part of the overall application architecture. The eShop also needs to control access to protected operations and provide a user-facing interface for interacting with the system. **Keycloak** provides authentication and authorization, while the **Blazor WebApp** gives users a browser-based interface for browsing products and working with their baskets. Once the core distributed application is in place, later chapters extend it with generative AI capabilities. The generative AI capabilities include customer-support chat and semantic product search based on embeddings and vector storage.

Together, these components form the application you will build throughout the book. Before moving into the implementation, however, it is useful to establish the cloud-native principles that shape how you design, connect, and operate these services.

# Applying cloud-native principles

Although the book is hands-on, the implementation follows a small set of cloud-native principles. Each service has a focused responsibility, keeps state in an appropriate **backing service**, and communicates with other components through well-defined interfaces. This structure makes individual parts of the system easier to change, test, observe, and scale without treating the application as one tightly coupled unit.

As the application evolves, you will repeatedly apply the following ideas:

* Keep service responsibilities clear so that data ownership and business behavior have an obvious home.
* Use backing services such as **PostgreSQL**, Redis, RabbitMQ, and Keycloak for capabilities that should remain outside individual application processes.
* Use **service discovery** and injected configuration instead of hardcoding service addresses and ports.
* Observe the distributed application through logs, traces, and resource health so that failures can be diagnosed across service boundaries.
* Automate environment setup and deployment so that the same application model can be reproduced consistently across development and cloud environments.

These principles become concrete in later chapters as you add each microservice and backing service and then connect them through Aspire.

# Understanding Aspire's role

Aspire provides the application model and orchestration experience that brings the distributed system together during development. At the center of this setup is the **AppHost project**, which acts as the orchestration project for the application. It is where you declare the projects, containers, backing services, and relationships that make up the distributed system.

Rather than configuring every dependency separately, you describe how these resources relate to one another in AppHost, and Aspire provides the corresponding connection information and service discovery configuration at runtime.

This model is particularly useful as the application grows. Catalog can reference its PostgreSQL database, Basket can reference Redis and Catalog, and later both services can participate in RabbitMQ messaging. You can also express **startup dependencies** so that projects wait for required resources to become available before they begin serving requests.

Aspire also gives you a unified dashboard for inspecting the distributed application. From one place, you can see projects and containers, open their endpoints, examine console and structured logs, and follow traces across service boundaries. Later chapters use these capabilities repeatedly while testing Catalog, Basket, messaging, caching, security, and the web application.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_1_1.png)<br>
**Figure 1.1 – Aspire dashboard showing the projects and backing resources that make up the completed eShop application**

Together, the application model and dashboard let you to define the distributed system and observe it as it runs. With that foundation in place, we can now look at how the eShop architecture is introduced and expanded across the book.

# Following the architecture as it evolves

The application is intentionally built in stages. Each stage introduces one or two new responsibilities while keeping the earlier pieces in place. This progression lets you understand why a component is needed before you add the next one.

The starting point is the Catalog microservice and its PostgreSQL backing service. RabbitMQ also appears in the wider architecture because it will later carry integration events between services.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_1_2.png)<br>
**Figure 1.2 – Starting architecture with the Catalog microservice, PostgreSQL, and RabbitMQ**

The next stage adds the Basket microservice and Redis (see following figure). In this stage, a second independently focused service is introduced, creating the need for service-to-service communication between Basket and Catalog.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_1_3.png)<br>
**Figure 1.3 – Adding the Basket microservice and Redis to the distributed application**

Authentication and authorization are then introduced with Keycloak so that protected Basket operations can require an authenticated user and validate **JWT** bearer tokens.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_1_4.png)<br>
**Figure 1.4 – Adding Keycloak for authentication and authorization**

Finally, the Blazor WebApp is connected to the backend services and the application is prepared for cloud deployment.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_1_5.png)<br>
**Figure 1.5 – The broader eShop architecture with the WebApp, Catalog, Basket, backing services, and Azure Container Apps**

At this stage, the core distributed architecture is in place and can be extended with caching, observability, deployment automation, and AI-powered capabilities. Before moving into those implementations, it is useful to see how the solution is organized in code and where each part of the architecture lives.

# Understanding the solution organization

The solution mirrors the architecture by separating orchestration, backend services, and the frontend into three distinct folders. This separation gives each part of the distributed application a clear home and makes the project easier to navigate as more capabilities are added. Let's look at each folder in turn, beginning with the orchestration layer:

* The `aspire` folder contains the AppHost and shared orchestration-related projects. AppHost holds the **application model**: the code that declares projects, backing services, references, and startup relationships. Shared service defaults provide common operational configuration that can be applied consistently across the application.

* The `services` folder contains the backend microservices. Catalog and Basket are developed independently, with each service owning its own API surface and persistence concerns. Later chapters connect these services through HTTP, RabbitMQ, security, and shared observability.

* The `frontend` folder contains the Blazor WebApp. It acts as the client-facing application and communicates with the backend services through their HTTP endpoints. Keeping the frontend separate from the microservices reinforces the same separation of concerns used throughout the architecture.

Together, these three folders map the logical architecture you have just seen to a concrete project structure.

The rest of the book turns this architecture into a working system incrementally. You will first establish the Aspire application and supporting project structure, then develop Catalog with PostgreSQL and Basket with Redis. From there, you will add synchronous service-to-service communication and asynchronous messaging with RabbitMQ and **MassTransit**. You will then configure authentication with Keycloak, add the Blazor frontend and caching behavior, and deploy to Azure Container Apps. The final stages extend the application with generative AI capabilities for customer support and semantic search.

Because each chapter builds on the same eShop solution, the application becomes progressively more complete rather than being replaced by unrelated examples. By the time you reach the later chapters, the services, infrastructure, security, observability, deployment, and AI features all form one connected distributed application.

# Summary

In this chapter, you were introduced to the AI-powered eShop application that you will build throughout the book and established the architecture that will guide the implementation. We looked at the roles of the Catalog and Basket microservices, the Blazor WebApp, and the backing services that support them, including PostgreSQL, Redis, RabbitMQ, and Keycloak. We also distinguished between synchronous HTTP communication, where one service waits for an immediate response, and asynchronous messaging, where events can be propagated independently between services.

You then examined how Aspire brings these components together during development. You saw how the AppHost project defines the application model and the relationships between projects and backing resources, while Aspire provides service discovery, connection information, startup coordination, and a unified dashboard for observing the distributed application. You also saw how to organize the solution into separate `aspire`, `services`, and `frontend` folders and how the architecture will evolve incrementally as the book progresses.

With the overall application and its structure now established, the next step is to understand the architectural principles behind it. In *[Chapter 2](https://subscription.packtpub.com/book/programming/9781808492778/2)*, you will explore cloud-native distributed architectures, including microservices, containers, orchestration, scalability, **CI/CD**, observability, and the role of backing services. You will also see how traditional services such as databases, caches, message brokers, and identity providers can be extended with **AI**-powered services such as **LLMs** and vector databases to support intelligent application capabilities.

