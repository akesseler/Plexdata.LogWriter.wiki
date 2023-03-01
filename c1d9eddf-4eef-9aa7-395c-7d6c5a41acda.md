# StreamLogger.Write Method (LogLevel, String)
 

This method writes the *message* into the logging target using provided logging *level*.

**Namespace:**&nbsp;<a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Stream (in Plexdata.LogWriter.Stream.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public void Write(
	LogLevel level,
	string message
)
```


#### Parameters
&nbsp;<dl><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to be used to tag the written logging data.</dd><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The message to be written.</dd></dl>

#### Implements
<a href="741e0292-df39-8b0f-e96c-7d1f65648291">ILogger.Write(LogLevel, String)</a><br />

## Remarks

This method performs the actual writing of logging data into the logging target using a particular logging level. Be aware, nothing will happen if *message* is `null`, <em>empty</em> or consists only of <em>whitespaces</em>.


## See Also


#### Reference
<a href="3be48abd-e31b-02a4-83a8-abb389cb8ce0">StreamLogger Class</a><br /><a href="488a8b10-4717-1d06-9d3d-e55c7c925e68">Write Overload</a><br /><a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging Namespace</a><br />