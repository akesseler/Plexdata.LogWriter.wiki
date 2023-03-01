# LogEvent.Scope Property 
 

Gets the scope of this logging event.

**Namespace:**&nbsp;<a href="eb9a5cc7-d2e3-ae7a-c26c-307bcf19eeff">Plexdata.LogWriter.Internals.Events</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public string Scope { get; private set; }
```


#### Property Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The logging event scope.

#### Implements
<a href="c5daa412-5c35-8446-b83e-df17e277f092">ILogEvent.Scope</a><br />

## Remarks
The scope is in fact an optional argument and should help to identify source of a logging event. For example such a source could be a class or a method.

## See Also


#### Reference
<a href="586a103c-01d0-e758-679a-7195220e5e86">LogEvent Class</a><br /><a href="eb9a5cc7-d2e3-ae7a-c26c-307bcf19eeff">Plexdata.LogWriter.Internals.Events Namespace</a><br />