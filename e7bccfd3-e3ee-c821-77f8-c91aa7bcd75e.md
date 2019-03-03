# ConsoleLogger.IsDisabled Property 
 

Determines if logging is disabled or not.

**Namespace:**&nbsp;<a href="861c33f0-fcad-371f-04ee-a5ea89cb533b">Plexdata.LogWriter.Logging.Console.Windows</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console.Windows (in Plexdata.LogWriter.Console.Windows.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual bool IsDisabled { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True is returned if current logging level is equal to <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disabled</a>. False is returned in any other case.

#### Implements
<a href="07b8eb91-0121-d775-b64b-a778a4bde1b0">ILogger.IsDisabled</a><br />

## Remarks
This is just a convenient property to be able to easily find out if logging is possible or not.

## See Also


#### Reference
<a href="7155175c-1845-8b63-e833-e980b20efd04">ConsoleLogger Class</a><br /><a href="861c33f0-fcad-371f-04ee-a5ea89cb533b">Plexdata.LogWriter.Logging.Console.Windows Namespace</a><br />