# PersistentLogger.Write(*TScope*) Method (*TScope*, LogLevel, String, ValueTuple(String, Object)[])
 

This method writes the *message* for provided *scope* into the logging target using provided logging *level*.

**Namespace:**&nbsp;<a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Persistent (in Plexdata.LogWriter.Persistent.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
public void Write<TScope>(
	TScope scope,
	LogLevel level,
	string message,
	params (string , Object )[] details
)

```


#### Parameters
&nbsp;<dl><dt>scope</dt><dd>Type: *TScope*<br />The instance of the type to get the logging scope from.</dd><dt>level</dt><dd>Type: <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Plexdata.LogWriter.Definitions.LogLevel</a><br />The logging level to be used to tag the written logging data.</dd><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The message to be written.</dd><dt>details</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.valuetuple-2" target="_blank">System.ValueTuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>, <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>)[]<br />An optional list of label-value-pair combinations containing additional information.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TScope</dt><dd>The type to get the logging scope from.</dd></dl>

#### Implements
<a href="5668ac99-df07-5c41-cf87-0e247cb8c371">ILogger.Write(TScope)(TScope, LogLevel, String, ValueTuple(String, Object)[])</a><br />

## Remarks

This method performs the actual writing of logging data into the logging target using a particular logging level. Be aware, nothing will happen if *message* is `null`, <em>empty</em> or consists only of <em>whitespaces</em>.

The logging scope is intended to be more than just the type name.
&nbsp;<ul><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a> then this string is used.</li><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> then the guid's string representation is taken by calling <a href="https://docs.microsoft.com/dotnet/api/system.guid.tostring#System_Guid_ToString" target="_blank">ToString()</a>. Using a <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> as scope type can be seen as some kind of <em>correlation ID</em>, especially if this <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> is the same for multiple calls.</li><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo" target="_blank">MemberInfo</a> then the referenced member's <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo.name#System_Reflection_MemberInfo_Name" target="_blank">Name</a> is taken instead.</li><li>In all other cases the scope text is either taken from the type's <a href="https://docs.microsoft.com/dotnet/api/system.type.fullname#System_Type_FullName" target="_blank">FullName</a> or it is just the <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo.name#System_Reflection_MemberInfo_Name" target="_blank">Name</a> of type *TScope*. The usage of full or short name is determined from current settings.</li></ul>

## See Also


#### Reference
<a href="fd9c7bf3-1d79-9099-af1d-b0399df76ef4">PersistentLogger Class</a><br /><a href="bc2ed83e-8f33-faff-e7e5-2e0c87215899">Write Overload</a><br /><a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging Namespace</a><br />