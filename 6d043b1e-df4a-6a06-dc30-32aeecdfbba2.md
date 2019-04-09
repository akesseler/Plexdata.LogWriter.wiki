# ConsoleLogger(*TContext*).Write(*TScope*) Method (*TScope*, LogLevel, String)
 

This method writes the *message* for provided *scope* into the logging target using provided logging *level*.

**Namespace:**&nbsp;<a href="0d2b80b4-bfe6-b931-50b3-3ae9ee61ae2b">Plexdata.LogWriter.Logging.Standard</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console.Standard (in Plexdata.LogWriter.Console.Standard.dll) Version: 1.0.1.2

## Syntax

**C#**<br />
``` C#
public void Write<TScope>(
	TScope scope,
	LogLevel level,
	string message
)

```


#### Parameters
&nbsp;<dl><dt>scope</dt><dd>Type: *TScope*<br />The instance of the type to get the logging scope from.</dd><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to be used to tag the written logging data.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to be written.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TScope</dt><dd>The type to get the logging scope from.</dd></dl>

#### Implements
<a href="4d7bb65e-fc8c-c49a-8725-f44cd9f67071">ILogger.Write(TScope)(TScope, LogLevel, String)</a><br />

## Remarks

This method performs the actual writing of logging data into the logging target using a particular logging level. Be aware, nothing will happen if *message* is `null`, `empty` or consists only of white spaces.

The logging scope is intended to be more than just the type name. If type of parameter *scope* is for example a string then this string is used. If type of parameter *scope* is for example of type <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> then the referenced member's <a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> is taken instead. In all other cases the scope text is either taken from the type's <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> or it is just the <a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> of type *TScope*. The usage of full or short name is determined from current settings.


## See Also


#### Reference
<a href="9f57766a-eed2-c101-de44-dd2f23e7f836">ConsoleLogger(TContext) Class</a><br /><a href="2398eca0-1449-04d7-4c7e-5ee01ecc23a5">Write Overload</a><br /><a href="0d2b80b4-bfe6-b931-50b3-3ae9ee61ae2b">Plexdata.LogWriter.Logging.Standard Namespace</a><br />