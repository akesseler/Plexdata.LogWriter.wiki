# LogEvent.Context Property 
 

Gets the context of this logging event.

**Namespace:**&nbsp;<a href="eb9a5cc7-d2e3-ae7a-c26c-307bcf19eeff">Plexdata.LogWriter.Internals.Events</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
public string Context { get; private set; }
```


#### Property Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The logging event context.

#### Implements
<a href="68d1ba39-e9b0-c4c1-8cf6-429459e205a1">ILogEvent.Context</a><br />

## Remarks
The context is in fact an optional argument and should help to identify source of a logging event. For example such a source could be a program, a library or a class.

## See Also


#### Reference
<a href="586a103c-01d0-e758-679a-7195220e5e86">LogEvent Class</a><br /><a href="eb9a5cc7-d2e3-ae7a-c26c-307bcf19eeff">Plexdata.LogWriter.Internals.Events Namespace</a><br />