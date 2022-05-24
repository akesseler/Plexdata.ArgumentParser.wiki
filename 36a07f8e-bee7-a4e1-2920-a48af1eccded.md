# ArgumentProcessor(*TInstance*).ValidateOptionalDependencies Method 
 

Validates all optional dependency properties.

**Namespace:**&nbsp;<a href="73ec3643-7b23-c156-b7b7-8959eb023485">Plexdata.ArgumentParser.Processors</a><br />**Assembly:**&nbsp;Plexdata.ArgumentParser.NET (in Plexdata.ArgumentParser.NET.dll) Version: 1.0.7

## Syntax

**C#**<br />
``` C#
private void ValidateOptionalDependencies(
	ArgumentProcessorSetting source,
	IEnumerable<ArgumentProcessorSetting> others,
	IEnumerable<ArgumentProcessorSetting> overall
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="42a64ba7-255d-0761-7b81-64582c8e7308">Plexdata.ArgumentParser.Processors.ArgumentProcessorSetting</a><br />The source setting.</dd><dt>others</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="42a64ba7-255d-0761-7b81-64582c8e7308">ArgumentProcessorSetting</a>)<br />The list of other settings.</dd><dt>overall</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="42a64ba7-255d-0761-7b81-64582c8e7308">ArgumentProcessorSetting</a>)<br />The list of overall dependency settings.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="fc93f032-f412-2a9d-1257-425161f55412">DependentViolationException</a></td><td>This exception is thrown in case of a dependency violation takes place.</td></tr></table>

## Remarks
This method validates all properties that are marked as optional dependency.

## See Also


#### Reference
<a href="6a381531-32c7-03dc-ac46-253eb412f102">ArgumentProcessor(TInstance) Class</a><br /><a href="73ec3643-7b23-c156-b7b7-8959eb023485">Plexdata.ArgumentParser.Processors Namespace</a><br />