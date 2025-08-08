Includes type extensions to help with type conversion and service integration for Azure Blob and Azure File Share.

# Type Extensions
There are type extensions for string, DateTime, Enum, object, and ActionResult. Primarily meant to help with type conversion, with options for nullable and null-safe conversion.

## String Extensions
The string extensions primarily deal with converting a string to other types, with options for nullable or null-safe conversion. Null-safe conversions return default values instead of null when conversion fails. There's also extensions encoding, masking an email, and manipulating string.
### ToBool and ToSafeBool
```C#
var value = "true";
bool result = value.ToBool(); //returns true
var value = "abc";
bool? result = value.ToBool(); //returns null
var value = "abc";
bool result = value.ToSafeBool(); //returns false
```
### ToDecimal and ToSafeDecimal
```C#
var value = "12.34";
decimal result = value.ToDecimal(); //returns 12.34
var value = "abc";
decimal? result = value.ToDecimal(); //returns null
var value = "abc";
decimal result = value.ToSafeDecimal(); //returns 0
```
### ToDouble and ToSafeDouble
```C#
var value = "12.34";
double result = value.ToDouble(); //returns 12.34
var value = "abc";
double? result = value.ToDouble(); //returns null
var value = "abc";
double result = value.ToSafeDouble(); //returns 0
```
### ToLong and ToSafeLong
```C#
var value = "1234567890";
long result = value.ToLong(); //returns 1234567890
var value = "abc";
long? result = value.ToLong(); //returns null
var value = "abc";
long result = value.ToSafeLong(); //returns 0
```
### ToFloat and ToSafeFloat
```C#
var value = "1.23456789";
float result = value.ToFloat(); //returns 1.23456789
var value = "abc";
float? result = value.ToFloat(); //returns null
var value = "abc";
float result = value.ToSafeFloat(); //returns 0
```
### ToShort and ToSafeShort
```C#
var value = "123";
short result = value.ToShort(); //returns 123
var value = "abc";
short? result = value.ToShort(); //returns null
var value = "abc";
short result = value.ToSafeShort(); //returns 0
```
### ToDateTime and ToSafeDateTime
```C#
var value = "06/07/2020";
DateTime result = value.ToDateTime(); //returns a DateTime with Date of 06/07/2020 and time 0
var value = "abc";
DateTime? result = value.ToDateTime(); //returns null
var value = "abc";
DateTime result = value.ToSafeDateTime(); //returns DateTime.MinValue
```
### ToGuid and ToSafeGuid
```C#
var value = "27fc633b-8b18-44fa-90e0-2b0be9de284b";
Guid result = value.ToGuid(); //returns Guid with a string equivalent of 27fc633b-8b18-44fa-90e0-2b0be9de284b
var value = "abc";
Guid? result = value.ToGuid(); //returns null
var value = "abc";
Guid result = value.ToSafeGuid(); //returns 00000000-0000-0000-0000-000000000000
```
### ToTitleCase
Converts the first letter of each word to upper case and the rest to lower case. Option to include or ignore words that are all upper letters (ignore acronyms or not). Default is include them.
```C#
var value = "the quiCk BRown FOX JuMPeD oVER THe laZy dOg";
string result = value.ToTitleCase(); //returns The Quick Brown Fox Jumped Over The Lazy Dog
var value = "the quiCk BRown FOX JuMPeD oVER THe laZy dOg";
string result = value.ToTitleCase(false); //returns The Quick Brown FOX Jumped Over The Lazy Dog
var value = "";
string result = value.ToTitleCase(); //returns string.Empty
```
### ToNumbersOnly
Returns only the numbers from a string.
```C#
var value = "123-456-7890";
string result = value.ToNumbersOnly(); //returns 124567890
var value = "abc";
string result = value.ToInt(); //returns string.Empty
var value = "";
string result = value.ToSafeInt(); //returns string.Empty
```
### Truncate
Safe implementation of Remove. Removes characters after the provided index. Won't throw an error if the index is outside the bounds of the current string, just returns the original string.
```C#
var value = "abcdef";
string result = value.Truncate(3); //returns abc
var value = "abcdef";
string result = value.Truncate(9); //returns abcdef
var value = "";
string result = value.Truncate(2); //returns string.Empty
```
### IsValidEmailFormat
Checks if a string is in a valid email address format. Doesn't check if the email or domain are valid.
```C#
var value = "example@test.com";
bool result = value.IsValidEmailFormat(); //returns true
var value = "abc";
bool result = value.IsValidEmailFormat(); //returns false
var value = "";
bool result = value.IsValidEmailFormat(); //returns false
```
### ToSafeString
Converts a string to an escaped safe string.
```C#
var value = "a&bc";
string result = value.ToSafeString(); //returns a&amp;bc
var value = "";
string result = value.ToSafeString(); //returns string.Empty
```
### EnsureEndsWith
Ensure a string ends with another string, appends the second string if the first doesn't end with it.
```C#
var value = "abcdef";
string result = value.EnsureEndsWith("def"); //returns abcdef
var value = "abc";
string result = value.EnsureEndsWith("def"); //returns abcdef
var value = "";
string result = value.ToSafeInt("abc"); //returns string.Empty
```
### MaskEmail
Mask the address of an email but not the domain.
```C#
var value = "example@example.com";
string result = value.MaskEmail(); //returns ex***@example.com
var value = "ex@example.com";
string result = value.MaskEmail(); //returns ex***@example.com
var value = "";
string result = value.MaskEmail(); //returns string.Empty
```
### FirstCharToUpper
Capitalizes the first character of a string.
```C#
var value = "abc";
int result = value.FirstCharToUpper(); //returns Abc
var value = "Abc";
int? result = value.FirstCharToUpper(); //returns Abc
var value = "";
int result = value.FirstCharToUpper(); //returns string.Empty
```
### Base64Encode
Converts a string to a base 64 encoded string by encoding to UTF8 then converting to the string.
```C#
var value = "example";
string result = value.Base64Encode(); //returns ZXhhbXBsZQ==
var value = "";
string result = value.Base64Encode(); //returns string.Empty
```
### IsNullOrEmpty
Checks if the string is null or empty (length = 0). Does the same thing as string.IsNullOrEmpty but as a type extension.
```C#
var value = "abc";
string result = value.IsNullOrEmpty(); //returns false
var value = "";
string result = value.IsNullOrEmpty(); //returns true
string? value = null;
string result = value.IsNullOrEmpty(); //returns true
```
### IsNullEmptyOrWhitespace
Checks if the string is null, empty (length = 0), or only whitespace characters. Does the same thing as string.IsNullOrWhitespace but as a type extension.
```C#
var value = "abc";
string result = value.IsNullOrEmpty(); //returns false
var value = "";
string result = value.IsNullOrEmpty(); //returns true
string? value = null;
string result = value.IsNullOrEmpty(); //returns true
string value = " /n";
string result = value.IsNullOrEmpty(); //returns true
```

## Char Extensions
The char extensions primarily deal with converting a letter cases and checking if a character is a letter or digit.
### ToLower
Converts an uppercase letter to a lowercase letter. If not a letter, returns the original character.
```C#
var value = "A";
char result = value.ToLower(); //returns a
var value = "a";
char result = value.ToLower(); //returns a
var value = "8";
char result = value.ToLower(); //returns 8
```
### ToUpper
Converts a lowercase letter to an uppercase letter. If not a letter, returns the original character.
```C#
var value = "a";
char result = value.ToUpper(); //returns A
var value = "A";
char result = value.ToUpper(); //returns A
var value = "8";
char result = value.ToUpper(); //returns 8
```
### IsLetter
Checks if a character is a letter. If a letter returns true, if not a letter returns false.
```C#
var value = "a";
char result = value.IsLetter(); //returns true
var value = "3";
char result = value.IsLetter(); //returns false
var value = "%";
char result = value.IsLetter(); //returns false
```
### IsUpper
Checks if a character is an uppercase letter. If an uppercase letter returns true, if not returns false.
```C#
var value = "A";
char result = value.IsUpper(); //returns true
var value = "a";
char result = value.IsUpper(); //returns false
var value = "%";
char result = value.IsUpper(); //returns false
```
### IsLower
Checks if a character is a lowercase letter. If an lowercase letter returns true, if not returns false.
```C#
var value = "a";
char result = value.IsLower(); //returns true
var value = "A";
char result = value.IsLower(); //returns false
var value = "%";
char result = value.IsLower(); //returns false
```
### IsDigit
Checks if a character is a digit (0-9). If a digit returns true, if not a digit returns false.
```C#
var value = "2";
char result = value.IsDigit(); //returns true
var value = "A";
char result = value.IsDigit(); //returns false
var value = "%";
char result = value.IsDigit(); //returns false
```
### IsAlphanumeric
Checks if a character is alphanumeric (either a letter or digit (0-9)). If a letter or digit returns true, if not returns false.
```C#
var value = "a";
char result = value.IsAlphanumeric(); //returns true
var value = "A";
char result = value.IsAlphanumeric(); //returns true
var value = "0";
char result = value.IsAlphanumeric(); //returns true
var value = "%";
char result = value.IsAlphanumeric(); //returns false
```

## DateTime Extensions
The DateTime extensions provide methods for adding only business days, getting the number of days between dates, remove milliseconds, and convert to the 3 main US time zones (pacific, eastern, and central).
### AddBusinessDays
Adds only business (non-weekend) days to a date. Does **not** account for holidays, this only skips weekends.
```C#
var value = DateTime.Now; //This day being a Monday (1/1)
DateTime result = value.AddBusinessDays(5); //returns the next Monday (1/8) 5 business days + 2 weekend days
var value = DateTime.Now; //This day being a Monday (1/1)
DateTime result = value.AddBusinessDays(7); //returns the next Wednesday (1/10) 7 business days + 2 weekend days
var value = DateTime.Now; //This day being a Saturday (1/1)
DateTime result = value.AddBusinessDays(5); //returns the next Friday (1/7)
```
### GetBusinessDaysBetweenDates
Gets the number of business (non-weekend) days between two dates. Does **not** account for holidays, this only skips weekends.
```C#
var value = DateTime.Now; //This day being a Monday (1/1)
var value2 = value.AddDays(7); //This day being a Monday (1/8)
DateTime result = value.GetBusinessDaysBetweenDates(value2); //returns 5, 5 business days + 2 weekend days
var value = DateTime.Now; //This day being a Monday (1/1)
var value2 = value.AddDays(9); //This day being a Monday (1/10)
DateTime result = value.GetBusinessDaysBetweenDates(value2); //returns 7, 7 business days + 2 weekend days
var value = DateTime.Now; //This day being a Saturday (1/1)
var value2 = value.AddDays(3); //This day being a Tuesday (1/4)
DateTime result = value.GetBusinessDaysBetweenDates(value2); //returns 2, 2 business days + 1 weekend day
```
### GetDaysBetweenDates
Gets the number of days between two dates.
```C#
var value = DateTime.Now; //This day being a Monday (1/1)
var value2 = value.AddDays(7); //This day being a Monday (1/8)
DateTime result = value.GetDaysBetweenDates(value2); //returns 7
```
### GetYearsBetweenDates
Gets the number of years between two dates.
```C#
var value = DateTime.Now; //This day being a the year 2000
var value2 = value.AddYears(5); //This day being the year 2005
DateTime result = value.GetYearsBetweenDates(value2); //returns 5
```
### RemoveMilliseconds
Returns a new DateTime object with the milliseconds set to 0.
```C#
var value = DateTime.Now; //The value being 01/01/2000 01:01:01.123456
DateTime result = value.GetBusinessDaysBetweenDates(value2); //returns 01/01/2000 01:01:01
```
### ToEst
Returns a new DateTime object with the time set to Eastern UTC-5.
```C#
var value = DateTime.Now; //The time being 01/01/2000 12:00:00 (12pm pacific)
DateTime result = value.ToEst(); //returns 01/01/2000 15:00:00 (3pm eastern)
```
### ToEstFromUtc
Returns a new DateTime object with the time set to Eastern UTC-5 when the original time was in UTC.
```C#
var value = DateTime.Now; //The time being 01/01/2000 17:00:00 (5pm UTC)
DateTime result = value.ToEstFromUtc(); //returns 01/01/2000 12:00:00 (12pm eastern)
```
### ToPst
Returns a new DateTime object with the time set to Pacific UTC-8.
```C#
var value = DateTime.Now; //The time being 01/01/2000 15:00:00 (3pm eastern)
DateTime result = value.ToPst(); //returns 01/01/2000 12:00:00 (12pm pacific)
```
### ToPstFromUtc
Returns a new DateTime object with the time set to Pacific UTC-8 when the original time was in UTC.
```C#
var value = DateTime.Now; //The time being 01/01/2000 20:00:00 (8pm UTC)
DateTime result = value.ToPstFromUtc(); //returns 01/01/2000 12:00:00 (12pm pacific)
```
### ToCst
Returns a new DateTime object with the time set to Central UTC-6.
```C#
var value = DateTime.Now; //The time being 01/01/2000 12:00:00 (12pm pacific)
DateTime result = value.ToCst(); //returns 01/01/2000 14:00:00 (2pm central)
```
### ToCstFromUtc
Returns a new DateTime object with the time set to Central UTC-6 when the original time was in UTC.
```C#
var value = DateTime.Now; //The time being 01/01/2000 18:00:00 (6pm UTC)
DateTime result = value.ToCstFromUtc(); //returns 01/01/2000 12:00:00 (12pm central)
```

## Enum Extensions
The Enum extensions provides methods for retrieving the Display(Name) attribute from System.ComponentModel.DataAnnotations.
### GetDisplayName and GetSafeDisplayName
```C#
public enum Example
{
  [Display(Name = "example")]
  Example = 0,
  ExampleNull = 1
}
string result = Example.Name.GetDisplayName(); //returns example
string? result = ExampleNull.Name.GetDisplayName(); //returns null
string result = ExampleNull.Name.GetSafeDisplayName(); //returns string.Empty
```

## Object Extensions
The object extensions provides methods for converting an object to a query string and converting an object to a base 64 string.
### ToQueryString
Converts an object's properties to a query string ({propertyName}={value}&{propertyName2}={value2}&...)
```C#
public Example
{
  public string Property { get; set; }
  public int Property2 { get; set; }
}
var value = new Example() { Property = "value", Property2 = 1 };
string result = value.ToQueryString(); //returns ?Property=value&Property2=1
```
### ConvertToBase64
Converts a Stream to a base 64 encoded string by reading the stream to a byte array and then converting the array to a stream.

## ActionResult Extensions
The ActionResult extensions provides methods for safely retrieving the value of from an OkObjectResult.
### GetValue<T>
```C#
var value = OkObjectResult("test");
string result = value.GetValue(); //returns test
```

## FilePath Extensions
The FilePath extensions aren't actually extension methods since they'd be string extensions and would convolute the other string extensions. So they're accessed as a static class.
```C#
string fullPath = FilePath.GetFullPath(path);
```
### CheckValidFileName
Checks if a string contains invalid file name characters. Returns true if the name is valid, false if the name contains invalid characters. Returns false if the name is null, empty, or contains only whitespace.
```C#
var value = "example";
string result = FilePath.CheckValidFilePath(value); //returns true
var value = "examp|e";
string result = FilePath.CheckValidFilePath(value); //returns false
var value = "";
string result = FilePath.CheckValidFilePath(value); //returns false
```
### CheckValidFilePath
Checks if a string contains invalid file path characters. Returns true if the path is valid, false if the path contains invalid characters. Returns false if the path is null, empty, or contains only whitespace.
```C#
var value = "\example";
string result = FilePath.CheckValidFilePath(value); //returns true
var value = "\examp|e";
string result = FilePath.CheckValidFilePath(value); //returns false
var value = "";
string result = FilePath.CheckValidFilePath(value); //returns false
```
### GetFullPath
Gets the absolute path based on the applications current base directory. Returns string.Empty if the path is null, empty, or contains only whitespace.
### GetBasePath
Generates the base path with a base path and non-absolute path, do **not** use with user inputs since it doesn't validate the paths. Returns string.Empty if the path is null, empty, or contains only whitespace.
### BuildValidPathFromAllowedPath
Builds a safe, valid path from two strings with the second input being the base path (allowedPath). Checks for rooted paths, reserved names (on Windows devices), valid path's, and valid URL's.
### ValidateUrl
Checks that a URL is valid. Returns true if it is. Returns false if the path is null, empty, and URL scheme is HTTPS/HTTP.
```C#
var value = "https://example.com";
string result = FilePath.ValidateUrl(value); //returns true
var value = "example.com";
string result = FilePath.ValidateUrl(value); //returns false
var value = "";
string result = FilePath.ValidateUrl(value); //returns false
```

# BlobService
Service for interacting with Azure Blob storage. It includes methods for getting the storage URL, creating Blob Container clients, creating Blob clients, getting files, deleting Blobs, and uploading files. The service also caches the created Blob Container clients and Blob clients so that clients can be reused without creating a new connection.
## Project Startup
To make use of the blob service you must add it to the service container in Program.cs.
```C#
builder.Services.TryAddSingleton<IBlobService, BlobService>();
```
## GetAzureStorageUrl
Creates and returns the Azure Blob storage URL from the storage name, container name, and blob name.
## GetContainerClient
Creates and caches a BlobContainerClient. Checks if a client with the same storage name and container name exists, returns that instead of creating a new client. Otherwise, creates a new client from the storage and container name's.
## GetBlobClient
Creates and caches a BlobClient. Checks if a client with the same blob name exists, returns that instead of creating a new client. Otherwise, creates a new client from an existing BlobContainerClient and blob name.

# FileShareService
Service for interacting with Azure File Share storage. It includes methods for creating Share clients, checking if a directory exists, creating a directory, retrieving files, and uploading files. The service also caches the created Share clients so that clients can be reused without creating a new connection.
## Project Startup
To make use of the file share service you must add it to the service container in Program.cs.
```C#
builder.Services.TryAddSingleton<IFileShareService, FileShareService>();
```
## CreateFileShareClient
Creates and caches a ShareClient. Checks if a client with the same storage name and container name exists, returns that instead of creating a new client. Otherwise, creates a new client from the storage connection string and file share name.