# SystemConsoleWrapper.GetWindowTitle Method 
 

The method gets the title of current console window.

**Namespace:**&nbsp;<a href="39df4ab0-21ae-db74-1939-9e44c2dfd8df">Plexdata.LogWriter.Internals.Native.Windows</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console.Windows (in Plexdata.LogWriter.Console.Windows.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
private string GetWindowTitle()
```


#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The title of the console window or an empty string if no title is applied.

## Remarks
Determine current console window title takes place by calling the corresponding Win32 native function.

## See Also


#### Reference
<a href="c7646a55-6142-0d6a-9e37-cb86c5ffd02a">SystemConsoleWrapper Class</a><br /><a href="39df4ab0-21ae-db74-1939-9e44c2dfd8df">Plexdata.LogWriter.Internals.Native.Windows Namespace</a><br /><a href="277f6c31-bd63-9443-d676-a6b3028302c1">SystemConsoleWrapper.WindowTitle</a><br /><a href="46073268-698b-4bc6-821b-282c800ef2b5">SystemConsoleWrapper.SetWindowTitle(String)</a><br />