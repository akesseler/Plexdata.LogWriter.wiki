# LogLevelILoggerExtension.Verbose(*TContext*) Method (ILogger(*TContext*), String, Exception)
 

This method writes the *message* and the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.1.0

## Syntax

**C#**<br />
``` C#
public static void Verbose<TContext>(
	this ILogger<TContext> logger,
	string message,
	Exception exception
)

```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">Plexdata.LogWriter.Abstraction.ILogger</a>(*TContext*)<br />The logger used to write the message.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to be written.</dd><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception to be written.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TContext</dt><dd>The type to get the logging context from. Such a context might be a class and shall help to find out the source that causes a particular logging message.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">ILogger</a>(*TContext*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Keep in mind, nothing is gonna happen if *logger* is `null` or if *message* is `null`, `empty` or consists only of white spaces or if *exception* is `null`. In case of the *message* is invalid but the *exception* is valid, the message text is taken from the exception instead.

## See Also


#### Reference
<a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension Class</a><br /><a href="034a5c39-4f5f-05b8-4d29-f05ce63349b8">Verbose Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />