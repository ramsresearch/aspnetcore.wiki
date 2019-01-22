
### Program startup

An ASP.NET Core app is a **console app** that creates a web server in its *Program.Main* method. Main method invokes **WebHost.CreateDefaultBuilder**, which creates a *webhost*. The builder has methods to define web server(UseKestrel) and the startup(UseStartup). The Build and Run method of IWebHost then hosts the app.

### Startup

WebHostBuilder specifies the *Startup class*, which has two methods to **configure services** and to **compose request pipeline**.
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

#### ConfigureServices is optional method.

### Content Root - base path of the app. root of any content.

### Web Root(webroot folder)
Contains public & static resources, CSS, JavaScript and images files.

### DI(services)
ASP.NET core comes with a native DI container which supports constructor injection.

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





