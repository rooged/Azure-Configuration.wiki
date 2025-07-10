Includes functionality to simplify project startup configuration, expand Azure App Insights logs and telemetry with header propagation, Swagger setup, Azure Feature Manager, Azure Service Bus, Redis, certification validation, and an optional custom Exception model. Any service methods mentioned are available through dependency injection if the project startup methods are used or if added to the DI container individually.

## Project Startup
There are 3 methods that can help reduce project configuration in Program.cs as well as setup the rest of the packages functionalities and a 4th startup method for certificate validation. These methods aren't required to use the rest of the package but do make initial integration simpler. 

### StartupModel
The 3 startup methods accept the StartupModel which is where you will set all of your application specific values:
```C#
var startupModel = new StartupModel()
{
  AppInsightsConnectionString = "", //[Required] Your connection string for Azure App Insights.
  AppConfigurationConnectionString = "", //[Required] Your connection string for Azure App Configuration.
  ChannelId = "", //[Required] The name of the application, used for HTTP calls and App Insights logs.
  AppConfigurationSections = new List<string>?(), //[Optional] Use to pull only specific sections from Azure App Configuration. Otherwise, all values will be pulled.
  AppConfigRefreshTriggerKey = "", //[Optional] The key-value in App Configuration to be refreshed whenever one is triggered. Default is the Sentinel settings key.
  UseHeaderValidation = true, //[Optional] Whether to use header middleware for validating the custom headers are in incoming HTTP calls. Default is true.
  UseCertificateForwarding = false, //[Optional] Whether to use certificate forwarding middleware for authentication. Default is false.
  UseExceptionFilter = false, //[Optional] Use exception filter for exception handling during HTTP calls. Default is false.
  RedisConnectionString = "", //[Optional] Your connection string for Redis. Leave null to not configure Redis.
};
```

### AppConfig(StartupModel)
Includes standard setup and configuration of a .NET application. It includes setup for Azure App Insights, custom header propagation and validation, Redis, Swagger, Session, HttpContextAccessor, header forwarding, and certificate validation. If you're also using AddAzureAppConfiguration(StartupModel), place this method **after** it, requires the requires the StartupModel.AppInsightsConnectionString and StartupModel.ChannelId values.

**Web application:**
```C#
var builder = WebApplication.CreateBuilder(args);
var startupModel = new StartupModel() { /*Add values*/ }
builder.AddAzureAppConfiguration(startupModel);
builder.Services.AppConfig(startupModel);
```

**Console application:**
```C#
var builder = HostBuilder.ConfigureServices((hostContext, services) =>
{
  var startupModel = new StartupModel() { /*Add values*/ }
  services.AppConfig(startupModel);
};
```

### AddAzureAppConfiguration(StartupModel)
Includes the setup and configuration of Azure App Configuration and Azure Feature Management for a .NET application. Full setup includes adding the FeatureManagerService, the option to pull specific App Config sections, and add a refresh key. Use by including in Program.cs **before** AppConfig(StartupModel), requires the StartupModel.AppConfigurationConnectionString value.

### WebAppConfig(StartupModel)
Includes standard setup and configuration of a .NET web application. Includes setup for Azure App Configuration, Swagger, HeaderMiddleware, ServiceExceptionFilter, Session, exception handler, routing, HttpsRedirection, and header forwarding.
Use by including in Program.cs, add values to the StartupModel then pass it as the input.

```C#
var builder = WebApplication.CreateBuilder(args);
var startupModel = new StartupModel() { /*Add values*/ }
builder.Services.ApplicationConfiguration(startupModel);

//Your continued app setup

var app = builder.CreateBuilder(args);
app.WebAppConfig(startupModel);
```

## Custom Headers, HeaderMiddleware, and HeaderService
The backbone of the log expansion and HTTP request wrapper (in Common.Http) in this package is built on the custom headers that are attached to all HTTP requests, HttpContext, Azure App Insights logs, and App Insights telemetry. The headers are set as defaults in HttpContext and can be accessed from anywhere in an application using the HeaderService. In non-web applications (i.e. applications without a HttpContext like console apps, Azure Functions, etc.) create a DefaultHttpContext in startup for the headers to be attached to.

### Custom Headers
**channel-id:** The name of the application. Will be able to be queried in App Insights logs. During Http calls this channel-id will be present in the request in the **called** application allowing you to track **who** made the request. Set from the Startup model.<br/>
**session-id:** A unique GUID that remains the same throughout a "Session" whether a user browser session or a batch jobs run.<br/>
**transaction-id:** A unique GUID specific to every request, a new one is generated every HTTP request.<br/>
**user-info:** [*Optional*] A user info model that should only be set and used once a user has become authorized. Allows tracking of a login id, user id, email, and/or sub id in HTTP requests.

### HeaderMiddleware
The middleware validates that every incoming HTTP request has the custom headers and will fail a request if it doesn't. Returning Http response code 432 for missing session-id, 433 for missing transaction-id, 434 for missing channel-id. If HttpContext.User has Claims and no user-info header the middleware will only log an error with a 435 code but will **not** fail the request.

### HeaderService
Methods to get and check the validity of the currently set custom headers.

```C#
var headerDictionary = HttpContextAccessor.HttpContext.Headers;
var sessionId = _headerService.GetSessionId(headerDictionary);
var channelId = _headerService.IsChannelIdValid(headerDictionary);
```

## RooLogger
Wrapper around ILogger that automatically attaches the custom headers and formats the message to enhance App Insights logs. The channel-id header allows logs to be filtered based on channel-id name in App Insights. The session-id and transaction-id headers allows a singular failure to be tracked across the entire stack from frontend to backend query. An HttpContext is required as the custom headers are set there. As mentioned before, create a DefaultHttpContext in non-web applications for the framework to attach headers to.

```C#
public ExampleClass
{
  private readonly IRooLogger _logger;
  private readonly IHttpContextAccessor _httpContextAccessor;

  public ExampleClass(IRooLogger logger, IHttpContextAccessor httpContextAccessor)
  {
    _logger = logger;
  }

  public void ExampleMethod()
  {
    _logger.LogInformation(_httpContextAccessor.HttpContext, "log message");
    _logger.LogInformation("another log message", new Exception("can pass an exception too"));
  }
}
```

## Swagger
The startup configuration methods also include setup for Swagger, the StartupModel includes properties specific to Swagger:
```C#
var startupModel = new StartupModel()
{
  SwaggerBasePath = "", //[Optional] Base path of API for Swagger setup.
  SwaggerCustomOperationId = "", //[Optional] Enable custom Operation Id generation for Swagger. Default is true.
  SwaggerDefinitionNames = [Optional] Names for Swagger route instances (definition in Swagger UI). Should only add on to the default as it must start with 'private'. Leave null if you don't want to setup Swagger.
  SwaggerRoutePrefix = [Optional] Add an optional prefix in Swaggers route.
  SwaggerFilterControllers = [Optional] Controllers that will be hidden from Swagger UI. Case insensitive, searches using contains: *{searchWord}* Defaults to hide Redis APIs. Add onto default to hide other controllers or set to null to show Redis APIs.
  SwaggerFilterModels = [Optional] Models that will be hidden from Swagger UI to improve responsiveness. Case insensitive, searches using contains: *{searchWord}*
};
```
The properties listed as required are required for Swagger to be setup but optional in the StartupModel and can be left null if you don't intend to use Swagger.

### Redis