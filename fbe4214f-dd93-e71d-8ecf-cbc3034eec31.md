# CompositeLoggerExtension.AddConsoleLogger Method (ICompositeLogger)
 

Adds a new console logger with default settings.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Composite (in Plexdata.LogWriter.Composite.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public static ICompositeLogger AddConsoleLogger(
	this ICompositeLogger parent
)
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="3ac047b3-2561-ec24-8e50-dee4bacab502">Plexdata.LogWriter.Abstraction.ICompositeLogger</a><br />The composite logger to add the stantard console logger to.</dd></dl>

#### Return Value
Type: <a href="3ac047b3-2561-ec24-8e50-dee4bacab502">ICompositeLogger</a><br />The provided composite logger.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="3ac047b3-2561-ec24-8e50-dee4bacab502">ICompositeLogger</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks
This method adds a new console logger using default console logger settings.

## See Also


#### Reference
<a href="74ffe212-766d-4b2e-9e08-a03467ed6106">CompositeLoggerExtension Class</a><br /><a href="6cfd70d5-1a67-803d-a53d-5d87ae5df638">AddConsoleLogger Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />