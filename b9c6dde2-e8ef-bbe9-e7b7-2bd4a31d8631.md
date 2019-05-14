# LogLevelILoggerExtension.Error(*TContext*, *TScope*) Method (ILogger(*TContext*), *TScope*, String, ValueTuple(String, Object)[])
 

This method writes the *message* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.2.4

## Syntax

**C#**<br />
``` C#
public static void Error<TContext, TScope>(
	this ILogger<TContext> logger,
	TScope scope,
	string message,
	params (string , Object )[] details
)

```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">Plexdata.LogWriter.Abstraction.ILogger</a>(*TContext*)<br />The logger used to write the message.</dd><dt>scope</dt><dd>Type: *TScope*<br />The logging scope instance to be used.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to be written.</dd><dt>details</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/mt744804" target="_blank">System.ValueTuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)[]<br />An optional list of label-value-pair combinations containing additional information.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TContext</dt><dd>The type to get the logging context from. Such a context might be a class and shall help to find out the source that causes a particular logging message.</dd><dt>TScope</dt><dd>The type that describes the logging scope.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">ILogger</a>(*TContext*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks

The logging context is intended to be some kind of message grouping. Against this background, the context can be used to identify the source (for example a class) of a logging message. In combination with the message scope it would become possible to uniquely identify the caller of a logging message.

The logging scope is intended to be more than just the type name. If type of parameter *scope* is for example a string then this string is used. If type of parameter *scope* is for example of type <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> then the referenced member's <a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> is taken instead. In all other cases the scope text is either taken from the type's <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> or it is just the <a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> of type *TScope*. The usage of full or short name is determined from current settings.

Keep in mind, nothing is gonna happen if *logger* is `null` or if *message* is `null`, `empty` or consists only of white spaces.


## See Also


#### Reference
<a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension Class</a><br /><a href="a8109432-e477-71cd-b7d1-24f11585ae37">Error Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />