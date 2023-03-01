# LogLevelFatalExtension.Fatal(*TContext*, *TScope*) Method (ILogger(*TContext*), *TScope*, String, Exception, ValueTuple(String, Object)[])
 

This method writes the *message* and the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public static void Fatal<TContext, TScope>(
	this ILogger<TContext> logger,
	TScope scope,
	string message,
	Exception exception,
	params (string , Object )[] details
)

```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">Plexdata.LogWriter.Abstraction.ILogger</a>(*TContext*)<br />The logger used to write the message.</dd><dt>scope</dt><dd>Type: *TScope*<br />The logging scope instance to be used.</dd><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The message to be written.</dd><dt>exception</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">System.Exception</a><br />The exception to be written.</dd><dt>details</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.valuetuple-2" target="_blank">System.ValueTuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>, <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>)[]<br />An optional list of label-value-pair combinations containing additional information.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TContext</dt><dd>The type to get the logging context from. Such a context might be a class and shall help to find out the source that causes a particular logging message.</dd><dt>TScope</dt><dd>The type or a <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> that represents the logging scope.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="014b12aa-484b-6db0-b38e-eb9d09e74cc2">ILogger</a>(*TContext*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks

The logging context is intended to be some kind of message grouping. Against this background, the context can be used to identify the source (for example a class) of a logging message. In combination with the message scope it would become possible to uniquely identify the caller of a logging message.

The logging scope is intended to be more than just the type name.
&nbsp;<ul><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a> then this string is used.</li><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> then the guid's string representation is taken by calling <a href="https://docs.microsoft.com/dotnet/api/system.guid.tostring#System_Guid_ToString" target="_blank">ToString()</a>. Using a <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> as scope type can be seen as some kind of <em>correlation ID</em>, especially if this <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> is the same for multiple calls.</li><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo" target="_blank">MemberInfo</a> then the referenced member's <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo.name#System_Reflection_MemberInfo_Name" target="_blank">Name</a> is taken instead.</li><li>In all other cases the scope text is either taken from the type's <a href="https://docs.microsoft.com/dotnet/api/system.type.fullname#System_Type_FullName" target="_blank">FullName</a> or it is just the <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo.name#System_Reflection_MemberInfo_Name" target="_blank">Name</a> of type *TScope*. The usage of full or short name is determined from current settings.</li></ul>&nbsp;
Be aware, nothing will happen if *logger* is `null` or if *message* is `null`, <em>empty</em> or consists only of <em>whitespaces</em> or if *exception* is `null`. In case of the *message* is invalid but the *exception* is valid, the message text is taken from the exception instead.


## See Also


#### Reference
<a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension Class</a><br /><a href="3dca1c58-c0ac-945f-c026-5b3d9977a155">Fatal Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />