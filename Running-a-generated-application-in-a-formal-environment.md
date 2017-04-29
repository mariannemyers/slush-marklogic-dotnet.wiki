# Running in a formal environment

Milestone 3.0 of slush-marklogic-dotnet adds in support for multiple environment configuration files. It is now possible to quickly setup the same application to run with different hosts, passwords, and ports for every configuration you may encounter. 

## Multiple Environments

ASP.NET Core provides support for controlling application behavior across multiple environments,
such as development, staging, and production.

ASP.NET Core uses the environment variable `ASPNETCORE_ENVIRONMENT` to determine which environment 
the application should run in.  This variable can be set to any value, but threee values are used 
by convention: `Development`, `Staging`, and `Production`.

You can create different `appsettings.json` configurations for each of your environments by appending 
the environment name to the filename, for example:

    appsettings.Development.json

You can specify the environment by setting the `ASPNETCORE_ENVIRONMENT` environment variable.  The method 
depends on your operating system.  For example, on macOS, the environemtn can be specified in-line:

    ASPNETCORE_ENVIRONMENT=Development dotnet run

Refer to "Setting the environment" section [here](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments)
for more details.

## Running with IIS
An ASP.NET Core application actually is a Console application that runs its own Kestrel instance, a lightweight webserver.  This is *not* meant for production usage.  

Instead, Microsoft recommends fronting Kestrel with IIS (or another production-grade webserver).  As per usual, Microsoft has [rich documentation](https://docs.microsoft.com/en-us/aspnet/core/publishing/iis) to help you run Kestrel behind IIS.  We refer the reader to Microsoft rather than duplicate their detailed efforts.
