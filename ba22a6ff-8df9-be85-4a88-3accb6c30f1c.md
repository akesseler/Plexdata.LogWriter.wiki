# MailLogger.Write Method (LogLevel, String, ValueTuple(String, Object)[])
 

This method writes the *message* into the logging target using provided logging *level*.

**Namespace:**&nbsp;<a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Mail (in Plexdata.LogWriter.Mail.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public void Write(
	LogLevel level,
	string message,
	params (string , Object )[] details
)
```


#### Parameters
&nbsp;<dl><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to be used to tag the written logging data.</dd><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The message to be written.</dd><dt>details</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.valuetuple-2" target="_blank">System.ValueTuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>, <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>)[]<br />An optional list of label-value-pair combinations containing additional information.</dd></dl>

#### Implements
<a href="321f1b56-a6bf-63e4-2962-9197bb3d1578">ILogger.Write(LogLevel, String, ValueTuple(String, Object)[])</a><br />

## Remarks

This method performs the actual writing of logging data into the logging target using a particular logging level. Be aware, nothing will happen if *message* is `null`, <em>empty</em> or consists only of <em>whitespaces</em>.


## See Also


#### Reference
<a href="0fdd8cac-1cfb-a4af-38b1-12ab84736883">MailLogger Class</a><br /><a href="571af842-e1ed-f291-b706-7cd1f53729ed">Write Overload</a><br /><a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging Namespace</a><br />