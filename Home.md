# Welcome to the Roo.Azure.Configruation wiki!
The Roo.Azure.Configuration packages are a C#, .NET 8 SDK designed to simplify a microservice architecture and integrate easily with Azure services. This SDK is geared more towards a Kubernetes microservice architecture but is useful in any application that makes HTTP calls and uses Azure services. The SDK is split into 3 packages, all with the Roo.Azure.Configuration prefix,  and are called Common, Common.Http, and Common.Utilities.

## Package Descriptions
The Common package includes middleware's for propagating custom headers (session-id, transaction-id, and channel-id are preset) to HTTP requests and Azure App Insight logs, custom logging, custom telemetry logging, Swagger setup and configuration, startup configuration, and boiler plates for Azure Service Bus, Azure Feature Manager, and Redis.

The Common.Http package includes a custom HttpClient that ensures all requests have the custom headers attached, allows authentication using pre-built methods (such as OAuth or Azure APIM), and handles deserialization. The client is setup in program start and available through Dependency Injection with no further configuration at call time besides the relative request url, the pre-configured client name, and, if authorization is required, setting the necessary authorization model components. Common.Http has a dependency on Common because the headers configured in Common are used throughout the RooHttpClient service.

The Common.Utilities package is a standalone set of functions that aren't usually required in most applications but simplify things if needed. The main bulk of the package is type extensions that simplify type conversion and null safe converting. There are extensions for string, Enum, DateTime, FilePath, object, and ActionResult. There's also boiler plate service's for Azure Blob and Azure File Share usage.

## Usage
For the time being, these packages can be used by downloading them from the repo and adding the csproj's to your solution. Once the project is in a more finalized state I'll be deploying them to NuGet.