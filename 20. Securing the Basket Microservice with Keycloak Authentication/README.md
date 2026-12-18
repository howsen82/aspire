## Securing the Basket Microservice with Keycloak Authentication

In the previous chapter, we established asynchronous communication between the Catalog and Basket microservices using RabbitMQ and MassTransit. With the communication paths between the services now in place, the next step is to secure access to the application.

In this chapter, we will introduce **Keycloak** as the **identity and access management** provider for the distributed application and integrate it with Aspire. We will first look at the role of Keycloak and how it supports authentication and authorization through OAuth 2.0 and OpenID Connect. We will then add Keycloak as a backing service in AppHost and configure the identity settings required by the application.

Next, we will create a realm, register a client, and add a test user in Keycloak before configuring the Basket microservice to validate **JWT** bearer tokens. Finally, we will protect the Basket endpoints and test the authentication flow by comparing requests made with and without a valid access token.

By the end of the chapter, the Basket microservice will be protected by centralized authentication, providing a secure foundation for controlling access to the application as the distributed architecture continues to grow.

In this chapter, we'll be covering the following topics:

* Understanding Keycloak identity and access management
* Integrating Keycloak Hosting with Aspire
* Configuring Keycloak for the eShop application
* Securing the Basket microservice with Keycloak
* Testing and observing the secured Basket **API**

# Understanding Keycloak identity and access management

After completing both synchronous and asynchronous communication between the Catalog and Basket microservices, our next step is to develop identity operations using Keycloak authentication. Keycloak is an open-source identity and access management platform for modern applications and services.

Keycloak supports features such as **single sign-on**, allowing users to authenticate once and access multiple applications; **identity brokering** and **social login** through external identity providers; **user federation** with existing identity stores; and centralized management of users, roles, clients, and permissions. Instead of implementing authentication, credential management, token issuance, and related identity functionality independently in each microservice, you can centralize those responsibilities in Keycloak.

Centralizing these concerns reduces the amount of authentication code that individual application services need to maintain. It also gives you a consistent location from which to manage identities and access policies as the application grows.

For the eShop application, Keycloak will act as the identity provider for the Basket microservice.

The authentication flow relies on **OAuth 2.0** and **OpenID Connect**.

OAuth 2.0 is an authorization framework that allows applications to obtain access to protected resources on a user's behalf. OpenID Connect builds an identity layer on top of OAuth 2.0, allowing applications to authenticate users and obtain information about their identity.

In our application, Keycloak issues a signed access token after the user authenticates. The client then includes that token when calling the Basket API:

```markdown
User
  |
  | Authenticate
  v
Keycloak
  |
  | Access token
  v
Client
  |
  | Authorization: Bearer <token>
  v
Basket API
```

```mermaid
flowchart TD
    User["User"] -->|"Authenticate"| Keycloak["Keycloak"]
    Keycloak -->|"Access token"| Client["Client"]
    Client -->|"Authorization: Bearer &lt;token&gt;"| BasketAPI["Basket API"]
```

The Basket microservice validates the token before allowing the request to reach an endpoint that requires authorization. Requests without an acceptable token are rejected with an `HTTP 401 Unauthorized` response.

With the role of Keycloak established, you can now add it to the distributed application.

# Integrating Keycloak Hosting with Aspire

We will use Keycloak as our authentication and authorization provider by integrating it with Aspire. For this integration, we will configure both the hosting and client sides. The hosting integration adds and orchestrates the Keycloak resource in AppHost, while the client integration enables the Basket microservice to use Keycloak for authentication.

Let's start with the hosting integration.

To add Keycloak hosting integration to your Aspire solution:

1. Open Visual Studio and navigate to your **AppHost** project.
2. Right-click on the **Dependencies** node and select **Add Aspire package**.
3. In the **NuGet Package Manager**, filter for integration and hosting packages.

   Check the **Include prerelease** option, as the Keycloak package is a prerelease version.

4. Scroll down or use the **search bar** in the **Browse** section to find the `Aspire.Hosting.Keycloak` package.

5. Select the `Aspire.Hosting.Keycloak` package and install it under your AppHost project.

Once installed, verify that the package reference appears in your AppHost project file. The following line in the project file should confirms the addition of `Aspire.Hosting.Keycloak` as a package reference.

```csproj
<PackageReference Include="Aspire.Hosting.Keycloak" Version="13.0.0-preview.1.25560.3" />
```

Next, to configure Keycloak as a backing service in your infrastructure code, open the AppHost `Program.cs` file and define the Keycloak resource alongside PostgreSQL, Redis, and RabbitMQ (under the *Backing Services* section). This ensures that Keycloak runs as a container alongside your other services and persists its data across restarts:

```cs
var keycloak = builder
    .AddKeycloak("keycloak", 8080)
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

`AddKeycloak` adds a Keycloak container named `keycloak` and exposes its HTTP service on port `8080`. `WithDataVolume()` provides persistent storage for its data, while the persistent container lifetime prevents the Keycloak configuration from being discarded unnecessarily between application runs.

After defining the Keycloak resource, you need to add a reference to it in the project that requires authentication. In this case, you are securing only the Basket microservice, so you add the reference specifically to the Basket project definition. This allows the Basket microservice to access environment variables such as the Keycloak connection string and automatically discover and communicate with Keycloak to secure its endpoints.

The following code shows how to add the Keycloak reference and ensure the Basket service waits for Keycloak to be ready:

```cs
var basket = builder
    .AddProject<Projects.Basket>("basket")
    .WithReference(cache)
    .WithReference(catalog)
    .WithReference(rabbitmq)
    .WithReference(keycloak)
    .WaitFor(cache)
    .WaitFor(rabbitmq)
    .WaitFor(keycloak);
```

The `WithReference(keycloak)` call makes the Keycloak connection information available to the Basket microservice through Aspire's configuration mechanism. `WaitFor(keycloak)` ensures that the Basket microservice does not start depending on Keycloak before the identity provider is ready.

Why did we add the Keycloak reference and `wait` condition only to the Basket project? In a typical e-commerce architecture, the Catalog microservice remains public so anyone can browse products without logging in. The Basket microservice, however, handles user-specific data that must be protected from unauthenticated access. Therefore, we secure the Basket service and configure Aspire to wait for Keycloak, while intentionally leaving the Catalog open.

After adding these lines of code and including the Keycloak resources, let's set the AppHost project as the startup project and run it. To spin up the Keycloak container, make sure your Docker Desktop is running in the background. The Aspire dashboard should now display `keycloak` alongside the existing application resources.

Before we open the Keycloak management dashboard, let's verify that the Basket microservice has received the Keycloak service discovery information. Select the `basket` project in the **Resources** view and inspect its environment variables.

You should find a **service discovery endpoint** named `services__keycloak__http__0`, which points to `http://localhost:8080` in this example.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_1.png)<br>
**Figure 10.1 – Service discovery endpoint for Keycloak**

Next, select the `keycloak` container and inspect its environment variables. Locate `KEYCLOAK_ADMIN` and `KEYCLOAK_ADMIN_PASSWORD`, which provide the administrator credentials for the Keycloak management dashboard. Copy the administrator password to your clipboard.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_2.png)<br>
**Figure 10.2 – `KEYCLOAK_ADMIN` and `KEYCLOAK_ADMIN_PASSWORD` values for logging in to the Keycloak management dashboard**

Now, open the Keycloak HTTP endpoint from the Aspire dashboard. This takes you to the Keycloak management login page at `http://localhost:8080`.

Enter `admin` as the username, and paste the password you copied from the environment variables.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_3.png)<br>
**Figure 10.3 – Keycloak management login screen**

Select **Sign In** to open the Keycloak management dashboard.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_4.png)<br>
**Figure 10.4 – Keycloak after signing in**

From this dashboard, you can configure the realms, clients, users, and other identity settings required by the eShop application.

With Keycloak running and accessible, you can now configure the identity information required by our application.

# Configuring Keycloak for the eShop application

With Keycloak running as part of the Aspire application, the next step is to configure it for the eShop authentication flow. In this section, we will create the `eshop` realm, register an OpenID Connect client, add a test user, and obtain an access token. We will then inspect the token to confirm that it contains the claims required by the Basket microservice when validating authenticated requests.

## Creating a Keycloak realm

Keycloak organizes users, applications, roles, and authentication settings into **realms**. A realm provides an isolated identity-management boundary, allowing one Keycloak server to support multiple applications or environments independently.

We'll begin by creating a new realm definition:

1. Open the **Keycloak management dashboard**.
2. Select the drop-down menu at the top left to access realm options.
   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_5.png)<br>
**Figure 10.5 – Drop-down menu at the top left (labeled Keycloak master)**
3. Select the **Create realm** button.
4. In the **Realm name** field, enter `eshop`.
   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_6.png)<br>
**Figure 10.6 – The "Create realm" window**
5. Ensure the **Enabled** toggle is set to **On**.
6. Select the **Create** button to create the realm.

Before continuing with the remaining configuration, make sure that the new realm is selected. The client and user that you create next should belong to the `eshop` realm rather than Keycloak's default `master` realm.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_7.png)<br>
**Figure 10.7 – eshop realm selected**

## Registering the OpenID Connect client

The next step is to register the application that will request authentication from Keycloak.

With the `eshop` realm selected, create a client definition:

1. Select the **Clients** button in the left sidebar.
2. Select the **Create client** button.
   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_8.png)<br>
**Figure 10.8 – Create client screen**
3. In the **Client ID** field, enter `eshop‑client`.
4. Leave the **Client type** as **OpenID Connect**.
5. Scroll down and leave the remaining configurations as default.
6. Select the **Next** button to proceed to **Capability config**.
   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_9.png)<br>
**Figure 10.9 – Capability config screen**
7. Leave the **Capability config** settings as default (**Standard flow** and **Direct access grants** enabled).
8. Select **Next** to reach login settings.
9. Do not change any login settings.
10. Scroll down and select the **Save** button to create the client.

This client represents the application requesting tokens from Keycloak.

Once you create the client, save the configuration.

## Creating a test user

Next, we need to create a user that can authenticate against the `eshop` realm:

1. Select the **Users** button in the left sidebar.
2. Select the **Create new user** button.
   ![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_10.png)<br>
**Figure 10.10 – Create new user screen**
3. Set **Email verified** to **On**.
4. Enter `test` as the **Username**.
5. Enter `test@test.com` as the **Email**.
6. Enter `test` as the **First name** and `test` as the **Last name**.
7. Select the **Create** button to add the user.
8. Set a password for the new user.
   1. Go to the **Credentials** tab for the user.
   2. Select the **Set password** button.
   3. Enter `1234` as the password and confirm it.
   4. Ensure **Temporary** is set to **Off**.
   5. Select the **Save** button.

This deliberately simple password is suitable only for the local sample. Use appropriately strong credentials and credential policies in real environments..

At this point, Keycloak has the three pieces required for the test authentication flow: the `eshop` realm, the `eshop‑client` client, and the `test` user.

The next step is to verify that this configuration can successfully issue an **access token** for the user. To do that, you will send a request to the OpenID Connect token endpoint exposed by the `eshop` realm.

## Requesting an access token

Keycloak exposes an OpenID Connect token endpoint for each realm. You need to use the Keycloak token endpoint with the configurations you just created. The endpoint format is:

```http
https://your-keycloak-server/realms/your-realm-name/protocol/openid-connect/token
```

For your setup, the endpoint is:

```http
http://localhost:8080/realms/eshop/protocol/openid-connect/token
```

You can call this endpoint from an `.http` file in Visual Studio.

You need the following configuration parameters for the token request:

```http
grant_type = password
client_id = eshop-client
scope = email openid
username = test
password = 1234
```

With these definitions and configurations in place, you are ready to obtain an access token from Keycloak and use it to secure your Basket microservice endpoints.

To obtain a token from your Keycloak identity provider and use it to secure your Basket microservice, you need to configure and send an `HTTPPOST` request with the required parameters.

This request uses the **password grant type**, the previously created `eshop‑client`, and the test user's credentials to request an access token from Keycloak.

Next, open Visual Studio and navigate to the `Basket.http` file in your Basket microservice project. At the end of this file, add a new HTTP `POST` request to obtain the token from Keycloak:

```http
POST http://localhost:8080/realms/eshop/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded
grant_type=password&client_id=eshop-client&scope=openid email&username=test&password=1234
```

After defining this HTTP `POST` request, send the request from within Visual Studio. You will receive a response containing the access token, expiration time, refresh token, and other details.

The response body includes the following fields:

```json
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 300,
    "refresh_expires_in": 1800,
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "id_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "not-before-policy": 0,
    "session_state": "5885c24a-ce58-4275-840c-cc1cbba06c85",
    "scope": "openid email profile"
}
```

You will use the `access_token` from this response to call secured endpoints in your Basket microservice.

Copy the access token and navigate to <https://jwt.io> to inspect its contents. Paste the access token into the decoder to view the decoded values and payloads.

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_11.png)<br>
**Figure 10.11 – Decoded values and payloads**

The decoded JSON Web Token includes fields such as `realm_access`, `roles`, `resource_access`, `scope`, `email_verified`, `name`, `preferred_username`, and `email`. These values reflect the roles and claims assigned to your test user in the Keycloak realm.

This inspection step helps you verify the structure and claims of the token you will use to secure your Basket microservice endpoints.

The next step is to integrate Keycloak authentication into your Basket microservice and secure its endpoints using the access token you have obtained.

# Securing the Basket microservice with Keycloak

Now that Keycloak is configured to issue tokens, we can integrate it with the Basket microservice. In this section, we will add the Keycloak client integration, configure authentication and authorization in the ASP.NET Core pipeline, and protect the Basket endpoints so that they require an authenticated caller.

## Integrating Keycloak with the Basket microservice

After installing the required Keycloak client package, the next step is to configure the Basket microservice to use Keycloak for authentication and authorization. This involves registering the authentication services with the dependency injection container and adding the corresponding middleware to the HTTP request pipeline.

Right-click on the **Dependencies** node in the Basket microservice and select **Add Aspire package**. Search for the prerelease (check the **Include prerelease** option) `Aspire.Keycloak.Authentication` package. This is the client-side integration that connects the ASP.NET Core authentication system with the Keycloak resource orchestrated through Aspire. Install this package under the Basket microservice. Confirm the installation by checking the Basket project's `.csproj` file, where you should see the following line:

```csproj
<PackageReference Include="Aspire.Keycloak.Authentication" Version="13.0.0-preview.1.25560.3" />
```

Then, open the `Program.cs` file in the Basket microservice to register the required authentication and authorization services.

The Basket microservice already registers its Redis cache, `BasketService`, Catalog HTTP client, and MassTransit messaging configuration. Add authentication and authorization alongside these existing services. The following code registers Keycloak JWT bearer authentication with the dependency injection container, using the `keycloak` service, the `eshop` realm, and the required token-validation options:

```cs
builder.Services
    .AddAuthentication()
    .AddKeycloakJwtBearer(
        serviceName: "keycloak",
        realm: "eshop",
        configureOptions: options =>
        {
            options.RequireHttpsMetadata = false;
            options.Audience = "account";
        });
builder.Services.AddAuthorization();
```

In the preceding snippet, `AddAuthentication`() registers ASP.NET Core authentication services, while `AddKeycloakJwtBearer()` configures JWT bearer authentication against the Keycloak realm. The `serviceName` is set to keycloak to match the Keycloak resource defined in **AppHost**, and the realm is set to eshop. The additional options specify how incoming tokens should be validated: `RequireHttpsMetadata` = false allows the local development setup to use HTTP, while Audience = "account" specifies the audience expected in accepted tokens. We use "account" here because it is Keycloak's default audience, but a production setup would configure a dedicated audience or client scope for the microservices. Finally, `AddAuthorization()` registers the services required to apply authorization policies to protected endpoints.

After registering these services, you must activate **authentication** and **authorization** in the **HTTP** request pipeline. Add the lines `app.UseAuthentication();` and `app.UseAuthorization();` after mapping your endpoints:

```cs
var app = builder.Build();
app.MapDefaultEndpoints();
app.UseAuthentication();
app.UseAuthorization();
app.MapBasketEndpoints();
app.UseHttpsRedirection();
app.Run();
```

`app.UseAuthentication()` ensures the authentication middleware checks JWT tokens on incoming requests, and `app.UseAuthorization()` enforces authorization policies and attributes.

Registering authentication tells the application how to verify a caller's identity, but it does not automatically restrict access to every API endpoint. You still need to specify which endpoints should be accessible only to authenticated users, for example by applying `RequireAuthorization()`.

## Protecting the Basket endpoints

To secure our Basket microservice endpoints, you need to enforce authorization on each operation so that only requests with a valid token are allowed access. This ensures that every endpoint checks for a valid JWT token, and if a token is missing or invalid, the response will be either `401 Unauthorized` or `403 Forbidden`.

Open `BasketEndpoints.cs` in the `Endpoints` folder of the Basket project.

The Basket endpoints currently allow operations such as retrieving a basket, updating it, and deleting it. Add `RequireAuthorization()` to the endpoints that should be available only to authenticated users. For each endpoint definition, add the `.RequireAuthorization()` extension method at the end of the endpoint configuration chain.

For example, to secure the `GET` operation by username, add `.RequireAuthorization()` after the `Produces` section:

```cs
group.MapGet("/{userName}", async (string userName, BasketService service) =>
{
    var shoppingCart = await service.GetBasket(userName);
    if (shoppingCart is null)
    {
        return Results.NotFound();
    }
    return Results.Ok(shoppingCart);
})
    .WithName("GetBasket")
    .Produces<ShoppingCart>(StatusCodes.Status200OK)
    .Produces(StatusCodes.Status404NotFound)
    .RequireAuthorization();
```

Repeat this process for the `POST (Upsert)` and `DELETE` operations. For each, add `.RequireAuthorization()` at the end of the endpoint definition to ensure that all routes require a valid JWT token.

The following code secures the `POST (Upsert)` endpoint:

```cs
group.MapPost("/", async (ShoppingCart shoppingCart, BasketService service) =>
{
    await service.UpdateBasket(shoppingCart);
    return Results.Created("GetBasket", shoppingCart);
})
    .WithName("UpdateBasket")
    .Produces<ShoppingCart>(StatusCodes.Status201Created)
    .RequireAuthorization();
```

The following code secures the `DELETE` endpoint:

```cs
group.MapDelete("/{userName}", async (string userName, BasketService service) =>
{
    await service.DeleteBasket(userName);
    return Results.NoContent();
})
    .WithName("DeleteBasket")
    .Produces(StatusCodes.Status204NoContent)
    .RequireAuthorization();
```

By adding `.RequireAuthorization()` to each endpoint, you ensure that every route in the Basket microservice is protected and only accessible with a valid Keycloak-issued JWT token.

We can move on to testing the authentication flow and observing the results in the Aspire dashboard.

# Testing and observing the secured Basket API

With authentication enabled and the Basket endpoints protected, the next step is to verify that the security flow works as expected. We will first confirm that a request without an access token is rejected, then obtain a token from Keycloak and use it to access the protected endpoints. Finally, we will inspect the resulting requests in the Aspire dashboard.

## Testing the secured Basket endpoints

We will use the `Basket.http` file in Visual Studio to send requests to the Basket microservice and verify the authentication behavior. As you know by now, this file contains HTTP requests for interacting with the Basket microservice, and you will update it to include the access token and authorization headers required for secure communication.

First, open `Basket.http` and send a request to one of the protected endpoints without including an access token:

```http
GET {{Basket_HostAddress}}/swn
Accept: application/json
```

Because the endpoint requires an authenticated caller and the request does not contain a valid bearer token, Basket responds with:

```markdown
401 Unauthorized
```

To authenticate the Basket requests, use the Keycloak token request introduced earlier in the *Requesting an access token* section. Send that request again from `Basket.http` to obtain a valid access token from Keycloak.

```http
POST http://localhost:8080/realms/eshop/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded
grant_type=password&client_id=eshop-client&scope=email openid&username=test&password=1234
```

![](https://static.packt-cdn.com/products/9781808492778/graphics/images/b40346-develop-ai-powered-distributed-architectures-with-net-aspire-and-genai_10_12.png)<br>
**Figure 10.12 – Keycloak access token**

After receiving the response, copy the access token and replace the current value of the `@accessToken` variable at the top of `Basket.http`.

```http
@Basket_HostAddress = https://localhost:7055/basket
@accessToken = eyJhbGciOiJSUzI...
```

Next, for each endpoint request (`GET`, `POST`, `DELETE`), add an `Authorization` header that uses the `Bearer` scheme and passes the access token variable. This ensures that every request to the Basket microservice is authenticated. Without that header, the protected endpoint rejects the request; with a valid Keycloak token, the request is authenticated and can proceed.

```http
GET {{Basket_HostAddress}}/swn
Accept: application/json
Authorization: Bearer {{accessToken}}
```

Send the request again. With a valid Keycloak-issued token, the request should succeed with a `200 OK` response and return the Basket data.

Apply the same authorization header to the `POST` request:

```http
POST {{Basket_HostAddress}}
Content-Type: application/json
Authorization: Bearer {{accessToken}}
{
  "UserName": "swn",
  "Items": [
    {
      "Quantity": 2,
      "Color": "Red",
      "Price": 0,
      "ProductId": 1,
      "ProductName": "Solar Powered Flashlight"
    },
    {
      "Quantity": 1,
      "Color": "Blue",
      "Price": 0,
      "ProductId": 2,
      "ProductName": "Hiking Poles"
    }
  ]
}
```

A successful request returns `201 Created`. You can send another `POST` request with modified basket items to verify that an authenticated caller can also update the basket.

Finally, add the bearer token to the DELETE request:

```http
DELETE {{Basket_HostAddress}}/swn
Content-Type: application/json
Authorization: Bearer {{accessToken}}
```

A successful deletion returns `204 No Content`. You can verify the result by sending the authenticated `GET` request again. If the basket has been deleted, the request returns `404 Not Found`.

These tests confirm that the Basket endpoints reject unauthenticated requests and allow requests carrying a valid Keycloak access token.

## Observing authentication in the Aspire dashboard

You can also use the Aspire dashboard to observe how these requests are handled across the distributed application.

Open the **Traces** view and inspect the requests sent to the Basket microservice. For example, the request sent without a bearer token should show a `401 Unauthorized` response. A subsequent request containing a valid Keycloak access token should pass authentication and continue to the Basket endpoint, where the requested data is retrieved from the distributed cache.

Together, the HTTP responses and Aspire traces confirm that Keycloak authentication is being enforced for the protected Basket endpoints.

# Summary

In this chapter, we secured the Basket microservice with Keycloak and integrated centralized identity and access management into the Aspire distributed application.

We began by examining the role of Keycloak and how OAuth 2.0 and OpenID Connect support token-based access to protected APIs. We then added Keycloak to AppHost as a backing service and connected it to the Basket microservice through Aspire.

Next, we configured Keycloak for the eShop application by creating the `eshop` realm, registering the `eshop‑client` OpenID Connect client, and adding a test user. After confirming that Keycloak could issue a JWT access token, we configured the Basket microservice to validate Keycloak-issued bearer tokens and protected its endpoints with `RequireAuthorization()`.

Finally, we tested the secured API by comparing unauthenticated requests with requests that included a valid bearer token. This confirmed that the Basket endpoints reject unauthorized access and allow authenticated requests to proceed.

With communication, messaging, caching, and authentication now in place across the backend services, the next step is to provide users with an interface for interacting with the application. In the next chapter, we will begin developing the Blazor web application, connect it to the Catalog microservice through Aspire service discovery, and build the first product-facing functionality for the distributed system.

