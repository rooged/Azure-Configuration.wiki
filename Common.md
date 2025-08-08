Includes functionality to simplify project startup configuration, expand Azure App Insights logs and telemetry with header propagation, Swagger setup, Azure Feature Manager, Azure Service Bus, Redis, certification validation, and an optional custom Exception model. Any service methods mentioned are available through dependency injection if the project startup methods are used or if added to the DI container individually.

# Project Startup
There are 3 methods that can help reduce project configuration in Program.cs as well as setup the rest of the packages functionalities and a 4th startup method for certificate validation. These methods aren't required to use the rest of the package but do make initial integration simpler. 

## StartupModel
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
  BasePath = "", //[Optional] Whether to append additional URL path on the base path of controller endpoints.
};
```

## AppConfig(StartupModel)
Includes standard setup and configuration of a .NET application. It includes setup for Azure App Insights telemetry, custom header propagation and validation, Redis, Swagger, Session, HttpContextAccessor, header forwarding, and certificate validation. If you're also using AddAzureAppConfiguration(StartupModel), place this method **after** it, requires the requires the StartupModel.AppInsightsConnectionString and StartupModel.ChannelId values.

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

## AddAzureAppConfiguration(StartupModel)
Includes the setup and configuration of Azure App Configuration and Azure Feature Management for a .NET application. Full setup includes adding the FeatureManagerService, the option to pull specific App Config sections, and add a refresh key. Use by including in Program.cs **before** AppConfig(StartupModel), requires the StartupModel.AppConfigurationConnectionString value.

## WebAppConfig(StartupModel)
Includes standard setup and configuration of a .NET web application (website or microservice project). Includes setup for Azure App Configuration, Swagger, HeaderMiddleware, ServiceExceptionFilter, Session, exception handler, routing, HttpsRedirection, and header forwarding. Use by including in Program.cs, add values to the StartupModel then pass it as the input.
```C#
var builder = WebApplication.CreateBuilder(args);
var startupModel = new StartupModel() { /*Add values*/ }
builder.Services.ApplicationConfiguration(startupModel);
//Your continued app setup
var app = builder.CreateBuilder(args);
app.WebAppConfig(startupModel);
```

# Custom Headers, HeaderMiddleware, and HeaderService
The backbone of the log expansion and HTTP request wrapper (in Common.Http) in this package is built on the custom headers that are attached to all HTTP requests, HttpContext, Azure App Insights logs, and App Insights telemetry. The headers are set as defaults in HttpContext and can be accessed from anywhere in an application using the HeaderService. In non-web applications (i.e. applications without a HttpContext like console apps, Azure Functions, etc.) create a DefaultHttpContext in startup for the headers to be attached to.

## Custom Headers
**channel-id:** The name of the application. Will be able to be queried in App Insights logs. During Http calls this channel-id will be present in the request in the **called** application allowing you to track **who** made the request. Set from the Startup model.<br/>
**session-id:** A unique GUID that remains the same throughout a "Session" whether a user browser session or a batch jobs run.<br/>
**transaction-id:** A unique GUID specific to every request, a new one is generated every HTTP request.<br/>
**user-info:** [*Optional*] A user info model that should only be set and used once a user has become authorized. Allows tracking of a login id, user id, email, and/or sub id in HTTP requests.

## HeaderMiddleware
The middleware validates that every incoming HTTP request has the custom headers and will fail a request if it doesn't. Returning Http response code 432 for missing session-id, 433 for missing transaction-id, 434 for missing channel-id. If HttpContext.User has Claims and no user-info header the middleware will only log an error with a 435 code but will **not** fail the request.

HeaderMiddleware will be added by default when WebAppConfig(StartupModel) is used but can be disabled with the UseHeaderValidation property. You can also add it to your application on it's own.
```C#
var app = builder.Build();
app.UseMiddleware<HeaderMiddleware>();
```

## HeaderService
Methods to get and check the validity of the currently set custom headers.

```C#
var headerDictionary = HttpContextAccessor.HttpContext.Headers;
var sessionId = _headerService.GetSessionId(headerDictionary);
var channelId = _headerService.IsChannelIdValid(headerDictionary);
```

# RooLogger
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

# Swagger
The startup configuration methods also include setup for Swagger with several properties specific to it. The model defaults to setup and use Swagger so you can just leave the model as is unless you want more configuration as seen below. Swagger will be configured to attach the 3 required headers (channel-id, session-id, and transaction-id) to all requests. They will be visible in the Swagger UI. See below for the relevant StartupModel properties and their use:
```C#
var startupModel = new StartupModel()
{
  SwaggerDefinitionNames = ["private"], //[Required] Names for Swagger route instances (definition in Swagger UI). The list must begin with 'private' so either add onto the existing list or ensure that the list passed in begins with it. Set to null if you don't want to use Swagger.
  SwaggerBasePath = "", //[Optional] Base path of API for Swagger setup, will be added after Hosts URL: $"https://{httpReq.Host.Value}{model.SwaggerBasePath}".
  SwaggerCustomOperationId = true, //[Optional] Enable custom Operation Id generation for Swagger. Default is true. Custom operation id will be setup like $"{x.ActionDescriptor.RouteValues["controller"]}_{x.HttpMethod}_{x.ActionDescriptor.RouteValues["action"]}".
  SwaggerRoutePrefix = "", //[Optional] Add an optional prefix in Swaggers route, leave blank to keep default route. Sets the custom route as $"/swagger/{model.SwaggerRoutePrefix}/{documentVersion}/{documentName}/swagger.json".
  SwaggerFilterControllers = ["redis"], //[Optional] List of controllers to hide from Swagger UI. Case insensitive, searches using string.Contains(searchWord). Default hides Redis APIs. Add onto default to hide other controllers or set to null to show Redis APIs.
  SwaggerFilterModels = [""], //[Optional] List of models to hide from Swagger UI. Case insensitive, searches using string.Contains(searchWord). Useful if a model is large and causing slowdowns in Swagger.
  BasePath = "" //[Optional] Append additional URL path on the base path of Swagger endpoints. Used in main config as well.
};
```
The SwaggerDefinitionNames being listed as required is required for Swagger to be setup but optional in the StartupModel and **must** be set to null if you don't intend to use Swagger.

# ServiceBusService
The ServiceBusService allows a standardized setup and enqueueing of a message to an Azure Service Bus. Instead of rewriting Service Bus management code, you can just pass in either the Service Bus namespace, queue name, and an authorization token or the full connection string and the ServiceBusService manages the lifetime of the sender.<br/>
**Startup:** The Service Bus class must be added to the dependency injection container before it can be used. Add this line in Program.cs.
```C#
base.Services.TryAddSingleton<IServiceBusService, ServiceBusService>();
```
**Usage:** The service can then be used with dependency injection.
```C#
_serviceBusService.SendToServiceBus("namespace", "queueName", "message", new DefaultAzureCredential());
```

# RedisService
The RedisService provides standardized method access to Redis with object hashing and de-hashing included when storing and retrieving from the cache. If you try to use this class without providing the Redis connection string in the StartupModel or setting up Redis on your own, it will fail.
```C#
_redisService.SetObject<Example>("key", new Example());
```

# FeatureManagerService
The FeatureManagerService is a wrapper for the Azure.FeatureManagement package to check Azure App Configuration Feature Flags.
```C#
_featureManagerService.IsFeatureEnabled("featureName");
```

# ServiceExceptions, ServiceErrors, and ServiceExceptionFilter

## ServiceExceptions
They are a custom Exception class extension that is meant to provide expanded information for both in-application errors and in Http responses when a failure occurs. Standard Exceptions provide the stack trace but finding additional and related information can be difficult, especially if looking at App Insights logs. The ServiceExpcetion provides the Exception as well as a ServiceError which includes the related Transaction Id, custom ErrorCodes, and the ability to add an additional Message (string) and Details (Dictionary<string, string>).
```C#
new ServiceException(432, "error message", new Dictionary<string, string>? { { "key", "value" } }, exception, _headerService.GetTransactionId(headerDictionary));

ServiceError error = new() { Code = 100, CodeName = "yourCodeName", TransactionId = _headerService.GetTransactionId(headerDictionary) };
new ServiceException(error, exception);
```

## ServiceErrors
The ServiceError is a required property of a ServiceException. When creating a ServiceException, a ServiceError is created as well. After initialization, the ServiceError and it's properties are accessible as public properties if additional information needs to be added to the message or details need to be added.
```C#
public ErrorCode Code { get; set; } //Custom error codes, see below for description

public string CodeName { get; set; } //Display name of error code

public string? Message { get; set; } //Message associated with the exception

public Dictionary<string, string>? Details { get; set; } //Key/value pairings of additional details about the exception

public string? TransactionId { get; set; } //transaction-id set when exception occurred
```

### ErrorCodes
ErrorCode is a list of error codes designed in the same manor as Http response codes with the intent of both providing more immediate information of an error and allowing specific handling of code errors if required. For example, if code 432 is returned then both you and the application can know that the Http request was missing the session-id immediately without having to debug as extensively.

## ServiceExceptionFilter
The ServiceExceptionFilter, when enabled, will automatically convert any Exception to a ServiceException and return that instead of just the original Exception. The original Exception will be attached as the Exception property in the ServiceException so it maintains the original if it's needed.

# RooMapper
The RooMapper is a simple implementation of an object-to-object mapping configuration to remove the need for writing database to object mappings in-code. If no specific property configuration is provided then it will generate a mapping automatically based on property names. If you'd like to configure property mapping, it allows mapping from an objects property, an expression, or a constant value.

## Using RooMapper
### Create a mapping Profile
```C#
public ExampleMapper : Profile
{
  public ExampleMapper()
  {
    CreateMap<Source, Destination>()
      .ForMember(dest => dest.PropertyName, src => src.MapFrom(srcProp => srcProp.PropetyName))
      .ForMember(dest => dest.PropertyName2, src => src.MapFrom(srcProp => srcProp.PropetyName2 + "expression"))
      .ForMember(dest => dest.PropertyName3, src => src.MapFrom(srcProp => "constant"));
  }
}
```
### Configure the mapper in Program.cs
Adding the MapperManager to IServiceCollection adds the IRooMapper to the container, making it available to use with dependency injection in classes.
```C#
var mappingConfig = new RooMapperManager(x => { x.AddProfile(new ExampleMapper()); });
var mapper = mappingConfig.CreateMapper();
services.AddSingleton(mapper);
```
### Use dependency injection to access the mapping methods
```C#
public class ExampleClass
{
  private readonly IRooMapper _mapper;

  public ExampleClass(IRooMapper mapper)
  {
    _mapper = mapper;
  }

  public void ExampleMethod()
  {
    var source = new Source();
    var destination = _mapper.Map<Destination>(source);
  }
}
```