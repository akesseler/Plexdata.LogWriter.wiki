# RawFormatter Constructor 
 

The parameterized constructor just initializes all properties.

**Namespace:**&nbsp;<a href="e086ffbc-0a96-dd57-b91a-001de3abd67d">Plexdata.LogWriter.Internals.Formatters</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
public RawFormatter(
	ILoggerSettings settings
)
```


#### Parameters
&nbsp;<dl><dt>settings</dt><dd>Type: <a href="87547d41-c3af-8d26-2663-8ba51d8ad2da">Plexdata.LogWriter.Abstraction.ILoggerSettings</a><br />The settings to be used for data formatting.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.notsupportedexception" target="_blank">NotSupportedException</a></td><td>This exception is thrown if the logging type within provided settings is not set to <a href="31ec81f2-8935-c353-4ed7-50239cc3bf93">Raw</a>.</td></tr></table>

## Remarks
Formatting data depends on some logger settings. Therefore, consumers of this class must provide an instance of <a href="87547d41-c3af-8d26-2663-8ba51d8ad2da">ILoggerSettings</a>.

## See Also


#### Reference
<a href="59b057da-9be1-d536-5736-0423542581bd">RawFormatter Class</a><br /><a href="e086ffbc-0a96-dd57-b91a-001de3abd67d">Plexdata.LogWriter.Internals.Formatters Namespace</a><br /><a href="c460eaae-4c08-0ce5-e146-a5a1218e4345">FormatterBase.FormatterBase(ILoggerSettings)</a><br />