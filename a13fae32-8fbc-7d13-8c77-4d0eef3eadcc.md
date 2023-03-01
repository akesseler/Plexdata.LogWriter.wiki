# XmlFormatter.Format Method 
 

This method formats provided logging event and writes the result back into provided string builder.

**Namespace:**&nbsp;<a href="e086ffbc-0a96-dd57-b91a-001de3abd67d">Plexdata.LogWriter.Internals.Formatters</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public void Format(
	StringBuilder builder,
	ILogEvent value
)
```


#### Parameters
&nbsp;<dl><dt>builder</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.stringbuilder" target="_blank">System.Text.StringBuilder</a><br />The string builder instance that takes the formatted logging event.</dd><dt>value</dt><dd>Type: <a href="f884d9e0-cace-8fcb-95f0-65b2efa26c35">Plexdata.LogWriter.Abstraction.ILogEvent</a><br />The logging event instance to be formatted.</dd></dl>

#### Implements
<a href="455ae841-5f64-90b5-db5b-555e05b777e2">ILogEventFormatter.Format(StringBuilder, ILogEvent)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank">ArgumentNullException</a></td><td>This exception is thrown as soon as one the parameters is `null`.</td></tr></table>

## Remarks
Intentionally, the XML formatter does not skip any of the message parts. This means that an <em>empty</em> string is used if a particular part is not valid.

## See Also


#### Reference
<a href="e9c1526e-f7f0-65a9-9972-b2903b00693c">XmlFormatter Class</a><br /><a href="e086ffbc-0a96-dd57-b91a-001de3abd67d">Plexdata.LogWriter.Internals.Formatters Namespace</a><br /><a href="bd50b33f-4c09-6401-cc19-a0884d09d104">ILoggerSettings.ShowKey</a><br /><a href="409bee15-4423-86d3-1e7d-4ed2f13c9042">ILoggerSettings.ShowTime</a><br />