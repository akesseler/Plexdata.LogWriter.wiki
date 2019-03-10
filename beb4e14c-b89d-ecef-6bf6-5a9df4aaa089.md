# LogLevelILoggerExtension.Message Method (ILogger, String, Exception, ValueTuple(String, Object)[])
 

This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.0.1

## Syntax

**C#**<br />
``` C#
public static void Message(
	this ILogger logger,
	string message,
	Exception exception,
	params (string , Object )[] details
)
```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">Plexdata.LogWriter.Abstraction.ILogger</a><br />The logger used to write the message.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to be written.</dd><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception to be written.</dd><dt>details</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/mt744804" target="_blank">System.ValueTuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)[]<br />An optional list of label-value-pair combinations containing additional information.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Keep in mind, nothing is gonna happen if *logger* is `null` or if *message* is `null`, `empty` or consists only of white spaces or if *exception* is `null`. In case of the *message* is invalid but the *exception* is valid, the message text is taken from the exception instead.

## See Also


#### Reference
<a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension Class</a><br /><a href="b199ac8c-5a75-1806-5fe0-e0c71e15587d">Message Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />