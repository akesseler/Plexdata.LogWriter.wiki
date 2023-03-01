# LogLevelDisplayExtension.RestoreDisplayText Method 
 

Restores the default display text for the provided logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public static void RestoreDisplayText(
	this LogLevel level
)
```


#### Parameters
&nbsp;<dl><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to restore the default display text for.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">LogLevel</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.componentmodel.invalidenumargumentexception" target="_blank">InvalidEnumArgumentException</a></td><td>This exception is thrown as soon as provided *level* is not defined inside the internal registration.</td></tr></table>

## Remarks
The default display text is nothing else but the name of the enumeration value in upper cases.

## See Also


#### Reference
<a href="f4498149-34f0-cc5c-d412-b0f39b3bb8ed">LogLevelDisplayExtension Class</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br /><a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br /><a href="9fca9959-9908-7850-ff32-83da3eb310ae">LogLevelDisplayExtension.ThrowIfInvalid(LogLevel)</a><br />