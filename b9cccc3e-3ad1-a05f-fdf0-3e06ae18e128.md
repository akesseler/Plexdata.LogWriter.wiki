# TcpClientSocket Class
 

A class to allow physical data transmission.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;Plexdata.LogWriter.Internals.Sockets.TcpClientSocket<br />
**Namespace:**&nbsp;<a href="c815f1e2-e37b-b57d-53a0-177ccc824ffb">Plexdata.LogWriter.Internals.Sockets</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Network (in Plexdata.LogWriter.Network.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
internal class TcpClientSocket : ITcpClientSocket, 
	IDisposable
```

The TcpClientSocket type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3f257664-aa54-292e-f5ae-c702ed9e8aab">TcpClientSocket</a></td><td>
The only class constructor.</td></tr></table>&nbsp;
<a href="#tcpclientsocket-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="cade8591-fbbb-0359-6842-7b45aa6dfa12">Close</a></td><td>
Closes the socket.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="5720fdb0-5eb6-2fca-a18e-8162d8332190">Dispose</a></td><td>
Frees all disposable instance resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="08488900-70bd-7dcc-1db6-11a56a046da3">Open</a></td><td>
Opens the socket.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="e5e7025c-70b4-d168-b680-b088806e74f9">Send</a></td><td>
Sends the payload via connected socket.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#tcpclientsocket-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private field](media/privfield.gif "Private field")</td><td><a href="d03dbb5e-af16-2bb8-531f-d0eddd57ebef">factory</a></td><td>
The internal factory to create required dependencies.</td></tr><tr><td>![Private field](media/privfield.gif "Private field")</td><td><a href="952b5596-fb1c-dbcc-c129-eb99aaab0c70">resolver</a></td><td>
An instance of the resolver facade.</td></tr><tr><td>![Private field](media/privfield.gif "Private field")</td><td><a href="5c2b28bf-5089-3911-3922-47c1aeec475b">settings</a></td><td>
An instance of the settings to use.</td></tr><tr><td>![Private field](media/privfield.gif "Private field")</td><td><a href="c11c3e0d-ee0a-6244-df2c-2d8d3e1e8ef0">socket</a></td><td>
An instance of the socket facade.</td></tr></table>&nbsp;
<a href="#tcpclientsocket-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f6c944c3-dbc7-f9c5-e185-3fef24580e6a">SafeDispose</a></td><td>
Ensures a safe object disposal.
 (Defined by <a href="e4f03f36-377f-b6a0-5ef0-59d10f68c3ef">DisposableExtension</a>.)</td></tr></table>&nbsp;
<a href="#tcpclientsocket-class">Back to Top</a>

## Remarks
This class represents the implementation of a facade of a TCP socket client.

## See Also


#### Reference
<a href="c815f1e2-e37b-b57d-53a0-177ccc824ffb">Plexdata.LogWriter.Internals.Sockets Namespace</a><br />