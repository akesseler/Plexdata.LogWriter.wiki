# LogTime Enumeration
 

This enumeration defines all currently supported time types.

**Namespace:**&nbsp;<a href="c1846835-9768-fb42-a5d7-683c7f4b2863">Plexdata.LogWriter.Definitions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public enum LogTime
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Plexdata.LogWriter.Definitions.LogTime.Utc">**Utc**</td><td>0</td><td>The message timestamp should use UTC time.</td></tr><tr><td /><td target="F:Plexdata.LogWriter.Definitions.LogTime.Local">**Local**</td><td>1</td><td>The message timestamp should use local time.</td></tr><tr><td /><td target="F:Plexdata.LogWriter.Definitions.LogTime.Default">**Default**</td><td>1</td><td>The message timestamp should use default time, which is Local time.</td></tr></table>

## Remarks
The only possible distinction is between UTC and local time, at the moment.

## See Also


#### Reference
<a href="c1846835-9768-fb42-a5d7-683c7f4b2863">Plexdata.LogWriter.Definitions Namespace</a><br />