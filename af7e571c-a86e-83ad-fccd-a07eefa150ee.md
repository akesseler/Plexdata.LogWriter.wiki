# StreamLogger(*TContext*).Write(*TScope*) Method (*TScope*, LogLevel, String, Exception)
 

This method writes the *message* as well as the *exception* for provided *scope* into the logging target using provided logging *level*.

**Namespace:**&nbsp;<a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Stream (in Plexdata.LogWriter.Stream.dll) Version: 1.0.6.1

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
&nbsp;<dl><dt>scope</dt><dd>Type: *TScope*<br />The instance of the type to get the logging scope from.</dd><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to be used to tag the written logging data.</dd><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The message to be written.</dd><dt>exception</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">System.Exception</a><br />The exception to be written.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TScope</dt><dd>The type to get the logging scope from.</dd></dl>

#### Implements
<a href="cc1167bf-f9cc-bd8e-aaf4-1735f383f644">ILogger.Write(TScope)(TScope, LogLevel, String, Exception)</a><br />

## Remarks

This method performs the actual writing of logging data into the logging target using a particular logging level. Be aware, nothing will happen if *message* is `null`, <em>empty</em> or consists only of <em>whitespaces</em> and if *exception* is `null`.

On the other hand, if the *message* is invalid but the *exception* is valid then the message text is taken from the exception instead.

The logging scope is intended to be more than just the type name.
&nbsp;<ul><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a> then this string is used.</li><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> then the guid's string representation is taken by calling <a href="https://docs.microsoft.com/dotnet/api/system.guid.tostring#System_Guid_ToString" target="_blank">ToString()</a>. Using a <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> as scope type can be seen as some kind of <em>correlation ID</em>, especially if this <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> is the same for multiple calls.</li><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo" target="_blank">MemberInfo</a> then the referenced member's <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo.name#System_Reflection_MemberInfo_Name" target="_blank">Name</a> is taken instead.</li><li>In all other cases the scope text is either taken from the type's <a href="https://docs.microsoft.com/dotnet/api/system.type.fullname#System_Type_FullName" target="_blank">FullName</a> or it is just the <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo.name#System_Reflection_MemberInfo_Name" target="_blank">Name</a> of type *TScope*. The usage of full or short name is determined from current settings.</li></ul>

## See Also


#### Reference
<a href="8e3830c4-61da-1615-44c8-7b2799b291ff">StreamLogger(TContext) Class</a><br /><a href="fd1b9722-1131-f4b2-2b1f-1db4642ea663">Write Overload</a><br /><a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging Namespace</a><br />