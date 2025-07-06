Includes a HttpClient wrapper that handles adding the custom headers from Common, authentication using pre-built methods (OAuth, Azure APIM, or custom), allows storing tokens in either Redis or local memory, and handles object deserialization. The client is setup in program start and available through Dependency Injection with no further configuration at call time besides the relative request URL, the pre-configured client name, and, if authorization is required, setting the necessary authorization model components. Common.Http has a dependency on Common.

## Project Startup
The RooHttpClient is setup in Program.cs, with options to use Redis, MemoryCache, or nothing for storing authorization tokens. 

### RooHttpClientConfig(string, List<(string or Enum, string)>, string?, bool?)
Configures the RooHttpClient and adds it to the container for Dependency Injection. The list pairs of clients should be intended client names and their base URL's. To use Redis to store the tokens, pass in the connection string but ensure you've already configured Redis using Common.ApplicationConfig(StartupModel) or manually. To use MemoryCache, pass in true. If both are passed in then Redis takes precedence. If no caching is provided but you plan to use Azure APIM, it will **always** use MemoryCache to store the token to prevent 429 codes from requesting too many tokens.
```C#
var httpClients = new Dictionary<string, string>()
{
  { "YourClientName", "BaseUrlForTheClient" }
};
builder.Services.RooHttpClientConfig(startupModel.ChannelId, httpClients, [redisConnectionString], [useMemoryCache]);
```

## Dependency Injection
Once the RooHttpClient is configured in startup, it's available for use in the application using dependency injection.

### RooHttpClient()
GET, POST, PUT, and DELETE