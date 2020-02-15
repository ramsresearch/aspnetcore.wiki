## ASP.NET Core 3.0

* Cross Platform - runs on Windows, macOS and Linux, 
* High performance framework
* Build Web, REST APIs, IoT and Mobile backends

## Why Choose ASP.NET Core?
* Light-weight
* Cross Platform
* Dependency Injection
* Architected for Testablity
* Ability to Host on Kestrel, IIS, Docker, Nginx, http.sys and Apache
* Side by Side versioning
* Supports modern frontend frameworks (angular, React, Bootstrap, etc)
* Blazor to develop WebAssemblies
* Support for RPC using gRPC

## Build UI and API using ASP.NET MVC Core
* MVC to develop Web App and API and Razor pages for page based UI
* Razor Markup and Tag Helpers
* Content Negotiation
* Model Binding
* Model Validation

### Program startup

An ASP.NET Core app is a **console app** that creates a web server in its **Program.Main** method. Main method invokes **WebHost.CreateDefaultBuilder**, which creates a **webhost**. The builder has methods to define web server(UseKestrel) and the startup(UseStartup). The Build and Run method of IWebHost then hosts the app.

### Startup

WebHostBuilder specifies the *Startup class*, which has two methods to **configure services** and to **compose request pipeline**.

**The host provides services are available to the Startup class constructor**. The app adds additional services via ConfigureServices. **Both the host and app services are then available in Configure and throughout the app**
A common use of dependency injection into the Startup class is to inject:

 - IHostingEnvironment to configure services by environment.
 - IConfigurationBuilder to read configuration.
 - ILoggerFactory to create a logger in Startup.ConfigureServices

**An alternative to injecting IHostingEnvironment** is to use a conventions-based approach. When the app defines separate Startup classes for different environments (for example, **StartupDevelopment**), the appropriate Startup class is selected at runtime

** To configure services and the request processing pipeline without using a Startup class, call ConfigureServices and Configure convenience methods on the host builder.** Reference: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup?view=aspnetcore-2.2 

```
public class Startup
{

    // This method gets called by the runtime. Use this method
    // to add services to the container.
    public void ConfigureServices(IServiceCollection services)
    {
    }

    // This method gets called by the runtime. Use this method
    // to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app)
    {
    }
}
```

 - **ConfigureServices is optional** method Called by the host **before** the Configure method.

 - Adding services to the service container makes them **available within the app** and **in the Configure method**
 - Additional services, such as IHostingEnvironment and ILoggerFactory, may also be specified in the Configure method signature

### Content Root - base path of the app. root of any content.

### Web Root(webroot folder)
Contains public & static resources, CSS, JavaScript and images files.

### DI(services)
ASP.NET core comes with a native DI container which supports constructor injection.

#### Why do you need DI?
Consider the following code
```
public class IndexModel : PageModel
{
    MyDependency _dependency = new MyDependency();
    ...
}
```
 - To replace MyDependency with HisDependncy you need to change the code/build/release.
 - If dependency needs another dependency(** dependency graph**), they must be configured by the class.
 - Unit Testing is difficult as you can't replace the dependency with mock.

It's not unusual to use dependency injection in a chained fashion. Each requested dependency in turn requests its own dependencies. The container resolves the dependencies in the graph and returns the fully resolved service. The collective set of dependencies that must be resolved is typically **referred to as a dependency tree, dependency graph, or object graph**

### Middleware

ASP.NET Core composes the request pipeline using **Middleware**. They perform **ASYNC** operations. One middleware either calls the next one or terminates the request.

Example Middlewares
```
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
...
app.UseDeveloperExceptionPage()
app.UseExceptionHandler("/Error");
app.UseHsts();
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseCookiePolicy();
app.UseMvc();
```

### IHttpClientFactory

**IHttpClientFactory** is available to access HttpClient instance.

### Environments

ASP.NET Core supports **Development, Staging, Production** environments by default. You can add any string as environment name.

*IHostingEnvironment reference* injected into the Configure method has methods like
```
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
...
env.IsDevelopment()
nv.IsStaging() 
env.IsProduction()
**env.IsEnvironment("Staging_2")**
}
```

### Hosting
ASP.NET Core app configure and launch a Host. which is responsible for app startup and lifetime management.

### Server

ASP.NET Core hosting model doesn't listen to http requests. It relies on an http server to forward the requests.

List of Servers
 - Kestrel (Kestrel is often run in a reverse proxy config using IIS)
 - IIS Http Server (in-process server for IIS)
 - HTTP.sys server (webserver for asp.net core in windows)

### Configuration
 - There is no **web.config or app.config**
 - Configuration obtains settins from an ordered set of config providers.
 - Supports XML, JSON and INI configs and command line arguments.

### Logging
ASP.NET Core comes with a default logging provider

### Error Handling
Developer Exception page, Custom Error Pages

### Routing

### Background Tasks

Background tasks are implemented as hosted services. A hosted service is a class with background task logic.
Background tasks are implemented using **IHostedService**.





