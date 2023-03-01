# ConsoleLoggerBase.Write Method 
 

This method writes a logging message.

**Namespace:**&nbsp;<a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console (in Plexdata.LogWriter.Console.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
protected override void Write(
	LogLevel level,
	string context,
	string scope,
	string message,
	Exception exception,
	params (string , Object )[] details
)
```


#### Parameters
&nbsp;<dl><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level of the message to write.</dd><dt>context</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The logging context of the message to write.</dd><dt>scope</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The logging scope of the message to write.</dd><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The real logging message of the message to write.</dd><dt>exception</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">System.Exception</a><br />The exception to be included in the logging message.</dd><dt>details</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.valuetuple-2" target="_blank">System.ValueTuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>, <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>)[]<br />The list of label-value-pairs to be included in the logging message.</dd></dl>

## Remarks

The logging message to write depends of current logger settings.

Nothing is gonna happen if logging is disabled, or if provided logging level is below configured logging level, or if the complete logging message is empty.


## See Also


#### Reference
<a href="1dba97a0-115f-ce3a-f903-2f76359e5a99">ConsoleLoggerBase Class</a><br /><a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging Namespace</a><br /><a href="ab6a3ef4-3146-5320-31be-3dd79654d742">LoggerBase(TSettings).IsDisabled</a><br /><a href="9b0f1d37-5d4c-4aa9-ed24-4147818946da">LoggerBase(TSettings).IsEnabled(LogLevel)</a><br /><a href="06818ec6-7a04-40ea-123d-1691d0410677">LoggerBase(TSettings).CreateOutput(LogLevel, String, String, String, Exception, ValueTuple(String, Object)[])</a><br />