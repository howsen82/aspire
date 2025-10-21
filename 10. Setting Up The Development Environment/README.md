# Setting up the development environment

### This appendix covers

* Minimal system requirements
* Installing .NET Aspire
* Setting up a .NET Aspire project

## A.1 Minimal system requirements

Before we can work with Aspire, we will need to have the following components installed on our development machine:

* .NET 8 SDK or later
* A suitable IDE or code editor (Visual Studio, Visual Studio Code, or JetBrains Rider)
* A container runtime, such as Docker or Podman

The main dependency is .NET SDK (preferably the latest version), which can be downloaded via the following link:

<https://dotnet.microsoft.com/>

The easiest way to get started with Aspire is via Visual Studio. The latest version of Visual Studio already includes all the relevant components. The caveat is that it's only available on Windows. If you have your development environment on a Windows machine, you can download the latest version of Visual Studio via the following link:

<https://visualstudio.microsoft.com/>

Alternatively, we can download JetBrains Rider, which is available on any operating system that supports .NET. Although it doesn't come with an equivalent of Model Builder, it comes with a whole set of other advanced .NET tools, such as the ability to decompile reference assemblies.

Unlike Visual Studio, which has a free Community Edition version, JetBrains Rider a premium IDE that requires a paid license. It can be downloaded via the following link:

<https://www.jetbrains.com/rider/>

Finally, there is Visual Studio Code, which is a lightweight code editor rather than IDE. Despite its name, it doesn't resemble Visual Studio. However, both of these tools are made by Microsoft.

As a code editor, it lacks some advanced functionality that an IDE has, such as some debugging and performance analytics capabilities. However, its main advantage is that it is much more lightweight than any IDE, runs faster, and doesn't require as much disk space. It's also highly customizable.

Visual Studio Code is available on any operating system and can be freely downloaded via the following link:

<https://code.visualstudio.com/>

Once we installed all the required development tools, we can set up .NET Aspire.

## A.2 Installing .NET Aspire project templates

If you are using Visual Studio, .NET Aspire SDK should already be installed on it. You can check it by opening Visual Studio Installer on your machine and clicking the Modify option next to your Visual Studio instance, as Figure A.1 demonstrates.

##### Figure A.1 Modifying a Visual Studio instance

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/A__image001.png)

The .NET Aspire SDK should be enabled under *ASP.NET and web development*, as Figure A.2 shows.

##### Figure A.2 Enabling .NET Aspire SDK in Visual Studio

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/A__image002.png)

If you prefer to use a simple code editor, such as Visual Studio Code, you will have to install the appropriate project templates via the `dotnet` command line interface (CLI). To do so, you will need to execute the following two commands:

```sh
dotnet new install Aspire.ProjectTemplates
```

To verify that the Aspire project templates have been installed, you will need to execute the following command:

```sh
dotnet new list aspire
```

Some items that contain *aspire* in the name should be listed there if the installation worked successfully.

## A.3 Creating a .NET Aspire project

All we have to do in Visual Studio is select the Create New Project option, find the Aspire Starter Project template, and follow the instructions. Figure A.3 shows what the project template looks like.

##### Figure A.3 Creating a new Aspire project in Visual Studio

![](https://drek4537l1klr.cloudfront.net/sazanavets3/v-6/Figures/A__image003.png)

It's a similar process on JetBrains Rider, but you will need to install the **.NET Aspire Plugin** before the appropriate project template is available.

If you are using CLI for application development and setup, you can create a new Aspire Starter Project by executing the following command inside the folder of your choice:

```sh
dotnet new aspire-starter
```

While running the project locally, you may need to enable the development TLS/SSL certificate. If you are using Visual Studio, you will be prompted to do it. Otherwise, if you use the CLI, this is the command you will need to execute:

```sh
dotnet dev-certs https --trust
```

If you followed these steps, you should now have an Aspire Started Project created. We are now ready to go through its structure.

