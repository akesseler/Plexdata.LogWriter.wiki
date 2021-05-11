# LogLevelMessageExtension Class
 

This extension represents a set of convenience methods for an easier access of <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> logging messages.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;Plexdata.LogWriter.Extensions.LogLevelMessageExtension<br />
**Namespace:**&nbsp;<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.6.1

## Syntax

**C#**<br />
``` C#
public static class LogLevelMessageExtension
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="e188d3b4-a852-93aa-0b99-3c0c7dc0de6a">Message(ILogger, Exception)</a></td><td>
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="dd7f9921-3699-6153-456a-0c7a58cde67b">Message(ILogger, String)</a></td><td>
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="502c4aa2-559d-4f5a-a100-5c2dd39fe275">Message(ILogger, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="a3712731-3369-c200-5358-21afd03b3270">Message(ILogger, String, Exception)</a></td><td>
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="b55d8345-89a7-c39f-a166-9514d9fb2c62">Message(ILogger, String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="f462efba-2062-6c15-0f97-91e93e767225">Message(ILogger, String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="b4344d05-41a6-1088-70fa-d1bdb9b59e7a">Message(TContext)(ILogger(TContext), Exception)</a></td><td>
This method writes the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="405a0ff6-5afa-dbdd-b66f-58d19fb65ab9">Message(TContext)(ILogger(TContext), String)</a></td><td>
This method writes the *message* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="8de1ce0f-3540-f024-5c8b-7f7468a2e3ba">Message(TScope)(ILogger, TScope, Exception)</a></td><td>
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="9b5d52e6-775f-90ed-54ee-a05597826c07">Message(TScope)(ILogger, TScope, String)</a></td><td>
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="b6e419df-e489-bd6b-5233-8ab5a8051e79">Message(TContext)(ILogger(TContext), Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="119b443c-0843-0cb0-5df9-ff637cf7db6c">Message(TContext)(ILogger(TContext), String, Exception)</a></td><td>
This method writes the *message* and the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="2c28b9d2-64bc-f182-1073-b1ebd7c56047">Message(TContext)(ILogger(TContext), String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="4c0b7fb1-b029-83e8-1fbc-44323527ba7e">Message(TScope)(ILogger, TScope, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="d367d5ef-87dc-de6d-9ce3-8102653023e6">Message(TScope)(ILogger, TScope, String, Exception)</a></td><td>
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="7860a7b1-7640-fdb0-8b01-f7d21a3042ad">Message(TScope)(ILogger, TScope, String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="2e5c4a7f-3d5d-eeb3-be9e-dd620cbcdd40">Message(TContext)(ILogger(TContext), String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* and the *exception* for current *TContext* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="325381a6-bc36-08ac-cc1c-4c68ceeb1916">Message(TScope)(ILogger, TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="a9634b09-46a9-5556-b243-d37a6c53bf99">Message(TContext, TScope)(ILogger(TContext), TScope, Exception)</a></td><td>
This method writes the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="28c7f51c-b66a-fecf-e963-55f61e87c86a">Message(TContext, TScope)(ILogger(TContext), TScope, String)</a></td><td>
This method writes the *message* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="6cd1745d-aa25-57b7-5f84-4152da6b5091">Message(TContext, TScope)(ILogger(TContext), TScope, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="de268f0d-0c41-bbe3-63f8-d1df2d9ba144">Message(TContext, TScope)(ILogger(TContext), TScope, String, Exception)</a></td><td>
This method writes the *message* and the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="5e34c0dd-4ced-355d-63a6-265168dff62b">Message(TContext, TScope)(ILogger(TContext), TScope, String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="264cc24e-6990-b306-af91-488129044f6c">Message(TContext, TScope)(ILogger(TContext), TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* and the *exception* for current *TContext* taking provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.</td></tr></table>&nbsp;
<a href="#loglevelmessageextension-class">Back to Top</a>

## Remarks
Internally, all these methods simply call the logger's write method by providing logging level <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a>.

## Examples
Code snippet below shows a fully qualified example of how to use logger extension method <a href="dd7f9921-3699-6153-456a-0c7a58cde67b">Message(ILogger, String)</a>. 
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
            this.logger.Message("This is a Message logging entry.");
        }
    }
}
```


## See Also


#### Reference
<a href="9506c26e-9287-d307-5577-e85cd66419b6">Plexdata.LogWriter.Extensions Namespace</a><br />