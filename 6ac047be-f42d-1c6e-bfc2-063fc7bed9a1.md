# LogLevelTraceExtension.Trace(*TScope*) Method (ILogger, *TScope*, Exception)
 

This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.

**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
public static void Trace<TScope>(
	this ILogger logger,
	TScope scope,
	Exception exception
)

```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">Plexdata.LogWriter.Abstraction.ILogger</a><br />The logger used to write the message.</dd><dt>scope</dt><dd>Type: *TScope*<br />The logging scope instance to be used.</dd><dt>exception</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">System.Exception</a><br />The exception to be written.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TScope</dt><dd>The type or a <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> that represents the logging scope.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks

The logging scope is intended to be more than just the type name.
&nbsp;<ul><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a> then this string is used.</li><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> then the guid's string representation is taken by calling <a href="https://docs.microsoft.com/dotnet/api/system.guid.tostring#System_Guid_ToString" target="_blank">ToString()</a>. Using a <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> as scope type can be seen as some kind of <em>correlation ID</em>, especially if this <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">Guid</a> is the same for multiple calls.</li><li>If parameter *scope* is for example of type <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo" target="_blank">MemberInfo</a> then the referenced member's <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo.name#System_Reflection_MemberInfo_Name" target="_blank">Name</a> is taken instead.</li><li>In all other cases the scope text is either taken from the type's <a href="https://docs.microsoft.com/dotnet/api/system.type.fullname#System_Type_FullName" target="_blank">FullName</a> or it is just the <a href="https://docs.microsoft.com/dotnet/api/system.reflection.memberinfo.name#System_Reflection_MemberInfo_Name" target="_blank">Name</a> of type *TScope*. The usage of full or short name is determined from current settings.</li></ul>&nbsp;
Be aware, nothing will happen if *logger* is `null` or if *exception* is `null`.


## See Also


#### Reference
<a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension Class</a><br /><a href="c9eec9fa-d5de-db7d-4f62-7deadaa21c6c">Trace Overload</a><br /><a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />