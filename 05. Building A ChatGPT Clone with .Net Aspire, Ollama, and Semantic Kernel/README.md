# 5 Building a ChatGPT clone with .NET Aspire, Ollama, and Semantic Kernel

### This chapter covers

* Fundamentals of large language models and how they can be hosted anywhere via Ollama
* Integrating .NET Aspire with Ollama
* Hosting a ChatGPT clone in .NET Aspire
* Building a custom user interface for an intelligent chat app

Large language models (LLMs), such as ChatGPT, Claude, and Copilot, have taken the world by storm. Everyone is talking about them, including both technical professionals and non-technical people. There are so many interesting things you can do with them.

But did you know that, as a .NET developer, you can relatively easily integrate any of these models into your application, regardless of what kind of application you are building and where you intend to run it? You can build any kind of AI functionality into your application, as long as LLMs support it. You can use any advanced LLM features, such as RAG and MCP. You can build chatbots, fully autonomous AI agents, you name it.

So, how do you do it? The answer is Semantik Kernel. It is a collection of .NET libraries that provide a simple interface to facilitate interactions between LLMs and custom code.

But it gets even better than this. Not all LLMs charge you extortionate amounts of money to use them. Some of them are completely free and open source with no strings attached. Some of them, like Meta's LLaMA, are free with some conditions. These are the models you can host yourself without relying on someone else's server. The technology that enables this is called Ollama. The good news is that Semantic Kernel supports it, and an existing .NET Aspire integration library is available.

In this chapter, you will learn how to integrate LLM functionality in your distributed .NET Aspire application. You will do so by building your own locally-hosted clone of ChatGPT with a custom-built user interface. And yes, we will host our own LLM!

## 5.1 Hosting an LLM anywhere with Ollama

To be able to build a ChatGPT-like AI system, we will need access to an LLM. We will be hosting our own LLM inside .NET Aspire. Our first step would be to enable the infrastructure component that will allow us to do this. The component we will add is an Ollama container.

If you haven't heard of Ollama before, it's a lightweight, developer-friendly platform for running LLMs locally or in controlled environments, without relying on cloud-hosted AI APIs. It provides a streamlined way to download, manage, and execute models like LLaMA, DeepSeek, Mistral, and Gemma directly on your machine, with simple commands and minimal setup. The full and rather long list of supported models can be found here:

<https://ollama.com/library>

One of Ollama's key benefits is local execution, which gives you full control over your data and model behavior. Since the models run on your own hardware, you avoid sending sensitive information to external servers, which can be critical for privacy, security, and regulatory compliance. Running locally also eliminates recurring API costs and reduces latency, since inference happens right on your system instead of making network calls to a remote service.

Another advantage is portability and flexibility. Ollama works on macOS, Linux, and Windows (via WSL), and it can run a variety of open-source models, letting you choose the best fit for your project rather than being locked into a single vendor's offering. Moreover, it's hosted inside a Docker container, which makes it deployable anywhere.

And the good news is, .NET Aspire can be fully integrated with Ollama. Let's see how. The complete application that we will be building in this chapter can be found here:

[https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/ChatGptClone/](https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/ChatGptClone/ChatGptClone)[ChatGptClone](https://github.com/fiodarsazanavets/dotnet-aspire-examples/tree/main/ChatGptClone/ChatGptClone)

### 5.1.1 Integrating Ollama with .NET Aspire

Typically, Ollama is hosted via a Docker container, which can be launched via a CLI command similar to the following:

```cs
docker run -d -p 11434:11434 --name ollama ollama/ollama
```

So, we can launch it in .NET Aspire as we would launch any other Docker container. But luckily for us, we don't have to, as Ollama has its own Aspire Integration library! While it's done via a community toolkit rather than an official component made by Microsoft, it still works perfectly. So we will use that.

To get started, you just need to add the following NuGet package reference to your .NET Aspire host project:

**CommunityToolkit.Aspire.Hosting.Ollama**

Next, we will need to set up the start-up code in the Aspire host. Listing 5.1 shows how it's done in the `AppHost.cs` (or `Program.cs`) file in the above-mentioned project:

##### Listing 5.1 Hosting Ollama in the Aspire host

```cs
var builder = DistributedApplication.CreateBuilder(args);

var ollama = builder.AddOllama("ollama")
    .WithLifetime(ContainerLifetime.Persistent)
    .WithDataVolume()
    .WithOpenWebUI();

var phi35 = ollama.AddModel("phi35", "phi3.5");

builder.AddProject<Projects.ChatGptClone_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WithHttpHealthCheck("/health")
    .WaitFor(phi35)
    .WithReference(phi35);

builder.Build().Run();
```

Let's break this code down step-by-step. We first create a standard distributed app builder for .NET Aspire and assign it to the builder variable. We then create an Ollama container with the following configuration:

1. We ensure that the container uses a persistent lifetime, so it doesn't have to be restarted every time the app is restarted, and we don't have to wait for a large model to be re-downloaded.
2. We store the persistent state in local data volumes via the `WithDataVolume()` invocation.
3. We then add a web-based ChatGPT-like UI for interacting with the Ollama container by invoking the `WithOpenWebUI()` method.

We add a model to Ollama via the `AddModel()` method. We can add any model we want that Ollama supports. In this example, I chose `phi3.5` because it's one of the smallest. It's "only" 2 GB, compared to several hundred GB for Meta's flagship LLaMa model. The first parameter of the method is the arbitrary name we assigned to the resource (in this case, **phi35**). The second parameter is the actual model name (**phi3.5**).

We then pass our model's reference into a web app via the `WithReference()` method. Since the web app depends on the model for its core functionality, we also pass the model reference into the `WaitFor()` method, ensuring that the web app won't start until the model is fully downloaded and launched.

Now, if we launch our application, we should have four items displayed in the dashboard, as Figure 5.1 demonstrates

##### Figure 5.1 Hosting Ollama in .NET Aspire

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/05__image001.png)

The **phi3.5** model will take a while to download when you launch the app for the first time, since even with its relatively small size, it's still quite sizable. You can monitor its progress by hovering over it. Both the custom UI app (**webfrontend**) and Ollama Open Web UI (**ollama-openwebui**) will be launched after the model has been downloaded and launched.

If you navigate to the Ollama Open Web UI, it provides a user interface very similar to what you may be familiar with via ChatGPT, as Figure 5.2 shows.

##### Figure 5.2 Ollama user interface

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/05__image002.png)

In a way, we are already done building a ChatGPT clone. We can already interact with the LLM and receive the answers we ask for. However, we came here to learn how to integrate chat completion functionality with our .NET-based AI agents and not just do what ChatGPT can already do. That's what enterprises do, as they can't just rely on the publicly accessible chatbots. They need to apply custom UIs, teach the LLMs their enterprise domains, and apply various guardrails so the users don't misuse the chatbot functionality. This is what the newly created niche of AI engineering is all about, and the demand for the skills required to work in this niche is growing rapidly. Therefore, our next step will be to integrate our setup with a tool that will allow us to do all of this: Semantic Kernel.

## 5.2 Adding Semantic Kernel

Semantic Kernel has several adaptor libraries designed to work with different types of LLM-hosting technologies, like OpenAPI, Microsoft Copilot, and Ollama. It represents the LLM client. Therefore, we will need to install the relevant packages in the application that will use the chat completion functionality. In our .NET Aspire example, it will be a hosted web application with the user interface exposed via the web front end. To enable Semantic Kernel, we will need to install the following Ollama-specific NuGet package in this application:

**Microsoft.SemanticKernel.Connectors.Ollama**

Please note that, at the time of writing, this package is in preview. Therefore, in order to install it, you need to include packages with pre-release versions. Now, with the package installed, we are ready to build our Semantic Kernel backend.

### 5.2.1 Building the chatbot back-end

We will then go to the `Program.cs` file of the project and add the following two namespace references:

```cs
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;
```

Now comes the tricky part. We need to use the service discovery mechanism provided by .NET Aspire to resolve the address of the Ollama container, as Semantic Kernel connects to Ollama via its URI or IP address. So, how do we do it?

With many services, we can just pass the container reference into the application and register a `HttpClient` instance with service discovery enabled, like this:

```cs
builder.Services.AddHttpClient("ollama", c =>
{
    c.BaseAddress = new Uri("http://ollama");
})
.AddServiceDiscovery();
```

In this case, the http://ollama URL (which is based on the assumption that the name we gave to our Ollama container is ollama) is resolved at runtime to the actual IP address of the Ollama container. However, this doesn't work with the Ollama community toolkit (at least, not at the time of writing).

This community toolkit wasn't originally designed to work with Semantic Kernel. Instead, the main client for it was the `OllamaSharp` library, represented by the `CommunityToolkit.Aspire.OllamaShar`p NuGet package in the .NET Aspire ecosystem. And, unlike Semantic Kernel, this library connects to an Ollama-hosted model via a connection string rather than an endpoint URI.

However, the good news is that service discovery works with the connection string. Another good news is that the actual endpoint address can be obtained from the connection string. Here's how you do it. First, we need to reference the following namespace:

```cs
using System.Data.Common;
```

Then, this is how we extract the connection string, which was passed into the service in the .NET Aspire host project as the reference to the phi3.5 model:

```cs
var phiConnectionString = builder.Configuration.GetConnectionString("phi35");
```

The **phi35** is the arbitrary name we previously gave to the resource that represents our model. The connection string is automatically inserted into the `ConnectionStrings` section of the settings under the key that matches that name.

Our next step is to extract the endpoint URI from the connection string. This is how we do it:

```cs
DbConnectionStringBuilder csBuilder = new()
{
    ConnectionString = phiConnectionString
};

if (!csBuilder.TryGetValue("Endpoint", out var ollamaEndpoint))
{
    throw new InvalidDataException(
        "Ollama connection string is not properly configured.");
}
```

Then, this is how we pass the endpoint reference into the Semantic Kernel registration:

```cs
builder.Services.AddSingleton(sp =>
{
    IKernelBuilder kb = Kernel.CreateBuilder();
#pragma warning disable SKEXP0070
    kb.AddOllamaChatCompletion(
        modelId: "phi3.5",
        endpoint: new Uri((string)ollamaEndpoint)
    );
#pragma warning restore SKEXP0070

    return kb.Build();
});
```

Please note the `pragma warning disable` statement that we need to make sure our code still works with what, at the time of writing, is still an experimental feature.

We will now need

Then, we will need to make sure we register all other dependencies that are needed to make our Semantic Kernel work:

```cs
builder.Services.AddSingleton<IChatHistoryService, ChatHistoryService>();

builder.Services.AddSingleton(sp =>
    sp.GetRequiredService<Kernel>()
        .GetRequiredService<IChatCompletionService>());
```

The final part is adding the remaining back-end functionality for the Semantic Kernel.

### 5.2.2 Adding Semantic Kernel back-end logic

The functionality we are building into our application is known as **chat completion**. This is what ChatGPT, or any other LLM, does when you ask it a question. To make chat completion functionality robust, we will need to enable **chat history**. This will allow the LLM to remember the context of the conversation and not just treat each prompt as an individual, isolated question.

To do so, we will add an interface shown in Listing 5.2.

##### Listing 5.2 Interface for the chat history service

```cs
public interface IChatHistoryService
{
    void AddUserMessage(string connectionId, string message);
    ChatHistory GetChatHistory(string connectionId);
    void RemoveHistory(string connectionId);
}
```

Here's what the methods in this interface mean:

* `AddUserMessage()` adds a new chat message to a chat history associated with the same connection id, which represents a single user session.
* `GetChatHistory()` returns the entire chat history associated with the same session.
* `RemoveHistory()` deletes the chat history when it's no longer needed (i.e., when the user disconnects)

The interface uses the `ChatHistory` type, which comes from the `Microsoft.SemanticKernel.ChatCompletion` namespace, which we need to reference. Listing 5.3 shows the implementation of this interface.

##### Listing 5.3 Chat history service implementation

```cs
public class ChatHistoryService : IChatHistoryService
{
    private readonly Dictionary<string, ChatHistory> _chatHistories = new();

    public void AddUserMessage(string connectionId, string message)
    {
        if (!_chatHistories.TryGetValue(connectionId, out ChatHistory? value)) #A
        {
            value = [];
            _chatHistories[connectionId] = value; #B
        }

        value.AddUserMessage(message); #C
    }

    public ChatHistory GetChatHistory(string connectionId)
    {
        return _chatHistories[connectionId]; #D
    }

    public void RemoveHistory(string connectionId)
    {
        _chatHistories.Remove(connectionId); #E
    }
}
```

As before, we will need to reference the `Microsoft.SemanticKernel.ChatCompletion` namespace, either in the file or globally in the application.

Next, we will need to register this service in the `Program.cs` file. This will be shared across many user sessions, since we need to track all individual user connections. Therefore, we will register it as a singleton:

```cs
builder.Services.AddSingleton<IChatHistoryService, ChatHistoryService>();
```

Next, we will add a SignalR hub that will be able to accept user prompts from the UI and stream the responses back letter by letter. Streaming the answer instead of just returning it in one go makes it look more polished. This is what commercial chatbots typically do. Listing 5.4 shows what this SignalR hub looks like.

##### Listing 5.4 SignalR hub for chat completion functionality

```cs
public class ChatHub : Hub
{
    private readonly Kernel _kernel;
    private readonly IChatCompletionService _chat;
    private readonly IChatHistoryService _chatHistoryService;

    public ChatHub(
        Kernel kernel, #A
        IChatCompletionService chat, #B
        IChatHistoryService chatHistoryService) #C
    {
        _kernel = kernel;
        _chat = chat;
        _chatHistoryService = chatHistoryService;
    }

    public async IAsyncEnumerable<string> StreamAnswer(
        string prompt, #D
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        _chatHistoryService.AddUserMessage(Context.ConnectionId, prompt); #E

        var settings = new PromptExecutionSettings #F
        {
        };

        await foreach (var delta in _chat.GetStreamingChatMessageContentsAsync( #G
            _chatHistoryService.GetChatHistory(
                Context.ConnectionId), settings, _kernel, cancellationToken))
        {
            if (!string.IsNullOrEmpty(delta.Content))
            {
                yield return delta.Content; #H
            }
        }
    }

    public override async Task OnConnectedAsync()
    {
        Console.WriteLine($"[ChatHub] Connected: {Context.ConnectionId}");
        await base.OnConnectedAsync();
    }

    public override Task OnDisconnectedAsync(Exception? exception)
    {
        Console.WriteLine($"[ChatHub] Disconnected: {Context.ConnectionId} {exception?.Message}");
        _chatHistoryService.RemoveHistory(Context.ConnectionId); #I

        return base.OnDisconnectedAsync(exception);
    }
}
```

This SignalR hub relies on the following namespaces:

```cs
using Microsoft.AspNetCore.SignalR;
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;
using System.Runtime.CompilerServices;
```

Each unique client connection has its own connection id, which allows us to tie its own chat history to every user session. The `PromptExecutionSettings` object allows us to configure the prompt execution. For example, this is where we can set the so-called **temperature**, which is the measure of how much randomness in the responses we are willing to tolerate.

For the final part, let's not forget to register the SignalR hub. To do so, let's go back to the `Program.cs` file of the application and add the following expression among the service registrations:

```cs
builder.Services.AddSignalR();
```

Or, if we want to diagnose problems and see detailed errors, we can modify it like this:

```cs
builder.Services.AddSignalR()
    .AddHubOptions<ChatHub>(o => o.EnableDetailedErrors = true);
```

Finally, we will need to add the following expression close to the bottom of the application middleware in the same file, but before either `app.MapRazorComponents<App>()` or `app.MapDefaultEndpoints()`:

```cs
app.MapHub<ChatHub>("/chat");
```

That's it. Our Semantic Kernel is registered and configured to connect to the Ollama container at runtime. Our chat completion functionality is fully enabled in our distributed app. Now, we just need to build the UI for it.

## 5.3 Finalizing the user interface

To interact with the SignalR back-end, we will build a JavaScript SignalR client that will display in the browser. The easiest way to do so is to pull the required library from a publicly available content delivery network (CDN). This is done by opening the `App.razor` file of the same project that we added the SignalR hub to and placing the following HTML element immediately before the closing head HTML tag:

```cs
<script  src="https://cdnjs.cloudflare.com/ajax/libs/microsoft-signalr/9.0.6/signalr.min.js" integrity="sha512-kkMt8UThSmWcdXLYFaGZ/U6vyWSNLZMUWQ5SMeF80pGqrEkH5ei9D/3MbVQpB8p7D5C3A4vlX7BpsWTT2BfB6A==" crossorigin="anonymous" referrerpolicy="no-referrer">
</script>
```

Now, we are ready to build our SignalR client.

### 5.3.1 Adding SignalR JavaScript client

In the wwwroot folder of our project, we will create a folder called js and will add a file with the name `chat.js`. We will first start by populating this file with the following export function:

```cs
export async function init() {
}
```

This will be the placeholder for all SignalR-related functionality. All the remaining JavaScript code will be inserted into this function. The first thing we will add is the following guard condition to ensure that SignalR client has been instantiated. It will output an error into the in-browser console if it's not.

```cs
if (typeof window.signalR === 'undefined') {
    console.error('[chat.js] SignalR client not loaded. Check script tag order.');
    return;
}
```

Then, we will create a list of global variables, each representing a specific HTML element on the chat page:

```cs
const statusEl = document.getElementById('status');
const form = document.getElementById('promptForm');
const promptEl = document.getElementById('prompt');
const sendBtn = document.getElementById('sendBtn');
const stopBtn = document.getElementById('stopBtn');
const clearBtn = document.getElementById('clearBtn');
const copyBtn = document.getElementById('copyBtn');
const outEl = document.getElementById('output');
const countEl = document.getElementById('tokenCount');
```

Then, we will add the following internal function that will set the connection status on the page:

```cs
function setStatus(text, cls = 'text-bg-secondary') {
    if (!statusEl) return;
    statusEl.className = `badge ${cls}`;
    statusEl.textContent = text;
}
```

Another function will ensure that the elements on the page aren't busy while the chat back-end is processing the prompt:

```cs
function setBusy(isBusy) {
    if (sendBtn) sendBtn.disabled = isBusy;
    if (stopBtn) stopBtn.disabled = !isBusy;
    if (promptEl) promptEl.disabled = isBusy;
}
```

After this, we will add the following function that will update the number of characters returned by the server so far:

```cs
function updateCharCount() {
    if (countEl && outEl) countEl.textContent = `${outEl.textContent.length} chars`;
}
```

Now, we are ready to start configuring the actual SignalR connection. To do so, we will first build the URL that will point to the SignalR hub from the base application URL and the `chat` path we mapped the SignalR hub to on the server:

```cs
const hubUrl = new URL('chat', document.baseURI).toString();
```

We will use this URL to build the hub connection object:

```cs
let connection = new signalR.HubConnectionBuilder()
    .withUrl(hubUrl, { withCredentials: true })
    .withAutomaticReconnect()
    .configureLogging(signalR.LogLevel.Information)
    .build();
```

Then, we will add event listeners that will update UI elements when the client disconnects from the server, reconnects to it, or when the connection is completely closed:

```cs
connection.onreconnecting(() => setStatus('reconnecting...', 'text-bg-warning'));
connection.onreconnected(() => setStatus('connected', 'text-bg-success'));
connection.onclose(() => setStatus('disconnected', 'text-bg-secondary'));
```

With these in place, it's time to establish the actual connection to the hub:

```cs
try {
    await connection.start();
    setStatus('connected', 'text-bg-success');
    console.log('[chat.js] connection started');
} catch (err) {
    console.error('[chat.js] connection start failed:', err);
    setStatus('disconnected', 'text-bg-danger');
    return;
}
```

Next, we will add a function that will be triggered when a user submits a prompt. It will connect to the SignalR hub and will listen for a stream of characters coming back from it:

```cs
let subscription = null;

async function startStream(prompt) {
    if (!prompt) return;
    outEl.textContent = '';
    updateCharCount();
    setBusy(true);

    const stream = connection.stream('StreamAnswer', prompt);
    subscription = stream.subscribe({
        next: chunk => {
            for (const ch of chunk) outEl.textContent += ch;
            updateCharCount();
            if (outEl.parentElement) {
                outEl.parentElement.scrollTop = outEl.parentElement.scrollHeight;
            }
        },
        complete: () => setBusy(false),
        error: err => {
            setBusy(false);
            outEl.textContent += `\n\n[error] ${err?.message ?? err}`;
            updateCharCount();
        }
    });
}
```

The event listener for it will be attached to the form submission event:

```cs
form.addEventListener('submit', async (e) => {
    e.preventDefault();
    await startStream(promptEl.value.trim());
});
```

Then, we will add additional event listeners for the cancellation, clear form, and copy buttons:

```cs
stopBtn.addEventListener('click', () => {
    subscription?.dispose();
    subscription = null;
    setBusy(false);
});

clearBtn.addEventListener('click', () => {
    outEl.textContent = '';
    updateCharCount();
    promptEl.focus();
});

copyBtn.addEventListener('click', async () => {
    try {
        await navigator.clipboard.writeText(outEl.textContent);
        copyBtn.textContent = 'Copied!';
        setTimeout(() => (copyBtn.textContent = 'Copy'), 1000);
    } catch { /* ignore */ }
});
```

Our SignalR client is now complete. Let's start building the chat page.

### 5.3.2 Building the chat page

We will make the chat page the main (home) page of our application. Therefore, we will locate the `Home.razor` file and clear it from any existing content. Then, we will add the following directives that set the page path, enable JavaScript interop, and switch on the interactive mode that's required for JavaScript interop to work:

```cs
@page "/"
@rendermode InteractiveServer
@inject IJSRuntime JS
```

Then, we will add the HTML for the chat page, containing the input field, the output field, and all the buttons:

```cs
<div class="container py-4">
    <span id="status" class="badge text-bg-secondary">disconnected</span>

    <form id="promptForm" class="mt-3">
        <textarea id="prompt" class="form-control" rows="4" placeholder="Ask..."></textarea>
        <div class="mt-2 d-flex gap-2">
            <button id="sendBtn" type="submit" class="btn btn-primary">Send</button>
            <button id="stopBtn" type="button" class="btn btn-outline-secondary" disabled>Stop</button>
            <button id="clearBtn" type="button" class="btn btn-outline-danger ms-auto">Clear</button>
            <button id="copyBtn" type="button" class="btn btn-outline-secondary">Copy</button>
        </div>
    </form>

    <div class="card mt-4">
        <div class="card-header d-flex justify-content-between align-items-center">
            <strong>Response</strong>
            <span id="tokenCount" class="small text-muted">0 chars</span>
        </div>
        <div class="card-body">
            <div id="output" style="white-space:pre-wrap; min-height:8rem;"></div>
        </div>
    </div>
</div>
```

Our HTML page is now ready. However, if we launch our application, it won't do anything. It is still disconnected from the server. Therefore, the next thing we will do is connect the page to the SignalR client.

### 5.3.3 Adding SignalR client to the page

There are multiple ways of connecting SignalR JavaScript client to the page. The simplest way is to just reference the `chat.js` JavaScript file in the HTML. However, if we do it in the global HTML envelope in the `App.razor` file, the client will be loaded even for those pages where it can't work. After all, the client relies on specific HTML elements being present on the page, which we do have on our chat page.

Another option is to reference it in the HTML of the page itself. We could do it, but this won't be a good practice. The `script` tags aren't supposed to be references inside the HTML body, as this would violate the separation of concerns and make the user-facing code and markup less manageable.

Since we are using Blazor, the solution we can apply is to load this JavaScript dynamically via JavaScript interop. This is why we previously enabled this functionality on the page. To do so, we will add the `code` block to the Razor component shown in Listing 5.5.

##### Listing 5.5 Dynamic loading of the JavaScript file

```cs
@code {
    private IJSObjectReference? _module;

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (firstRender) #A
        {
            _module =
                await JS.InvokeAsync<IJSObjectReference>("import", "./js/chat.js"); #B
            await _module.InvokeVoidAsync("init"); #C
        }
    }
}
```

Now, if we launch our application and let it load, we should be able to use the chat interface. Figure 5.3 shows what it's expected to look like.

##### Figure 5.3 Custom chat interface

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/05__image003.png)

We have now successfully built our own Aspire-hosted AI application. You can use this knowledge and expand upon it to build your own AI agents hosted inside distributed systems.

## 5.4 Summary

* Popular AI applications used for conversations, such as ChatGPT, rely on a technology known as large language models (LLMs).
* Ollama is a technology that allows anyone to host LLMs anywhere, free of charge.
* Ollama relies on Docker containers and can host a wide range of LLMs, including Meta's flagship model, LLaMa.
* .NET Aspire has a community toolkit for hosting Ollama.
* Ollama community toolkit for .NET Aspire comes with its own front-end that looks very similar to ChatGPT and serves the same purpose.
* Semantic Kernel is a framework built by Microsoft used for building AI agents that allows any .NET code to interact with LLMs.
* Semantic Kernel can stream the LLM response letter-by-letter.
* The official name of the LLM functionality used in chats is chat completion.
* A custom chat interface that supports the answer-streaming functionality can be built by using SignalR.

