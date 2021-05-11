# LogLevelErrorExtension Class
 

This extension represents a set of convenience methods for an easier access of <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> logging messages.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;Plexdata.LogWriter.Extensions.LogLevelErrorExtension<br />
**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
public static class LogLevelErrorExtension
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="5e560aa8-eddd-eb72-8709-bbbd4ca7d6b3">Error(ILogger, Exception)</a></td><td>
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="4a7f5520-a629-a112-1804-b89a8f47b681">Error(ILogger, String)</a></td><td>
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="a47f0625-09e7-a44d-f4bf-dccc14739b88">Error(ILogger, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="38e9484e-38fb-cfb9-7ec8-000dc0f427eb">Error(ILogger, String, Exception)</a></td><td>
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="28c7813e-a29d-923c-f319-edd746d20faa">Error(ILogger, String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="df717849-9ecc-0117-53eb-228d56bcf671">Error(ILogger, String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="f0e7fcbf-4bc0-6cb1-dc10-b5ac27d6f523">Error(TContext)(ILogger(TContext), Exception)</a></td><td>
This method writes the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="de0673bc-bddc-a6e7-a0a6-d0a569d1fa8e">Error(TContext)(ILogger(TContext), String)</a></td><td>
This method writes the *message* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="85a4dc2a-1e25-36c3-1d55-33b709b21e36">Error(TScope)(ILogger, TScope, Exception)</a></td><td>
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="93726031-d997-99eb-3493-74315e456cdd">Error(TScope)(ILogger, TScope, String)</a></td><td>
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="270cfdbc-8331-f813-a875-48a1cd0f03e2">Error(TContext)(ILogger(TContext), Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="756dbc15-5177-1f92-4250-2cd19eb33836">Error(TContext)(ILogger(TContext), String, Exception)</a></td><td>
This method writes the *message* and the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="39900bfd-0b15-4393-064d-b35720bf7a19">Error(TContext)(ILogger(TContext), String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="1d113608-ba1d-5bbd-b2e7-69fe1b1d50c1">Error(TScope)(ILogger, TScope, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="e29dbed5-62b4-b8ef-8ca0-1dca6539a68e">Error(TScope)(ILogger, TScope, String, Exception)</a></td><td>
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="50c9a971-d361-f10e-6bfc-5724dac87ddd">Error(TScope)(ILogger, TScope, String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="cb697470-375d-f200-2d40-47750acaf66c">Error(TContext)(ILogger(TContext), String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* and the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="fab890a5-1b7f-ab84-ce40-62e5977218fb">Error(TScope)(ILogger, TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="43314494-cadb-ebf0-2ca6-b14834fd5940">Error(TContext, TScope)(ILogger(TContext), TScope, Exception)</a></td><td>
This method writes the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="a7279a04-0a00-7325-37a1-bbb5f17767bc">Error(TContext, TScope)(ILogger(TContext), TScope, String)</a></td><td>
This method writes the *message* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="e7e69ffb-7fa4-2a67-b252-304d8ff645e8">Error(TContext, TScope)(ILogger(TContext), TScope, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="04a404e6-1add-5dd4-d383-ce4e5bf5ab63">Error(TContext, TScope)(ILogger(TContext), TScope, String, Exception)</a></td><td>
This method writes the *message* and the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="950d6fb8-c69e-ec47-a359-7094b9e4c337">Error(TContext, TScope)(ILogger(TContext), TScope, String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="26eafcc2-a117-8e3a-60a2-9a0111ec193d">Error(TContext, TScope)(ILogger(TContext), TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* and the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.</td></tr></table>&nbsp;
<a href="#loglevelerrorextension-class">Back to Top</a>

## Remarks
Internally, all these methods simply call the logger's write method by providing logging level <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a>.

## Examples
Code snippet below shows a fully qualified example of how to use logger extension method <a href="4a7f5520-a629-a112-1804-b89a8f47b681">Error(ILogger, String)</a>. 
```
using Plexdata.LogWriter.Abstraction;
using Plexdata.LogWriter.Extensions;
using System;

namespace Plexdata.LogWriter.Example
{
    public class SomeClass
    {
        private readonly ILogger logger;

        public SomeClass(ILogger logger)
        {
            this.logger = logger ?? throw new ArgumentNullException(nameof(logger));
        }

        public void SomeMethod()
        {
            this.logger.Error("This is a Error logging entry.");
        }
    }
}
```


## See Also


#### Reference
<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />