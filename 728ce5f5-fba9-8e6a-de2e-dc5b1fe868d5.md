# PersistentLoggerBase Constructor (IPersistentLoggerSettings, IPersistentLoggerFacade, IObservableQueue(String))
 

The extended class constructor.

**Namespace:**&nbsp;<a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Persistent (in Plexdata.LogWriter.Persistent.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
protected PersistentLoggerBase(
	IPersistentLoggerSettings settings,
	IPersistentLoggerFacade facade,
	IObservableQueue<string> scheduler
)
```


#### Parameters
&nbsp;<dl><dt>settings</dt><dd>Type: <a href="7add57e9-401c-9788-39f2-4b40b6b4213a">Plexdata.LogWriter.Abstraction.IPersistentLoggerSettings</a><br />The settings to be used.</dd><dt>facade</dt><dd>Type: <a href="95d69b99-9754-53d8-577b-02fa86f99982">Plexdata.LogWriter.Abstraction.IPersistentLoggerFacade</a><br />The facade to be used.</dd><dt>scheduler</dt><dd>Type: <a href="f6246944-3211-e264-8a7f-41a560e3832e">Plexdata.LogWriter.Abstraction.IObservableQueue</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>)<br />The scheduler to be used.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank">ArgumentNullException</a></td><td>This exception is thrown either if the *settings* or the *facade* or the *scheduler* is `null`.</td></tr></table>

## Remarks
This constructor performs a parameter validation, attaches the facade as well as the scheduler and initializes other properties.

## See Also


#### Reference
<a href="c770aefc-9991-c9ea-782f-3b7e9ea9b2b4">PersistentLoggerBase Class</a><br /><a href="987c15ca-2f07-6229-27ae-68eae3a8b18d">PersistentLoggerBase Overload</a><br /><a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging Namespace</a><br /><a href="ed35abfe-b2d2-09b0-fd97-e75532343cd5">PersistentLoggerBase.PersistentLoggerBase(IPersistentLoggerSettings, IPersistentLoggerFacade)</a><br />