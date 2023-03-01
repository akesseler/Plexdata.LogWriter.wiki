# IUdpClientSocket.Connect Method 
 

Connects to the socket.

**Namespace:**&nbsp;<a href="d75192b6-c26f-56df-3371-5c232a510cb7">Plexdata.LogWriter.Internals.Abstraction</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Network (in Plexdata.LogWriter.Network.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
bool Connect()
```


#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if the connection was successful and false otherwise.

## Remarks
This method connects to the socket using current settings, but only if needed.

## See Also


#### Reference
<a href="ef835e09-addb-9e9c-951c-fbb4003e395d">IUdpClientSocket Interface</a><br /><a href="d75192b6-c26f-56df-3371-5c232a510cb7">Plexdata.LogWriter.Internals.Abstraction Namespace</a><br /><a href="622a29ed-6833-5faa-e857-b28e42b7934f">INetworkInternalFactory.Create(TInterface)(Object[])</a><br /><a href="a4fbdea4-0276-641c-49bf-3ce3754ab533">IResolverFacade.GetRemoteEndPoint(String, AddressFamily, Int32)</a><br /><a href="88b30bc9-7e34-0183-2ac0-3c4ad25e9b24">IResolverFacade.GetAddressFamily(Address)</a><br /><a href="2ac3ced9-c5a1-d10c-79a4-97950643326e">ISocketFacade.Connect(IPEndPoint)</a><br />