Includes a HttpClient wrapper that handles adding the custom headers from Common and handles object deserialization. The client can handle authentication using pre-built methods such as OAuth and Azure APIM or custom methods such as custom configured authorization and token pass through if you plan on handling the token on your own. The client can also handle storing tokens in either Redis or local memory. The client is setup in program start and available through Dependency Injection with no further configuration at call time besides the relative request URL, the pre-configured client name, and, if authorization is required, setting the necessary authorization model components. Common.Http has a dependency on Common.

# Project Startup and Configuration
The RooHttpClient is setup in Program.cs, with options to use Redis, MemoryCache, or nothing for storing authorization tokens. 

## RooHttpClientConfig(string, List<(Enum, string)>, string?, bool?)
Configures the RooHttpClient and adds it to the service container for Dependency Injection. The list tuple of clients should be intended client names and their base URL's. Enum.Name.ToString() will be used to set the client name. To use Redis to store the tokens, pass in the connection string but ensure you've already configured Redis using Common.ApplicationConfig(StartupModel) or on your own. To use MemoryCache, pass in true. If both are passed in then Redis takes precedence. If no caching is provided but you plan to use Azure APIM, it will **always** use MemoryCache to store the token to prevent 429 codes from requesting too many tokens.
```C#
var httpClients = new List<(Enum Name, string BaseUrl)>()
{
  (HttpClientNames.YourClientName, "BaseUrlForTheClient")
};
builder.Services.RooHttpClientConfig(startupModel.ChannelId, httpClients, [redisConnectionString], [useMemoryCache]);
```
RooHttpClientConfig(string, List<(string, string)>, string?, bool?) is also an available startup configuration method but using non-constant string values for client names is not a recommended design pattern as it is more prone to misspelling errors.

Ensure that your base URL's end with '/' unless your base URL can have query parameters, then make sure to begin all relative URL's with '/'.

## Dependency Injection
Once the RooHttpClient is configured in startup, it's available for use in the application using dependency injection.
```C#
public ExampleClass
{
  private readonly IRooHttpClient _client;

  public ExampleClass(IRooHttpClient client)
  {
    _client = client;
  }

  public void Example()
  {
    var response = _client.GetAsync("relativeUrl?example=example1", HttpClientNames.YourClientName);
  }
}
```
# RooHttpClient
The RooHttpClient once configured, can handle all aspects of an HTTP request, simplifying and standardizing code to reduce project development time and maintenance.

## GetAsync
The GetAsync methods will make a GET request to the pre-configured base URL + the provided relative URL. GetAsync() will return the HttpResponseMessage while GetAsync<TResult>() will deserialize the HttpResponseMessage Content into the provided object.
```C#
HttpResponseMessage response = _client.GetAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName);
Example response = _client.GetAsync<Example>("exampleUrl/example?foo=bar", HttpClientNames.ClientName);
```
Instead of adding the query parameters yourself, you can also provide a list of tuples with parameter-value pairs that will be appended to the relative URL.
```C#
var queryParameters = new List<(string Parameter, string Value)>() { ("foo", "bar") };
_client.GetAsync("exampleUrl/example", HttpClientNames.ClientName, queryParameters);
//request URL = "baseUrl/exampleUrl/example?foo=bar"
```
Instead of providing the query parameter list you can also input an object where all property names and their corresponding values will be converted to query parameters.
```C#
var exampleModel = new ExampleModel() { Foo = "Bar" };
_client.GetAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName, exampleModel);
//request URL = "baseUrl/exampleUrl/example?Foo=Bar"
```
Finally, you can provide a cancellation token to terminate a request prematurely.
```C#
_client.GetAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName, null, new CancellationToken());
```
## PostAsync
The PostAsync methods will make a POST request to the pre-configured base URL + the provided relative URL. PostAsync() will return the HttpResponseMessage while PostAsync<TResult>() will deserialize the HttpResponseMessage Content into the provided object.
```C#
HttpResponseMessage response = _client.PostAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName);
Example response = _client.PostAsync<Example>("exampleUrl/example?foo=bar", HttpClientNames.ClientName);
```
Pass in a request body by passing an object to the endpoint.
```C#
var exampleModel = new ExampleModel() { Foo = "Bar" };
_client.PostAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName, exampleModel);
//request = "baseUrl/exampleUrl/example"
//request body = { "Foo": "Bar" }
```
Instead of adding the query parameters yourself, you can also provide a list of tuples with parameter-value pairs that will be appended to the relative URL.
```C#
var exampleModel = new ExampleModel() { Foo = "Bar" };
var queryParameters = new List<(string Parameter, string Value)>() { ("foo", "bar") };
_client.PostAsync("exampleUrl/example", HttpClientNames.ClientName, exampleModel, queryParameters);
//request URL = "baseUrl/exampleUrl/example?foo=bar"
//request body = { "Foo": "Bar" }
```
Finally, you can provide a cancellation token to terminate a request prematurely.
```C#
_client.PostAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName, null, new CancellationToken());
```
## PutAsync
The PutAsync methods will make a PUT request to the pre-configured base URL + the provided relative URL. PutAsync() will return the HttpResponseMessage while PutAsync<TResult>() will deserialize the HttpResponseMessage Content into the provided object.
```C#
HttpResponseMessage response = _client.PutAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName);
Example response = _client.PutAsync<Example>("exampleUrl/example?foo=bar", HttpClientNames.ClientName);
```
Pass in a request body by passing an object to the endpoint.
```C#
var exampleModel = new ExampleModel() { Foo = "Bar" };
_client.PutAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName, exampleModel);
//request = "baseUrl/exampleUrl/example"
//request body = { "Foo": "Bar" }
```
Instead of adding the query parameters yourself, you can also provide a list of tuples with parameter-value pairs that will be appended to the relative URL.
```C#
var exampleModel = new ExampleModel() { Foo = "Bar" };
var queryParameters = new List<(string Parameter, string Value)>() { ("foo", "bar") };
_client.PutAsync("exampleUrl/example", HttpClientNames.ClientName, exampleModel, queryParameters);
//request URL = "baseUrl/exampleUrl/example?foo=bar"
//request body = { "Foo": "Bar" }
```
Finally, you can provide a cancellation token to terminate a request prematurely.
```C#
_client.PutAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName, null, new CancellationToken());
```
## DeleteAsync
The DeleteAsync methods will make a DELETE request to the pre-configured base URL + the provided relative URL. DeleteAsync() will return the HttpResponseMessage while DeleteAsync<TResult>() will deserialize the HttpResponseMessage Content into the provided object.
```C#
HttpResponseMessage response = _client.DeleteAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName);
Example response = _client.DeleteAsync<Example>("exampleUrl/example?foo=bar", HttpClientNames.ClientName);
```
Instead of adding the query parameters yourself, you can also provide a list of tuples with parameter-value pairs that will be appended to the relative URL.
```C#
var queryParameters = new List<(string Parameter, string Value)>() { ("foo", "bar") };
_client.DeleteAsync("exampleUrl/example", HttpClientNames.ClientName, queryParameters);
//request URL = "baseUrl/exampleUrl/example?foo=bar"
```
Finally, you can provide a cancellation token to terminate a request prematurely.
```C#
_client.DeleteAsync("exampleUrl/example?foo=bar", HttpClientNames.ClientName, null, new CancellationToken());
```

# Authorization
If your HTTP request requires a Bearer token then the RooHttpClient can be configured to handle the retrieval and storing of the auth token with little configuration of your own. In cases where the HttpResponseMessage returns a 401 (Unauthorized) status code then the client will automatically retry the request with a newly obtained auth token. This is used for if a token expires and needs to be regenerated, eliminating the need for in-code handling of request retry because of an expired token.

The retrieved token will be automatically stored in and retrieved from Redis or MemoryCache if you configure either during startup.

## AuthenticationInfo Model
The AuthenticationInfo model is the only place you need to modify to provide authorization for the RooHttpClient. To attach a token to a request you must change the AuthenticationStrategy property to your desired method of auth. The model below only includes the generic properties, the strategy specific properties can be found below in each auth section.
```C#
{
  AuthenticationStrategy = 0, //[Required] Which type of authorization you'd like to use for this request. AuthenticationStrategy is an enum see below for its values.
  TokenName = "", //[Optional] Name for storing token in the cache, overrides HttpClientName.
  ForceToken = false, //[Optional] Force new token generation, delete the currently cached token and create a new one.
  AdditionalRequestHeaders = new List<(string Name, string Value)>(), //[Optional] Add additional headers to the HTTP request. If a header is needed in both the request and authentication, add it to both Lists.
}
```
### AuthenticationStrategy
**None = 0:** No authentication will be done, no token will be retrieved.
**OAuth = 1:** Authenticate using OAuth.
**ApimCertificate = 2:** Authenticate using Azure APIM with a certificate authorized by APIM.
**ApimClientSecret = 3:** Authenticate using Azure APIM with your client secret id. Not recommended, you should use a certificate to authorized with APIM.
**Basic = 4:** Authenticate using a basic auth scheme.
**PassInToken = 5:** Pass in a token that you've retrieved on your own.

## OAuth
Using the OAuth auth scheme will add 3 key value pairs to the token request; "username" will be the auth username, "password" is the corresponding password, and "grant_type" is set as "password". The token will be stored with an expiration of 1 minute less than the returned expiration time (Expires_In).
```C#
{
  LoginId = "", //[Required] Username to use for authorization.
  Password = "", //[Required] Password for authentication.
  TokenUrl = "", //[Required] URL to request a token from. If authentication client base URL isn't configured in startup you must pass the URL including the base, otherwise only pass the relative.
  AuthenticationHttpClientName = "", //[Optional] Name of client to use for authentication if a client is configured for it in startup.
  AuthenticationHeaders = new List<(string Name, string Value)>() //[Optional] Add additional headers required for your OAuth scheme. If a header is needed in both the request and authentication, add it to both Lists.
}
```
## Azure APIM
Using the Azure APIM scheme has multiple possible sub-strategies. The recommended method is using a certificate that's stored in Azure Key Vault as it doesn't expose your client secret and provides the most security. The following AuthenticationInfo properties are required by every sub-strategy. The token will be stored with an expiration of 59 minutes.
```C#
{
  LoginId = "", //[Required] Azure Active Directory client-id for Azure APIM as.
  ApimScope = "", //[Required] Azure APIM scope.
  ApimSubscriptionKey = "", //[Request] Azure APIM subscription key.
  ApimTenantId = "", //[Required] Azure APIM tenant id.
}
```
### ApimCertificate
The ApimCertificate strategy authenticates with APIM using a pre-authorized certificate. The certificate being used **must** have a private key otherwise APIM authentication will fail. You can pass in the certificate multiple ways, just use the corresponding properties:

**Certificate Stored in Azure Key Vault:** The recommended approach to using Azure APIM authentication. Add the authorized certificate to your Azure Key Vault certificates store. You must then use a credential that has Certificate Get access to the Azure Key Vault. This can be done with a Managed Identity or by giving your application the permission directly.
```C#
{
  ApimCertificateName = "", //[Required] Name of certificate stored in Azure Key Vault for APIM authentication.
  ApimAzureKeyVaultUri = "", //[Required] URI of Azure Key Vault that stores the certificate for APIM authentication.
  ApimAzureToken = new TokenCredential(), //[Required] Token credential with Certificate Get access to the Azure Key Vault.
}

//Managed Identity credential
new DefaultAzureCredentialOptions() { ManagedIdentityClientId = userAssignedClientId };

//Application has direct permission
new DefaultAzureCredentialOptions();
```
**Certificate Pass In:** If you don't store the certificate in Azure Key Vault or want to self-manage access to your certificate you can pass in the certificate.
```C#
{
  ApimCertificate = new X509Certificate2(), //[Required] Certificate to use for APIM authentication.
}
```
**Certificate Generated from String:** If you can't generate the certificate on your own or are only able to retrieve it as a string then this method will generate the certificate and with the provided password as a RSA password.
```C#
{
  ApimCertificateStringAndPassword = (Certificate "", Password ""), //[Required] Certificate as a string with RSA password to use for APIM authentication.
}
```

### ApimClientSecret
If you don't want to use a certificate to authenticate with APIM then you can directly use your client secret. This approach is not recommended due to security concerns.
```C#
{
  ApimClientSecret = "", //[Required] APIM client secret for APIM authentication.
}
```

## Basic
Using the OAuth auth scheme will add 3 key value pairs to the token request; "username" will be the auth username, "password" is the corresponding password, and "grant_type" is set as "password". The token will be stored with an expiration of 1 minute less than the returned expiration time (Expires_In).
```C#
{
  AuthenticationStrategy = 0, //[Required] Which type of authorization you'd like to use for this request. AuthenticationStrategy is an enum see below for its values.
  LoginId = "", //[Optional] Login or username to use for authorization. Used by: OAuth as Username, ApimCertificate as Azure Active Directory client-id, and ApimClientSecret as Azure Active Directory client-id.
  Password = "", //[Optional] Password for authentication. Used by: OAuth.
  TokenUrl = "", //[Optional] URL to request a token from. If authentication client base URL isn't configured in startup you must pass the URL including the base, otherwise only pass the relative. Used by: OAuth and Basic.
  AuthenticationHttpClientName = "", //[Optional] Name of client to use for authentication if a client is configured for it in startup. Used by: OAuth and Basic.
  ApimScope = "", //[Optional] Azure APIM scope. Used by: ApimCertificate and ApimClientSecret
  ApimSubscriptionKey = "", //[Optional] Azure APIM subscription key. Used by: ApimCertificate and ApimClientSecret
  ApimTenantId = "", //[Optional] Azure APIM tenant id. Used by: ApimCertificate and ApimClientSecret
  ApimCertificateName = "", //[Optional] Name of certificate stored in Azure Key Vault for APIM authentication. Used by: ApimCertificate (via Azure Key Vault)
  ApimAzureKeyVaultUri = "", //[Optional] URI of Azure Key Vault that stores the certificate for APIM authentication. Used by: ApimCertificate (via Azure Key Vault)
  ApimAzureToken = new TokenCredential(), //[Optional] Token credential with Certificate Read access to the Azure Key Vault. Used by: ApimCertificate (via Azure Key Vault)
  ApimCertificate = new X509Certificate2(), //[Optional] Certificate to use for APIM authentication if the certificate isn't stored in Azure Key Vault. Used by: ApimCertificate (via direct certificate)
  ApimCertificateStringAndPassword = ("", ""), //[Optional] Certificate as a string with RSA password to use for APIM authentication if the certificate isn't stored in Azure Key Vault. Used by: ApimCertificate (via generating certificate)
  ApimClientSecret = "", //[Optional] APIM client secret for APIM authentication. Used by: ApimClientSecret
  BasicEncodedContent = new List<(string Name, string Value)>(), //[Optional] Encoded content to send with the authentication request. Used by: Basic
  Token = "", //[Optional] APIM client secret for APIM authentication. Used by: PassInToken
  TokenName = "", //[Optional] Name for storing token in the cache, overrides HttpClientName.
  ForceToken = false, //[Optional] Force new token generation, will delete cached token and create a new one.
  AdditionalRequestHeaders = new List<(string Name, string Value)>(), //[Optional] Add additional headers to the HTTP request. If a header is needed in both the request and authentication, add it to both Lists.
  AuthenticationHeaders = new List<(string Name, string Value)>() //[Optional] Add additional headers required for specific authentication strategies.If a header is needed in both the request and authentication, add it to both Lists. Can be used by: OAuth and Basic
```
## Token Pass Through
```C#
{
  AuthenticationStrategy = 0, //[Required] Which type of authorization you'd like to use for this request. AuthenticationStrategy is an enum see below for its values.
  LoginId = "", //[Optional] Login or username to use for authorization. Used by: OAuth as Username, ApimCertificate as Azure Active Directory client-id, and ApimClientSecret as Azure Active Directory client-id.
  Password = "", //[Optional] Password for authentication. Used by: OAuth.
  TokenUrl = "", //[Optional] URL to request a token from. If authentication client base URL isn't configured in startup you must pass the URL including the base, otherwise only pass the relative. Used by: OAuth and Basic.
  AuthenticationHttpClientName = "", //[Optional] Name of client to use for authentication if a client is configured for it in startup. Used by: OAuth and Basic.
  ApimScope = "", //[Optional] Azure APIM scope. Used by: ApimCertificate and ApimClientSecret
  ApimSubscriptionKey = "", //[Optional] Azure APIM subscription key. Used by: ApimCertificate and ApimClientSecret
  ApimTenantId = "", //[Optional] Azure APIM tenant id. Used by: ApimCertificate and ApimClientSecret
  ApimCertificateName = "", //[Optional] Name of certificate stored in Azure Key Vault for APIM authentication. Used by: ApimCertificate (via Azure Key Vault)
  ApimAzureKeyVaultUri = "", //[Optional] URI of Azure Key Vault that stores the certificate for APIM authentication. Used by: ApimCertificate (via Azure Key Vault)
  ApimAzureToken = new TokenCredential(), //[Optional] Token credential with Certificate Read access to the Azure Key Vault. Used by: ApimCertificate (via Azure Key Vault)
  ApimCertificate = new X509Certificate2(), //[Optional] Certificate to use for APIM authentication if the certificate isn't stored in Azure Key Vault. Used by: ApimCertificate (via direct certificate)
  ApimCertificateStringAndPassword = ("", ""), //[Optional] Certificate as a string with RSA password to use for APIM authentication if the certificate isn't stored in Azure Key Vault. Used by: ApimCertificate (via generating certificate)
  ApimClientSecret = "", //[Optional] APIM client secret for APIM authentication. Used by: ApimClientSecret
  BasicEncodedContent = new List<(string Name, string Value)>(), //[Optional] Encoded content to send with the authentication request. Used by: Basic
  Token = "", //[Optional] APIM client secret for APIM authentication. Used by: PassInToken
  TokenName = "", //[Optional] Name for storing token in the cache, overrides HttpClientName.
  ForceToken = false, //[Optional] Force new token generation, will delete cached token and create a new one.
  AdditionalRequestHeaders = new List<(string Name, string Value)>(), //[Optional] Add additional headers to the HTTP request. If a header is needed in both the request and authentication, add it to both Lists.
  AuthenticationHeaders = new List<(string Name, string Value)>() //[Optional] Add additional headers required for specific authentication strategies.If a header is needed in both the request and authentication, add it to both Lists. Can be used by: OAuth and Basic
```
## Clear Token
The ClearToken() method will remove the value that is currently stored in either Redis or MemoryCache, depending on implementation. If neither cache is used then this does nothing.
```C#
_redis.Get("tokenName"); //returns token
ClearToken("tokenName");
_redis.Get("tokenName"); //returns null
```

# Object Deserialization

## SerializationSettings Model

# RooHttpClient Properties
HttpContext, SessionId, TransactionId, ChannelId, UserInfo