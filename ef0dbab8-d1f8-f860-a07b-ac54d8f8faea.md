# OptionTypeConverter.ToUInt64Standard Method 
 

Converts the value into a 64-bit unsigned integer.

**Namespace:**&nbsp;<a href="0db2bd3e-e75c-9d0a-fcf3-a91e4c29b4f1">Plexdata.ArgumentParser.Converters</a><br />**Assembly:**&nbsp;Plexdata.ArgumentParser.NET (in Plexdata.ArgumentParser.NET.dll) Version: 1.0.7

## Syntax

**C#**<br />
``` C#
private static Object ToUInt64Standard(
	string value
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The value to convert.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a><br />The converted value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank">ArgumentNullException</a></td><td>This exception is thrown if provided value is `null`, empty or consists only of white spaces.</td></tr></table>

## Remarks
This method converts the *value* into a 64-bit unsigned integer.

## See Also


#### Reference
<a href="7f2d694f-f857-9262-9467-c10ab7d3ba4a">OptionTypeConverter Class</a><br /><a href="0db2bd3e-e75c-9d0a-fcf3-a91e4c29b4f1">Plexdata.ArgumentParser.Converters Namespace</a><br />