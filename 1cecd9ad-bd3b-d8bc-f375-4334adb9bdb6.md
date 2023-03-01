# ConsoleLoggerFacade.Attach Method 
 

This method safely attaches the console window.

**Namespace:**&nbsp;<a href="cd68d8b4-779d-5a35-ccf0-fee73aa9e401">Plexdata.LogWriter.Facades.Windows</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console.Windows (in Plexdata.LogWriter.Console.Windows.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public void Attach()
```


#### Implements
<a href="93cd0c7e-56d2-c688-bd19-7dd12265b80e">IConsoleLoggerFacade.Attach()</a><br />

## Remarks
Safely attaching actually means that a console window is created only if necessary. For example a console application already owns a console window. In such a case nothing is gonna happen.

## See Also


#### Reference
<a href="be1e077c-4f05-df5e-12ed-c47208af4016">ConsoleLoggerFacade Class</a><br /><a href="cd68d8b4-779d-5a35-ccf0-fee73aa9e401">Plexdata.LogWriter.Facades.Windows Namespace</a><br />