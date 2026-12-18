## Cloud-Native Distributed Architectures and Backing Services

Modern applications are expected to scale on demand, remain available when individual components fail, and evolve rapidly without disrupting the entire system. Cloud-native distributed architectures make this possible by combining independently deployable microservices, containers, automated delivery pipelines, and dynamic orchestration. They also rely on backing services that provide essential capabilities such as data storage, caching, messaging, authentication, monitoring, and observability.

Unlike traditional applications that are simply moved to virtual machines in the cloud, cloud-native distributed architectures are designed from the ground up to take advantage of cloud elasticity, on-demand resources, automated scaling, dynamic orchestration, and modularity.

In this chapter, you will explore the principles and characteristics that distinguish cloud-native distributed systems from monolithic applications and systems that have simply been migrated to the cloud. You will examine how traditional backing services, including relational databases, Redis, RabbitMQ, and Keycloak, support distributed applications. You will then learn how AI-powered backing services, such as **LLMs** and vector databases, can enable semantic search, question answering, and **retrieval-augmented generation** (**RAG**).

By the end of the chapter, you will understand how established cloud-native patterns and emerging AI services work together to support scalable, resilient, and intelligent applications.

In this chapter, we'll be covering the following topics:

* Defining cloud-native distributed architectures
* Backing services in cloud-native applications

# Defining cloud-native distributed architectures

**Cloud-native distributed architectures** are applications designed from the ground up to leverage cloud platforms and services, rather than those that are simply migrated to the cloud. They are built for the cloud to benefit from elasticity, on-demand resources, and automated scaling. These architectures embrace services and containers, breaking down large applications into smaller units packaged into containers for consistency. They rely on automation and CI/CD, using DevOps pipelines for continuous integration, delivery, and deployment.

In a distributed architecture, functionality spans multiple independent services that communicate over a network. This separation of concerns allows each service to be developed, deployed, and scaled independently. It also provides reliability, in that if one service fails, others can continue operating, reducing system-wide downtime. This also increases scalability, since services handling heavy loads can be scaled up or down without affecting others.

The main elements of cloud-native distributed architectures include microservices, containers, DevOps, CI/CD, and a variety of backing services.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_2_1.png)<br>
**Figure 2.1 – Main elements of cloud-native distributed architectures: microservices, containers, DevOps, CI/CD, and a central backing services hub with API gateways, service meshes, logging, monitoring, tracing, search analytics, databases, distributed caching, message brokers, event streaming, object storage, authentication, and security identity management**

Cloud-native distributed architectures are defined by several characteristics that work together to support scalability, resilience, and independent deployment. You can look at these characteristics in more detail, beginning with microservices.

The first is **microservices**: in a cloud-native environment, you break your application into logical units called microservices. Each microservice represents a **bounded context** and focuses on a specific business capability, such as product catalog management, shopping basket management, or order processing. Each microservice has its own data store, runs independently, and communicates with other microservices through well-defined **APIs** or event-driven messaging.

Another key characteristic is **containerization**. You package each microservice in a container, which helps ensure consistent environments across development, staging, and production. Containers bundle the application with its dependencies, making them lightweight and portable and providing a consistent experience across development, testing, and production.

**Container orchestrators** such as Kubernetes and managed platforms such as Azure Container Apps are essential for managing cloud-native applications. They provide capabilities such as automatic scaling, high availability, service discovery, and self-healing. They also help isolate workloads, so if one container crashes, it does not necessarily affect others, improving overall reliability.

**Communication between microservices** is another important consideration. Microservices communicate over the network using protocols such as **HTTP** or `gRPC`. In dynamic cloud environments, **service discovery** enables services to locate and communicate with one another without relying on hard-coded network addresses. In addition to communicating with each other, microservices also depend on **backing services** –external components that provide capabilities such as data storage, distributed caching, message brokering, and authentication.

**Scalability** is another key characteristic, with orchestrators and cloud providers offering autoscaling capabilities. **DevOps**, **CI/CD**, and **GitOps** practices bring development and operations together for seamless collaboration. *Continuous integration* automatically builds and tests your application whenever code changes are merged, while continuous delivery and deployment ensure that you can deploy new features and fixes rapidly and reliably.

Finally, **monitoring and observability** are vital in cloud-native distributed architectures. Metrics can be collected using tools such as Prometheus and visualized through Grafana, while centralized logging helps bring application logs together for analysis. **Distributed tracing**, using tools such as Jaeger and Zipkin, allows developers to track a single request as it travels across multiple microservices. The tracing process makes it easier to diagnose performance bottlenecks and failures.

These characteristics explain how distributed architectures allow independent scaling, deployment, and resilience across services.

Among these characteristics, backing services play a particularly important role because they provide the external capabilities that enable cloud-native applications to store data, exchange messages, cache frequently accessed information, and integrate with supporting infrastructure. Let's examine these services in more detail.

# Backing services in cloud-native applications

In cloud-native distributed architectures, you rely on a variety of external services to support your application's core functionality. These backing services are essential components that your application depends on for operations such as data storage, messaging, caching, and authentication.

Backing services are external resources or components that your cloud-native application uses, but they are not part of the application's own codebase. Instead, you treat them as attached resources that you can swap or replace without changing your application's core logic. This decoupling of backing services from the application itself promotes flexibility, scalability, and easier maintenance.

For example, you might use **SQL** or **NoSQL** databases for persistent storage, distributed caching services such as Redis or Memcached to cache data, and message brokers such as RabbitMQ, Kafka, or AWS **SQS** to enable asynchronous communication. Event streaming platforms, object storage solutions, and authentication and authorization services such as Keycloak or AWS Cognito are also common backing services in cloud-native architectures.

The following figure shows a visual representation of these backing services in a cloud-native setup:

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_2_2.png)<br>
**Figure 2.2 – Backing services for cloud-native architectures**

Now, let's examine the backing services used by the **eShop** distributed application that you will be building. The Catalog microservice uses PostgreSQL as a backing service for database operations. For the Basket microservice, Redis is used as a backing service, functioning as a distributed cache to improve performance and scalability. The RabbitMQ message broker is used for asynchronous communication, facilitating messaging between microservices. Keycloak provides identity and access management, handling authentication and authorization to secure the Basket endpoints.

The following diagram shows how these backing services connect to the eShop microservices.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_2_3.png)<br>
**Figure 2.3 – eShop microservices backing services**

As you design and scale enterprise applications, you usually rely on traditional backing services such as relational databases, distributed caches, and message brokers to provide essential functionality and scalability. These services form the backbone of your microservice architecture, supporting features such as data storage, messaging, and caching.

AI-powered services such as LLM inference services, **embedding services**, and **vector databases** extend this foundation with capabilities such as semantic search, **RAG**, recommendations, and intelligent automation. These AI services complement rather than replace traditional backing services. Used together, traditional and AI backing services allow cloud-native applications to combine reliable infrastructure with more intelligent and context-aware functionality.

The following figure contrasts these two categories, showing how AI services such as LLMs and vector databases can be integrated alongside established components.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_2_4.png)<br>
**Figure 2.4 – Diagram comparing traditional backing services (databases, distributed caching, message brokers, event streaming, object storage, authentication/authorization, security identity management, API gateways, service meshes, logging/monitoring/tracing, search analytics) with AI backing services (Ollama, vector databases, Llama, Phi)**

Two important types of AI backing services in this architecture are LLM inference services and vector databases. Let's look at how each extends the existing cloud-native foundation.

With the rise of AI-powered applications, cloud-native architectures increasingly incorporate AI backing services alongside traditional ones. One example is an **LLM inference service** such as Ollama, which enables you to run models like Llama and Phi locally on your own infrastructure. Hosting models locally provides greater privacy, lower latency, and independence from third-party APIs. Like other backing services, Ollama exposes HTTP or gRPC endpoints that microservices consume to perform AI tasks such as text generation, summarization, or question answering, making it a natural extension of a cloud-native distributed architecture.

For example, your application can use Llama and Phi models, which are advanced **language models** capable of understanding and generating human-like text responses. By running these models locally with Ollama, you maintain control over your data and inference process.

You also use vector databases as a backing service. A vector database is a specialized data store for **embeddings**, which are high-dimensional vector representations of text or images. In your application, you might store product descriptions transformed into numerical vectors, enabling semantic search and AI workflows. The vector database supports operations, such as cosine similarity. **Cosine similarity** is a common metric for measuring how close two vectors are and indicates semantic similarity between user queries and product descriptions.

You'll also be able to implement RAG workflows, where relevant data is pulled from the vector database to enhance LLM responses. This integration allows your application to provide advanced features such as Q&A support, semantic search, and more.

You connect these AI services to your existing infrastructure through integration points such as **Microsoft Agent Framework** and the `Microsoft.Extensions.AI` library. These tools allow your microservices to communicate with AI backing services over the network and consume them in much the same way as other external services.

By adopting AI as a backing service, you treat LLMs and vector databases the same way you treat databases and other traditional backing services. This approach allows you to make your application intelligent by embedding AI capabilities directly into your cloud-native distributed architecture.

# Summary

In this chapter, we explored how cloud-native distributed architectures enable scalable and resilient applications by combining microservices, containers, dynamic orchestration, automation, and supporting backing services.

We began with the characteristics that distinguish cloud-native distributed systems from traditional monolithic applications or systems that have simply been migrated to the cloud. We examined how microservices, containerization, service discovery, scalability, CI/CD, and observability allow individual parts of a distributed application to be developed, deployed, scaled, and monitored independently.

We then looked at the role of backing services in cloud-native applications. Using the eShop architecture as our reference, we saw how **PostgreSQL** provides persistent storage for Catalog, **Redis** supports distributed caching for Basket, **RabbitMQ** enables asynchronous communication, and **Keycloak** provides authentication and authorization.

Finally, we extended the concept of backing services to AI-powered capabilities. We examined how LLM inference services such as Ollama and vector databases complement traditional infrastructure by enabling features such as semantic search, question answering, RAG, recommendations, and intelligent automation. We also saw how Microsoft Agent Framework and `Microsoft.Extensions.AI` can provide integration points between microservices and these AI services.

With this foundation in place, we are ready to put these architectural concepts into practice on the .NET platform. In the next chapter, we will introduce **Aspire 13** and explore how it brings orchestration, integrations, and service discovery together to simplify the development of cloud-native distributed applications. We will see how Aspire models application resources and their dependencies, connects microservices to backing services, and reduces the manual configuration required to coordinate a distributed system.

