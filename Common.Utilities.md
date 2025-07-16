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
string result = value.ToInt(); //returns ex***@example.com
var value = "e@example.com";
string result = value.ToInt(); //returns e***@example.com
var value = "";
string result = value.ToSafeInt(); //returns string.Empty
```
### FirstCharToUpper
Capitalizes the first character of a string.
```C#
var value = "abc";
int result = value.ToInt(); //returns Abc
var value = "Abc";
int? result = value.ToInt(); //returns Abc
var value = "abc";
int result = value.ToSafeInt(); //returns 0
```
### ToInt and ToSafeInt
```C#
var value = "123";
int result = value.ToInt(); //returns 123
var value = "abc";
int? result = value.ToInt(); //returns null
var value = "abc";
int result = value.ToSafeInt(); //returns 0
```
### ToInt and ToSafeInt
```C#
var value = "123";
int result = value.ToInt(); //returns 123
var value = "abc";
int? result = value.ToInt(); //returns null
var value = "abc";
int result = value.ToSafeInt(); //returns 0
```
## FilePath Extensions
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