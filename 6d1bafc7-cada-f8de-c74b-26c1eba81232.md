# ConsoleLoggerBase.Dispose Method (Boolean)
 

This method actually does the object disposal.

**Namespace:**&nbsp;<a href="9ec4839e-e9d8-5437-0d4d-cda7a28a080e">Plexdata.LogWriter.Logging.Console</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console (in Plexdata.LogWriter.Console.dll) Version: 1.0.0.3

## Syntax

**C#**<br />
``` C#
protected virtual void Dispose(
	bool disposing
)
```


#### Parameters
&nbsp;<dl><dt>disposing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True to dispose all managed resources and false to dispose only unmanaged resources.</dd></dl>

## Remarks
This method detaches from console logger facade and marks this object as disposed.

## See Also


#### Reference
<a href="7b0fd6ec-7848-49bc-cd81-73ce999c3bc7">ConsoleLoggerBase Class</a><br /><a href="25b0b770-201c-12bf-5dbf-6ada298df97c">Dispose Overload</a><br /><a href="9ec4839e-e9d8-5437-0d4d-cda7a28a080e">Plexdata.LogWriter.Logging.Console Namespace</a><br />