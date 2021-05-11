# FormatterBase.ToLabel Method 
 

This method converts a label into its output representation.

**Namespace:**&nbsp;<a href="e086ffbc-0a96-dd57-b91a-001de3abd67d">Plexdata.LogWriter.Internals.Formatters</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
protected abstract string ToLabel(
	string label
)
```


#### Parameters
&nbsp;<dl><dt>label</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The label to be converted.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The converted label.

## Remarks
In derived classes this method converts the parameter *label* into the output representation according to specific needs.

## See Also


#### Reference
<a href="cfcc895b-dca0-a027-5ad8-5c820254bceb">FormatterBase Class</a><br /><a href="e086ffbc-0a96-dd57-b91a-001de3abd67d">Plexdata.LogWriter.Internals.Formatters Namespace</a><br />