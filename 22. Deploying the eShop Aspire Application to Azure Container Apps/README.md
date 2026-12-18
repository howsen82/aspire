## Deploying the eShop Aspire Application to Azure Container Apps

You are now ready to take the eShop application beyond local development and deploy it to Azure. So far, you have built and integrated the application as a distributed Aspire solution, bringing together the WebApp, Catalog and Basket microservices, and supporting services such as PostgreSQL, Redis, RabbitMQ, and Keycloak. With the application working locally under Aspire orchestration, the next step is to move the complete solution into the **Azure Container Apps** environment.

In this chapter, you will learn how Azure Container Apps can host your distributed application and how to deploy the Aspire project using the **Azure Developer CLI** (**azd**). You will follow the deployment workflow from initialization through provisioning and deployment, including creating an **Azure Resource Group** and **Azure Container Registry**, publishing the application containers, provisioning backing services such as PostgreSQL and Redis, and deploying the WebApp and microservices to Azure Container Apps.

You will also examine how the cloud environment differs from local development, particularly when working with backing services and persistent data volumes. You will adjust the Aspire configuration where necessary to make the application suitable for deployment.

Finally, you will verify the deployed services through the **Azure portal** and **Aspire dashboard**, inspect endpoints and configuration, and use application logs to troubleshoot the deployment. By the end of the chapter, you will have taken the eShop application from a locally orchestrated Aspire solution to a distributed application running in Azure Container Apps.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_12_1.png)<br>
**Figure 12.1 – Architecture diagram showing the eShop microservices (WebApp, Catalog, Basket, RabbitMQ, PostgreSQL, Redis, Keycloak) being deployed to Azure Container Apps, with Azure Container Apps icons and deployment arrow**

In this chapter, we'll be covering the following topics:

* Overview of Azure Container Apps
* Managing data volumes and backing services in Azure Container Apps
* Deploying our Aspire application to Azure Container Apps
* Verifying the deployment in the **Azure portal**
* Testing the deployment
* Cleaning up Azure resources with the `azd down` command

# Overview of Azure Container Apps

In this section, we are going to learn what Azure Container Apps is and how to deploy our Aspire project to it.

Azure Container Apps is Microsoft's *managed serverless platform* for hosting containerized applications and microservices. It is well suited to distributed solutions built with Aspire because it handles much of the underlying container orchestration, allowing you to focus on application development rather than infrastructure management. It also provides built-in scaling and integrated observability, making it a practical deployment target for Aspire-based microservices.

Azure Container Apps offers several advantages for deploying Aspire-based microservices. Each microservice can scale independently according to demand, and the platform supports event-driven scaling through **KEDA** (<https://keda.sh/>), allowing services to scale in response to triggers such as queue messages. It also provides built-in revision management for deploying and managing application updates. Optional Dapr integration (<https://aspire.dev/integrations/frameworks/dapr/dapr-get-started/>) can further support distributed application patterns such as service invocation and pub/sub messaging.

The Azure Developer CLI (`azd`) also simplifies deployment. Rather than manually managing complex orchestration files, you can use `azd` from your local development environment or **CI/CD** pipeline to provision Azure resources and deploy the application.

When you deploy an Aspire application, its microservices are packaged as container images, while the backing services and other dependencies defined in AppHost are provisioned or connected according to the deployment configuration. Azure Container Apps then runs the application containers in a managed environment, while Azure services such as Azure Container Registry provide the supporting infrastructure required for deployment.

To move your Aspire application to Azure Container Apps, you will use three main Azure Developer CLI commands: `azd init`, `azd up`, and `azd down`:

* `azd init`: Initializes the Aspire application for Azure deployment. It prompts for details such as the environment name and Azure region. It also creates the local configuration required by Azure Developer CLI, including the `.azure` environment folder and, where applicable, an `azure.yaml` project configuration file.
* `azd up`: Provisions the Azure resources required by the application and deploys the Aspire solution. It builds the application containers, pushes the images to Azure Container Registry, creates resources such as the Azure Container Apps environment and other configured dependencies, and deploys the microservices with the required environment configuration and service-discovery settings.
* `azd down`: Removes the Azure environment and its provisioned resources, including the deployed container apps and associated dependencies. The `azd down` command is useful for cleaning up development, test, or prototype environments and avoiding unnecessary Azure costs.

With the deployment workflow established, the next step is to consider how the backing services in your Aspire application handle persistent data when they move from local development to Azure Container Apps.

# Managing data volumes and backing services in Azure Container Apps

A **data volume** is storage mounted to a container so that application data can persist independently of the container itself. This is important for stateful backing services such as PostgreSQL, Redis, RabbitMQ, and Keycloak, which might need to retain databases, messages, configuration, or other state even when a container is restarted or recreated.

During local development with Aspire, you can use the `WithDataVolume()` extension method to attach persistent storage to these backing-service containers. However, this local Docker-volume approach does not translate directly to Azure Container Apps. Azure Container Apps uses its own storage mechanisms, such as Azure Files. The behavior and permissions of these mounted file systems can differ from those of local Docker volumes.

The following code in your AppHost `Program.cs` file how these backing services might initially be configured with data volumes during local development:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Backing Services
var postgres = builder
    .AddPostgres("postgres")
    .WithPgAdmin()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var catalogDb = postgres.AddDatabase("catalogdb");
var cache = builder
    .AddRedis("cache")
    .WithRedisInsight()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var rabbitmq = builder
    .AddRabbitMQ("rabbitmq")
    .WithManagementPlugin()
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var keycloak = builder
    .AddKeycloak("keycloak", 8080)
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

When the same configuration is deployed to Azure Container Apps, some stateful containers might encounter compatibility issues with the mounted storage. For example, a discussion of this issue on GitHub (<https://github.com/microsoft/aspire/issues/6671>) shared by the Aspire community documents this problem with PostgreSQL, showing that using `WithDataVolume()` can cause the container to fail during startup because PostgreSQL cannot apply the required permissions to the mounted data directory.

This means that `WithDataVolume()` should not be assumed to provide the same persistence behavior in Azure Container Apps that it provides during local development. For production workloads, a managed service such as Azure Database for PostgreSQL is generally a better choice for stateful data. If a containerized backing service must retain its own state, the persistent-storage configuration should be designed and tested specifically for Azure Container Apps rather than relying on the local Docker-volume setup.

To address this, we can wrap the `WithDataVolume` calls in a conditional statement that checks if the execution context is in run mode.

In the `AppHost Program.cs` file, first, comment out the direct use of `WithDataVolume` for each backing service:

```cs
var postgres = builder
    .AddPostgres("postgres")
    .WithPgAdmin()
    //.WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

Then, add an `if` statement to conditionally apply `WithDataVolume` only when running locally:

```cs
if (builder.ExecutionContext.IsRunMode)
{
    // Data volumes don't work on ACA for Postgres so only add when running locally
    postgres.WithDataVolume();
}
```

You should apply this pattern to all backing services that previously used `WithDataVolume`. The following code demonstrates the adjustment for all relevant services:

```cs
var builder = DistributedApplication.CreateBuilder(args);
// Backing Services
var postgres = builder
    .AddPostgres("postgres")
    .WithPgAdmin()
    //.WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var catalogDb = postgres.AddDatabase("catalogdb");
var cache = builder
    .AddRedis("cache")
    .WithRedisInsight()
    //.WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var rabbitmq = builder
    .AddRabbitMQ("rabbitmq")
    .WithManagementPlugin()
    //.WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
var keycloak = builder
    .AddKeycloak("keycloak", 8080)
    //.WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
if (builder.ExecutionContext.IsRunMode)
{
    // Data volumes don't work on ACA for backing services, so only add when running locally
    postgres.WithDataVolume();
    cache.WithDataVolume();
    rabbitmq.WithDataVolume();
    keycloak.WithDataVolume();
}
```

This approach allows you to avoid exceptions when deploying to Azure Container Apps, while still supporting local development scenarios where data volumes are needed.

If you require production-grade backing services, consider using Azure-managed alternatives such as Azure Database for PostgreSQL Flexible Server instead of a containerized PostgreSQL, Azure Service Bus instead of RabbitMQ, and Azure Identity instead of Keycloak. For now, you can proceed with the conditional logic in your `Program.cs` file to ensure compatibility with Azure Container Apps.

You are now ready to deploy your application to Azure Container Apps.

# Deploying our Aspire application to Azure Container Apps

Now that you understand how Azure Container Apps hosts Aspire-based applications and how backing services should be handled in Azure, you are ready to deploy the eShop application. In this section, you will prepare your local environment, initialize the Aspire project for Azure deployment, provision the required Azure resources, and deploy the application using Azure Developer CLI (azd). You will then verify the deployed resources and services in the Azure portal.

## Prerequisites and setup verification

Before starting the deployment, make sure you have an Azure account, tools, and Aspire application available.

To get started, you need to meet the following prerequisites:

1. Have an Azure subscription that allows you to provision resources such as resource groups and Azure Container Apps. If you do not already have an account, you can create one using the following link: <https://azure.microsoft.com/en-in/pricing/purchase-options/azure-account>. The Azure account creation page provides options to start with a free account or choose a pay-as-you-go plan.
2. Install the Azure Developer CLI (azd) on your computer (<https://learn.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)>.
3. Ensure that the Aspire application you want to deploy is available locally.
4. After completing these prerequisites, verify that the Azure Developer CLI is installed and that you can authenticate with Azure.

Next, open a terminal and check the installed version:

```sh
azd version
```

Then authenticate with your Azure account:

```sh
azd auth login
```

After successful authentication, you will see confirmation that you are logged in.

You can also visit the Azure portal at [portal.azure.com](https://portal.azure.com) to verify the current state of your subscription and confirm that the resources for this deployment have not yet been created.

Once authentication is complete, navigate to the root directory of your Aspire solution. For example, if your project is in `C:\Users\PC\source\repos\eshop‑distributed`, use the following command:

```sh
cd C:\Users\PC\source\repos\eshop-distributed
```

Running the deployment commands from the solution root allows `azd` to locate the Aspire AppHost project and the configuration associated with the application.

## Initializing the Aspire application for Azure deployment

With the prerequisites verified and the terminal positioned at the solution root, the next step is to initialize the application for Azure deployment. For example, after navigating to the solution root, your command prompt might look like this:

```sh
C:\Users\PC\source\repos\eshop-distributed> azd init
```

`The azd init` command scans the current directory for an Aspire application, detects the available services, and guides you through creating an Azure Developer CLI environment. During initialization, you confirm the detected application and provide an environment name, such as `myaspire`. The command then generates the files required for the deployment workflow, including `azure.yaml`, which defines how azd builds and deploys the application to Azure.

## Provisioning and deploying the application

Once initialization is complete, the application is ready for provisioning and deployment. Run the following command in the same directory:

```sh
azd up
```

`The azd up` command provisions the Azure resources required by the application and deploys the services. You will be prompted to select your Azure subscription and region.

After you make these selections, Azure Developer CLI begins provisioning the required infrastructure. For this application, the deployment creates resources such as a resource group, an Azure Container Registry, a Log Analytics workspace, and an Azure Container Apps environment.

During provisioning, `azd` creates the required Azure resources, including a resource group. In this example, the resource group is named `rg‑myaspire`.

Once the infrastructure is available, `azd` proceeds with deploying the application services. Each microservice and backing service is packaged and deployed as a separate container app.

During deployment, the terminal displays progress information similar to the following:

```sh
azd up
Select an Azure Subscription to use: 1. Free Trial
Retrieving locations...
Provisioning Azure resources
Subscription: Free Trial
Location: East US 2
Creating/Updating resources
Done: Resource group: rg-myaspire
Done: Container Registry: acrdee5rx7z6rbzw
Done: Log Analytics workspace: law-dee5rx7z6rbzw
Creating/Updating resources (Container Apps Environment)
Deploying services (azd deploy)
Done: Deploying service basket
Endpoint:
https://basket.internal.jollyglacier-9497df4a.eastus2.azurecontainerapps.io/
Done: Deploying service cache
Endpoint:
https://cache.internal.jollyglacier-9497df4a.eastus2.azurecontainerapps.io/
Done: Deploying service catalog
Endpoint:
https://catalog.internal.jollyglacier-9497df4a.eastus2.azurecontainerapps.io/
Done: Deploying service keycloak
Endpoint:
https://keycloak.internal.jollyglacier-9497df4a.eastus2.azurecontainerapps.io/
Done: Deploying service postgres
Endpoint:
https://postgres.internal.jollyglacier-9497df4a.eastus2.azurecontainerapps.io/
Done: Deploying service rabbitmq
Endpoint:
https://rabbitmq.internal.jollyglacier-9497df4a.eastus2.azurecontainerapps.io/
Done: Deploying service webapp
Endpoint:
https://webapp.jollyglacier-9497df4a.eastus2.azurecontainerapps.io/
Aspire Dashboard:
https://aspire-dashboard.ext.jollyglacier-9497df4a.eastus2.azurecontainerapps.io/
```

The generated names and URLs will vary depending on your Azure environment and deployment.

In this deployment, the backing services and internal microservices use endpoints containing `.internal`, indicating that they are accessible only from within the Azure Container Apps environment. The web app does not use an internal endpoint because it is configured for external access.

After the deployment completes successfully, `azd` displays the endpoints for the deployed services together with a link to the **Aspire dashboard**. You can use these endpoints to confirm that the application has been deployed and that the services are running.

# Verifying the deployment in the Azure portal

After deployment, open the Azure portal and navigate to the resource group created for the environment, such as `rg‑myaspire`.

The resource group should contain the Azure resources provisioned during deployment, including the Container Apps environment, individual container apps, Container Registry, Log Analytics workspace, and other supporting resources.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_12_2.png)<br>
**Figure 12.2 – Azure portal with the resource group `rg‑myaspire` selected, listing resources such as the container registry, container apps for each microservice and backing service, and the container apps environment**

You can inspect the individual container apps to verify their status, endpoints, configuration, and logs. The externally accessible web app endpoint allows you to open the deployed eShop application and confirm that the frontend is running.

You can also open the **Aspire dashboard** using the URL displayed at the end of the deployment output. The dashboard provides a consolidated view of the distributed application and helps you inspect the status and behavior of its services.

With the application successfully deployed and the resources verified, you can proceed to test the communication between the deployed microservices and review application logs for troubleshooting.

# Testing the deployment

With the deployment verified at the environment level, you can now examine individual services to confirm that they are running correctly and configured as expected.

Let's inspect the configuration of a specific microservice. Select the **basket container app** from the list. This opens the overview page for the Basket microservice, where you can review its status, environment, application URL, and link to the Aspire dashboard.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_12_3.png)<br>
**Figure 12.3 – Overview page of the basket container app, including its status, environment, and related links**

To examine the environment variables injected into the basket microservice, in the left sidebar, select the **Containers** section. Then, select the **Environment variables** tab.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_12_4.png)<br>
**Figure 12.4 – Basket microservice environment variables**

Here, you will see all environment variables related to the Basket microservice. The variables include service discovery endpoints for the Catalog and keycloak integrations, with values generated by Azure Container Apps. The endpoints use internal links such as `catalog.internal` and `keycloak.internal`, reflecting service discovery values injected by Aspire.

You will also find two connection strings for the distributed cache and RabbitMQ backing services. Azure Container Apps stores these as secrets, ensuring secure configuration management. All of these settings are handled automatically by the deployment process.

You can repeat this process to inspect the configuration of other container apps in the deployment.

To further explore your deployment, open the **Aspire dashboard** using the **URL** displayed in the terminal at the end of the `azd up` deployment output. The dashboard lists the microservices and backing services in the application together with their endpoints and runtime information.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_12_5.png)<br>
**Figure 12.5 – Aspire dashboard listing the microservices and backing services in the application**

From the Aspire dashboard, open the `webapp` frontend. Because the web application is configured for external access, you can open it directly in the browser and interact with the deployed Blazor application. When you open the web application, you will see the Blazor web interface.

To test the integration with the Catalog microservice, select the **Products** link in the Blazor web application. The application will communicate with the Catalog microservice, retrieve the product list, and display it in **HTML** format.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_12_6.png)<br>
**Figure 12.6 – Retrieved product list**

If you refresh the page, the response will come from the output cache, demonstrating successful integration with Redis for output caching.

You can also use the **Traces** view in the **Aspire dashboard** to inspect the request flow. When the Products page requests data, the trace shows the call from the WebApp to the Catalog microservice. If a subsequent request is served from the output cache, the WebApp does not repeat the downstream call to Catalog, allowing you to confirm that output caching is working as expected.

These checks confirm that the application has been deployed successfully to Azure Container Apps and that the web app, microservices, backing services, and application configuration are working together as expected.

With the deployment now tested and the application behavior verified, the final step is to remove the Azure resources created for this environment when they are no longer needed.

# Cleaning up Azure resources with the azd down command

After deploying your Aspire application to Azure Container Apps, it is important to clean up all Azure resources to avoid unnecessary costs and maintain a tidy environment. You can use the `azd down` command to remove all deployed resources, including container apps, resource groups, and supporting infrastructure.

To delete all resources associated with your deployment, open your Windows terminal and navigate to the solution folder where you previously ran the `azd up` command. Run the following command to initiate the cleanup process:

```sh
azd down
```

When prompted, review the confirmation message listing the resource group and all associated services that will be deleted. Type `y` or `yes` and press *Enter* to confirm and proceed with the deletion.

The command removes the Azure resources provisioned for the environment, including the Container Apps, Container Apps environment, registry, and other supporting infrastructure associated with the deployment.

The deletion process can take up to 15 minutes. Once the process is complete, refresh the Azure portal to confirm that the resource group no longer exists. You should see that the `rg‑myaspire` resource group is no longer present, and there are no remaining resources associated with your application.

# Summary

In this chapter, we established a complete workflow for deploying the eShop Aspire application to Azure Container Apps using the Azure Developer CLI (azd). We began by exploring Azure Container Apps as a deployment target for Aspire-based distributed applications, then initialized the application with `azd init` and used `azd up` to provision the required Azure resources and deploy the application. We also examined how data persistence and backing services need to be handled differently in the cloud, and verified the deployed services, configuration, endpoints, and request flows through the Azure portal and Aspire dashboard.

We also distinguished between externally accessible components, such as the WebApp, and services that communicate through internal endpoints within the Azure Container Apps environment. Finally, after testing the deployed application and its integrations, we used `azd down` to remove the provisioned Azure resources when they were no longer required. Together, these steps gave us an end-to-end workflow for deploying, inspecting, testing, and cleaning up an Aspire-based distributed application in Azure.

With the eShop microservices, communication patterns, and cloud deployment now in place, we are ready to extend the application with intelligent capabilities. In *[Chapter 13](https://subscription.packtpub.com/book/programming/9781808492778/13)*, we will introduce generative **AI** into the eShop application using `Microsoft.Extensions.AI`, explore local and cloud-based language models, and begin building AI-powered features such as customer-support chat and semantic search.

