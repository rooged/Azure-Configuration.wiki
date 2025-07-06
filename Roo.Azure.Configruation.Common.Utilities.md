Includes type extensions to help with type conversion and service integration for Azure Blob and Azure File Share.

## Type Extensions
There are type extensions for string, DateTime, Enum, object, and ActionResult. Primarily meant to help with type conversion, allowing nullable and null-safe conversion.
```C#
string valueString = "abc";
int convertedInt = valueString.ToInt(); //returns null
string valueString = "abc";
int convertedInt = valueString.ToSafeInt(); //returns 0
```

### FilePath Extensions
The FilePath extensions aren't actually extensions since they'd be string extensions and would convolute the other string extensions.
```C#
string fullPath = FilePath.GetFullPath(path);
```

## Azure Blob and Azure File Share

### Project Startup
The implementations for these are not included in the rest of the program startup so if using these services you will need to add them to dependency injection container yourself.
```C#
builder.Services.TryAddSingleton<IAzureBlobService, AzureBlobService>();
builder.Services.TryAddSingleton<IAzureBlobUploader, AzureBlobUploader>();
```