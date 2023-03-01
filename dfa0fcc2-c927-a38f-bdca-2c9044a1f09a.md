# LogEvent.Message Property 
 

Gets the message of this logging event.

**Namespace:**&nbsp;<a href="eb9a5cc7-d2e3-ae7a-c26c-307bcf19eeff">Plexdata.LogWriter.Internals.Events</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public string Message { get; private set; }
```


#### Property Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The logging event message.

#### Implements
<a href="a278b695-6b00-7f1a-5419-57141345d2bc">ILogEvent.Message</a><br />

## Remarks
Each logging event should have an appropriate message text that contains some details why this issue has happened.

## See Also


#### Reference
<a href="586a103c-01d0-e758-679a-7195220e5e86">LogEvent Class</a><br /><a href="eb9a5cc7-d2e3-ae7a-c26c-307bcf19eeff">Plexdata.LogWriter.Internals.Events Namespace</a><br />