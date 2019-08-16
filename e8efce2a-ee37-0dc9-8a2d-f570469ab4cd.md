# StreamLogger(*TContext*).Write(*TScope*) Method (*TScope*, LogLevel, Exception)
 

This method writes the *exception* for provided *scope* into the logging target using provided logging *level*.

**Namespace:**&nbsp;<a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Stream (in Plexdata.LogWriter.Stream.dll) Version: 1.0.4.2

## Syntax

**C#**<br />
``` C#
public void Write<TScope>(
	TScope scope,
	LogLevel level,
	Exception exception
)

```


#### Parameters
&nbsp;<dl><dt>scope</dt><dd>Type: *TScope*<br />The instance of the type to get the logging scope from.</dd><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to be used to tag the written logging data.</dd><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception to be written.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TScope</dt><dd>The type to get the logging scope from.</dd></dl>

#### Implements
<a href="5dc097c5-a399-cf56-1e95-17deaf2fe8c6">ILogger.Write(TScope)(TScope, LogLevel, Exception)</a><br />

## Remarks

This method performs the actual writing of logging data into the logging target using a particular logging level. Be aware, nothing will happen if *exception* is `null`.

The logging scope is intended to be more than just the type name. If type of parameter *scope* is for example a string then this string is used. If type of parameter *scope* is for example of type <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> then the referenced member's <a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> is taken instead. In all other cases the scope text is either taken from the type's <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> or it is just the <a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> of type *TScope*. The usage of full or short name is determined from current settings.


## See Also


#### Reference
<a href="8e3830c4-61da-1615-44c8-7b2799b291ff">StreamLogger(TContext) Class</a><br /><a href="fd1b9722-1131-f4b2-2b1f-1db4642ea663">Write Overload</a><br /><a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging Namespace</a><br />