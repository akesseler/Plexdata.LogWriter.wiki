# INetworkLoggerSettings.Termination Property 
 

Enables or disables the usage of zero termination.

**Namespace:**&nbsp;<a href="6d0a4442-6eb5-7094-1757-b3a1f80fd8a8">Plexdata.LogWriter.Abstraction</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Network (in Plexdata.LogWriter.Network.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
bool Termination { get; set; }
```


#### Property Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True to enable zero termination and false to disable it. Default is false.

## Remarks

This property allows to enable or to disable the usage of a zero termination for messages sent to remote host. The zero termination is only append if it hasn't been appended yet.

According to the specification "GELF VIA TCP" please note: "GELF TCP does not support compression due to the use of the null byte (`\0`) as frame delimiter."

Attention, any client connection is closed automatically if this property is set to `false` OR a message does not already end with a zero termination! Otherwise the client connection is kept open.

Keep in mind, this property is used only together with protocol type TCP.


## See Also


#### Reference
<a href="73d14923-bee4-2bb0-5e9a-01f236f17130">INetworkLoggerSettings Interface</a><br /><a href="6d0a4442-6eb5-7094-1757-b3a1f80fd8a8">Plexdata.LogWriter.Abstraction Namespace</a><br /><a href="b5646726-0b1c-0408-cbec-67bda959e4fb">INetworkLoggerSettings.Protocol</a><br />