# ConsoleLogger.Write(*TScope*) Method (*TScope*, LogLevel, String, Exception)
 

This method writes the *message* as well as the *exception* for provided *scope* into the logging target using provided logging *level*.

**Namespace:**&nbsp;<a href="861c33f0-fcad-371f-04ee-a5ea89cb533b">Plexdata.LogWriter.Logging.Console.Windows</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console.Windows (in Plexdata.LogWriter.Console.Windows.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Write<TScope>(
	TScope scope,
	LogLevel level,
	string message,
	Exception exception
)

```


#### Parameters
&nbsp;<dl><dt>scope</dt><dd>Type: *TScope*<br />The instance of the type to get the logging scope from.</dd><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to be used to tag the written logging data.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to be written.</dd><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception to be written.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TScope</dt><dd>The type to get the logging scope from.</dd></dl>

#### Implements
<a href="cc1167bf-f9cc-bd8e-aaf4-1735f383f644">ILogger.Write(TScope)(TScope, LogLevel, String, Exception)</a><br />

## Remarks

This method performs the actual writing of logging data into the logging target using a particular logging level. Be aware, nothing will happen if *message* is `null`, `empty` or consists only of white spaces and if *exception* is `null`.

On the other hand, if the *message* is invalid but the *exception* is valid then the message text is taken from the exception instead.

The logging scope is intended to be more than just the type name. If type of parameter *scope* is for example a string then this string is used. If type of parameter *scope* is for example of type <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> then the referenced member's <a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> is taken instead. In all other cases the scope text is either taken from the type's <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> or it is just the <a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> of type *TScope*. The usage of full or short name is determined from current settings.


## See Also


#### Reference
<a href="7155175c-1845-8b63-e833-e980b20efd04">ConsoleLogger Class</a><br /><a href="570c9038-a0f4-43f1-557c-1c430b09da3a">Write Overload</a><br /><a href="861c33f0-fcad-371f-04ee-a5ea89cb533b">Plexdata.LogWriter.Logging.Console.Windows Namespace</a><br />