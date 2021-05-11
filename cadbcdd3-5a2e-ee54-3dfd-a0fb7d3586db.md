# LogLevelFatalExtension.Fatal Method (ILogger, String, Exception)
 

This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
public static void Fatal(
	this ILogger logger,
	string message,
	Exception exception
)
```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">Plexdata.LogWriter.Abstraction.ILogger</a><br />The logger used to write the message.</dd><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The message to be written.</dd><dt>exception</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">System.Exception</a><br />The exception to be written.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks
Be aware, nothing will happen if *logger* is `null` or if *message* is `null`, <em>empty</em> or consists only of <em>whitespaces</em> or if *exception* is `null`. In case of the *message* is invalid but the *exception* is valid, the message text is taken from the exception instead.

## See Also


#### Reference
<a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension Class</a><br /><a href="3dca1c58-c0ac-945f-c026-5b3d9977a155">Fatal Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />