# LogLevelILoggerExtension.Fatal(*TContext*) Method (ILogger(*TContext*), String, ValueTuple(String, Object)[])
 

This method writes the *message* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.4.2

## Syntax

**C#**<br />
``` C#
public static void Fatal<TContext>(
	this ILogger<TContext> logger,
	string message,
	params (string , Object )[] details
)

```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">Plexdata.LogWriter.Abstraction.ILogger</a>(*TContext*)<br />The logger used to write the message.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to be written.</dd><dt>details</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/mt744804" target="_blank">System.ValueTuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)[]<br />An optional list of label-value-pair combinations containing additional information.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TContext</dt><dd>The type to get the logging context from. Such a context might be a class and shall help to find out the source that causes a particular logging message.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">ILogger</a>(*TContext*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Keep in mind, nothing is gonna happen if *logger* is `null` or if *message* is `null`, `empty` or consists only of white spaces.

## See Also


#### Reference
<a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension Class</a><br /><a href="20701006-e43b-ff02-0ea5-30a05735cbdf">Fatal Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />