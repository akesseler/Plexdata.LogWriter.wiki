# ConsoleLogger(*TContext*).Write Method (LogLevel, String, ValueTuple(String, Object)[])
 

This method writes the *message* into the logging target using provided logging *level*.

**Namespace:**&nbsp;<a href="62a2e03c-7468-4518-62a5-f6dda49924d8">Plexdata.LogWriter.Logging.Console.Standard</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console.Standard (in Plexdata.LogWriter.Console.Standard.dll) Version: 1.0.0.1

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
&nbsp;<dl><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to be used to tag the written logging data.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to be written.</dd><dt>details</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/mt744804" target="_blank">System.ValueTuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)[]<br />An optional list of label-value-pair combinations containing additional information.</dd></dl>

#### Implements
<a href="321f1b56-a6bf-63e4-2962-9197bb3d1578">ILogger.Write(LogLevel, String, ValueTuple(String, Object)[])</a><br />

## Remarks

This method performs the actual writing of logging data into the logging target using a particular logging level. Be aware, nothing will happen if *message* is `null`, `empty` or consists only of white spaces.


## See Also


#### Reference
<a href="7f60ca74-ab48-b9ec-00ee-b0055ef50600">ConsoleLogger(TContext) Class</a><br /><a href="00b9d3ea-1640-7113-735c-5f1380dc749a">Write Overload</a><br /><a href="62a2e03c-7468-4518-62a5-f6dda49924d8">Plexdata.LogWriter.Logging.Console.Standard Namespace</a><br />