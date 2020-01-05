# ProcessingExtension.IsSupportedDataType Method 
 

Convenient method to check if a parameter type is one of the supported type.

**Namespace:**&nbsp;<a href="c760f48f-fdfc-5bde-6a58-6921976dd35a">Plexdata.ArgumentParser.Extensions</a><br />**Assembly:**&nbsp;Plexdata.ArgumentParser.NET (in Plexdata.ArgumentParser.NET.dll) Version: 1.0.6

## Syntax

**C#**<br />
``` C#
public static bool IsSupportedDataType(
	this ParameterObjectAttribute parameter,
	PropertyInfo property
)
```


#### Parameters
&nbsp;<dl><dt>parameter</dt><dd>Type: <a href="0ca39e10-f04e-9ef0-75ee-06c76dacbd2e">Plexdata.ArgumentParser.Attributes.ParameterObjectAttribute</a><br />The parameter to check its type.</dd><dt>property</dt><dd>Type: System.Reflection.PropertyInfo<br />The property information that contain additional type information.</dd></dl>

#### Return Value
Type: Boolean<br />True, if type is supported and false otherwise.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="0ca39e10-f04e-9ef0-75ee-06c76dacbd2e">ParameterObjectAttribute</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This convenient method checks if a parameter type is one of the supported type.

## See Also


#### Reference
<a href="02592ad7-5c1c-8dfd-e06e-b19ae1476d65">ProcessingExtension Class</a><br /><a href="c760f48f-fdfc-5bde-6a58-6921976dd35a">Plexdata.ArgumentParser.Extensions Namespace</a><br />