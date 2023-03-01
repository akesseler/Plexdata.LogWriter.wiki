# LogLevelTraceExtension.Trace(*TContext*) Method (ILogger(*TContext*), String, ValueTuple(String, Object)[])
 

This method writes the *message* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public static void Trace<TContext>(
	this ILogger<TContext> logger,
	string message,
	params (string , Object )[] details
)

```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">Plexdata.LogWriter.Abstraction.ILogger</a>(*TContext*)<br />The logger used to write the message.</dd><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The message to be written.</dd><dt>details</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.valuetuple-2" target="_blank">System.ValueTuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>, <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>)[]<br />An optional list of label-value-pair combinations containing additional information.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TContext</dt><dd>The type to get the logging context from. Such a context might be a class and shall help to find out the source that causes a particular logging message.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">ILogger</a>(*TContext*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks
Be aware, nothing will happen if *logger* is `null` or if *message* is `null`, <em>empty</em> or consists only of <em>whitespaces</em>.

## See Also


#### Reference
<a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension Class</a><br /><a href="c9eec9fa-d5de-db7d-4f62-7deadaa21c6c">Trace Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />