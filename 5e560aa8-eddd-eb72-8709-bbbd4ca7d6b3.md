# LogLevelErrorExtension.Error Method (ILogger, Exception)
 

This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public static void Error(
	this ILogger logger,
	Exception exception
)
```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">Plexdata.LogWriter.Abstraction.ILogger</a><br />The logger used to write the message.</dd><dt>exception</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">System.Exception</a><br />The message to be written.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks
Be aware, nothing will happen if *logger* is `null` or if *exception* is `null`.

## See Also


#### Reference
<a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension Class</a><br /><a href="75109e77-51bf-1108-7c65-19f795a37202">Error Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />