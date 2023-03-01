# IConsoleLogger Interface
 

This interface represents a concretization of the general logging interface.

**Namespace:**&nbsp;<a href="6d0a4442-6eb5-7094-1757-b3a1f80fd8a8">Plexdata.LogWriter.Abstraction</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console (in Plexdata.LogWriter.Console.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
public interface IConsoleLogger : ILogger, 
	IDisposable
```

The IConsoleLogger type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="07b8eb91-0121-d775-b64b-a778a4bde1b0">IsDisabled</a></td><td>
Determines if logging is disabled or not.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="889e5828-654f-6c45-7f45-db7cacc97773">IsDisposed</a></td><td>
Determines whether this instance has been disposed.</td></tr></table>&nbsp;
<a href="#iconsolelogger-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ae8e41cf-1409-cf3e-8410-27435c4ba6f4">BeginScope(TScope)</a></td><td>
Begins a logical operation scope.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.idisposable.dispose#System_IDisposable_Dispose" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.idisposable" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ac876767-eb6a-1987-b9fa-b2054203818c">IsEnabled</a></td><td>
Determines if a particular logging level is enabled.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="7763e0b3-1473-76fe-df8f-c255cb46b1d2">Write(LogLevel, Exception)</a></td><td>
This method writes the *exception* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="741e0292-df39-8b0f-e96c-7d1f65648291">Write(LogLevel, String)</a></td><td>
This method writes the *message* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="53ec07cf-a9f7-09b2-ca76-d7ca2530c73b">Write(LogLevel, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="adcf7f01-3f3c-29bb-d202-ac8399345c7a">Write(LogLevel, String, Exception)</a></td><td>
This method writes the *message* as well as the *exception* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="321f1b56-a6bf-63e4-2962-9197bb3d1578">Write(LogLevel, String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="b0cd8a01-de29-c689-81f1-4893a42f9c65">Write(LogLevel, String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* as well as the *exception* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="5dc097c5-a399-cf56-1e95-17deaf2fe8c6">Write(TScope)(TScope, LogLevel, Exception)</a></td><td>
This method writes the *exception* for provided *scope* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4d7bb65e-fc8c-c49a-8725-f44cd9f67071">Write(TScope)(TScope, LogLevel, String)</a></td><td>
This method writes the *message* for provided *scope* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="b9f146d8-d86e-9cb6-5451-827eaecc39ae">Write(TScope)(TScope, LogLevel, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *exception* for provided *scope* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="cc1167bf-f9cc-bd8e-aaf4-1735f383f644">Write(TScope)(TScope, LogLevel, String, Exception)</a></td><td>
This method writes the *message* as well as the *exception* for provided *scope* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="5668ac99-df07-5c41-cf87-0e247cb8c371">Write(TScope)(TScope, LogLevel, String, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* for provided *scope* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2e38e53e-02d3-5afc-da79-0a4115ff8248">Write(TScope)(TScope, LogLevel, String, Exception, ValueTuple(String, Object)[])</a></td><td>
This method writes the *message* as well as the *exception* for provided *scope* into the logging target using provided logging *level*.
 (Inherited from <a href="427747d4-d259-d1b1-6339-b6ccb15b5c1b">ILogger</a>.)</td></tr></table>&nbsp;
<a href="#iconsolelogger-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b2aca981-b15e-8635-2dc7-38ccd3dedb73">Critical(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5eab8c34-0e9e-614b-6663-5b74765fc114">Critical(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7655198a-5d7d-bc35-53d5-8fe6ce338986">Critical(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5fe21758-1979-abd7-61e6-82c6ff110504">Critical(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="c5858176-2463-e820-b808-2f2c43381ba7">Critical(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ad5f15ce-e0c3-1f65-167d-8c48b715ce5e">Critical(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4b41459d-3a97-ae49-ba5e-a8bc2f278a79">Critical(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ee26862d-f2a9-4b77-d206-5842bc450188">Critical(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7de15e64-6e04-b300-384e-fae68f9ac178">Critical(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="68a73503-f317-9703-3e39-0df3a2e32b12">Critical(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="1faf32bb-fc10-feb9-1614-71e6df62daf6">Critical(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="0a3f712d-939f-fbd7-ddde-34d46e30893d">Critical(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="b61f2d9e-1f00-ac3c-8835-09b1c5501822">LogLevelCriticalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7ffbd40f-f66d-3471-0eba-b2b7b5a25f0a">Debug(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="8189f07e-3a66-af59-9620-7c66b538e232">Debug(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4a3df3fd-8cb6-a941-69a7-ffffa6efb7fb">Debug(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5b3dc55b-bc01-2f30-0722-076c45a8f03c">Debug(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5349ea3c-ad79-501d-d6ee-21790fa7cb13">Debug(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7e18ea7e-51e4-c2e1-a0b4-413a536997bc">Debug(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="d5ff6964-b273-a1d9-0e30-f126d13ae962">Debug(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="6917a9fb-f970-3040-6e89-2abbed12df3e">Debug(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="83bb3ac5-d980-9efb-7c3f-138bae253f70">Debug(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="c3611db5-8e58-bf8e-1e4e-863c9989c81c">Debug(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="770f1ff1-26ff-372a-7d51-cb411571255b">Debug(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="c7ee59e2-30bc-5e77-6f24-4f1557e516d7">Debug(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="ea3f530c-6448-4194-d064-c84a54f18631">LogLevelDebugExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e0fc258d-dd40-2bfa-56a0-0c6ecf87782c">Disaster(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f6aef3bd-8f2a-1133-69be-cfd61971bed0">Disaster(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="96909afe-fdbb-a84f-4d9d-f8ee6c2660f6">Disaster(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="6a085ba3-c899-7646-16d2-dcd2aa43f91c">Disaster(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f7c59657-791c-8ee1-4032-5a3be2abd4ee">Disaster(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="63dff910-aff3-82cb-4bbd-7588aab42886">Disaster(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="33df6a54-b4d1-52b9-3409-505d8972ec3f">Disaster(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5576a958-e849-ca77-9a59-5eb4afe1f391">Disaster(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="2d3b154d-c396-9d8f-e4a6-e64c7ee44522">Disaster(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="cfc1764f-3794-4112-f2fa-71685551a823">Disaster(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="423596c3-0971-fa74-1468-f73176ea0c92">Disaster(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7bf73299-8ab8-4b4a-9d05-d99d570fa002">Disaster(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Disaster</a> as logging level.
 (Defined by <a href="0cc38bd7-0b6a-0ace-ffc5-19c06d69a460">LogLevelDisasterExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4a7f5520-a629-a112-1804-b89a8f47b681">Error(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5e560aa8-eddd-eb72-8709-bbbd4ca7d6b3">Error(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="28c7813e-a29d-923c-f319-edd746d20faa">Error(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a47f0625-09e7-a44d-f4bf-dccc14739b88">Error(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="38e9484e-38fb-cfb9-7ec8-000dc0f427eb">Error(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="df717849-9ecc-0117-53eb-228d56bcf671">Error(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="93726031-d997-99eb-3493-74315e456cdd">Error(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="85a4dc2a-1e25-36c3-1d55-33b709b21e36">Error(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="50c9a971-d361-f10e-6bfc-5724dac87ddd">Error(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="1d113608-ba1d-5bbd-b2e7-69fe1b1d50c1">Error(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e29dbed5-62b4-b8ef-8ca0-1dca6539a68e">Error(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="fab890a5-1b7f-ab84-ce40-62e5977218fb">Error(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a4a162a8-63b1-ee1c-fbb2-dcfed74dedbc">LogLevelErrorExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b5693be4-7786-dd09-c966-a35cd71c26c9">Fatal(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e4614872-7d46-0d05-4800-a3fde5b97baa">Fatal(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="067ea75f-ac71-91be-c9f6-c98f465efc5a">Fatal(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e6290b62-456b-e5c8-3c2c-a8faf6d246fc">Fatal(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="cadbcdd3-5a2e-ee54-3dfd-a0fb7d3586db">Fatal(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="897c2ca9-9b6d-f33f-7568-d4543ec4ca4b">Fatal(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b60ff87f-9caa-8d25-f577-ba90de09e299">Fatal(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a3ea06dd-92f4-eaa5-947f-84b939a8f722">Fatal(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4814a4ef-0e3d-a863-a5c8-9aac01f25730">Fatal(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="6855f524-49a9-42e7-5423-f4717ef2347f">Fatal(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="edb97b4e-718b-1cf3-70a3-f4e77e8a0a5d">Fatal(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="81d443fc-b27a-8c4f-9d40-74d3046c38c3">Fatal(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="83f8003a-f3c2-07e1-4804-2a063cac1417">LogLevelFatalExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="dd7f9921-3699-6153-456a-0c7a58cde67b">Message(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e188d3b4-a852-93aa-0b99-3c0c7dc0de6a">Message(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b55d8345-89a7-c39f-a166-9514d9fb2c62">Message(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="502c4aa2-559d-4f5a-a100-5c2dd39fe275">Message(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a3712731-3369-c200-5358-21afd03b3270">Message(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f462efba-2062-6c15-0f97-91e93e767225">Message(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="9b5d52e6-775f-90ed-54ee-a05597826c07">Message(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="8de1ce0f-3540-f024-5c8b-7f7468a2e3ba">Message(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7860a7b1-7640-fdb0-8b01-f7d21a3042ad">Message(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4c0b7fb1-b029-83e8-1fbc-44323527ba7e">Message(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="d367d5ef-87dc-de6d-9ce3-8102653023e6">Message(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="325381a6-bc36-08ac-cc1c-4c68ceeb1916">Message(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="0b96cc2e-abf9-9fdb-0c39-2f4dba079b7d">LogLevelMessageExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f6c944c3-dbc7-f9c5-e185-3fef24580e6a">SafeDispose</a></td><td>
Ensures a safe object disposal.
 (Defined by <a href="e4f03f36-377f-b6a0-5ef0-59d10f68c3ef">DisposableExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e8313f76-a205-87ff-2aad-42d85340ad35">Trace(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="60114071-fa4b-e4cd-e051-ed13d5d54640">Trace(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="017d09b5-272b-7d2f-09ab-7fd8f0d80bc4">Trace(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="3f336a02-4c2d-af7e-d586-21ddbd0894a7">Trace(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="020e7bd4-995e-ec7e-0fcf-ab876420c0fa">Trace(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4fc7445d-b258-d2b7-06a7-d5c05a01fae4">Trace(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f9a44120-0774-fb5e-89cf-c9ba58ee6e84">Trace(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="6ac047be-f42d-1c6e-bfc2-063fc7bed9a1">Trace(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="3252878a-bea6-6a85-b8bc-266a887ca2ab">Trace(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="2a121bdb-234d-cf00-8212-cef48de24ca5">Trace(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a76117f4-d5b2-6a21-a7b9-1f0f3b49d55a">Trace(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="30e7064b-8e21-129c-ced2-f4ab76a0f0ae">Trace(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="83aa3c46-94d5-b9c5-320f-4745aa71d62e">LogLevelTraceExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="24f4c822-9530-2a2d-bca3-2ac6472739b3">Verbose(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="9fdd7cae-32eb-8dfc-e484-ff6a93547404">Verbose(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="23821cdb-9340-556d-8511-4322d0245b32">Verbose(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5503659d-bb0b-0986-edfc-9e9614554038">Verbose(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="fa65261d-5d0b-a378-79b1-44aabce07fb5">Verbose(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="8ec28893-67ad-57e0-616c-d3b2049a3401">Verbose(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="96822437-82cb-7228-d37e-18e76550ded0">Verbose(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="cd55e1b0-3830-3475-bc2d-add99b1c226e">Verbose(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7858a67e-c99d-8ca7-4111-f1e2857f65f5">Verbose(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="403c649c-a749-8012-c91a-d645f29e5ec8">Verbose(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="25ef6b0a-6de6-b5bb-7a2b-8d88c17d67d1">Verbose(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="93b26454-5a87-c49f-f6a0-05d7751b4b6a">Verbose(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="59784664-1c19-2984-7a80-95b429d76530">LogLevelVerboseExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="3e118081-3a3d-8b2f-6ff2-4f486048a7ec">Warning(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="06aac4ab-3544-1a62-73e7-078c3b407dad">Warning(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="523cee35-420d-7ee5-9094-7eca56db07df">Warning(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e963e1af-e980-64c1-7b7c-c4950eca01ae">Warning(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="62a8eb85-9642-ebac-ce66-ad15f9125c51">Warning(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="cee2052f-0e11-bb94-5559-b00930ef688d">Warning(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="abea9150-66e7-73bf-c58a-f037a6782152">Warning(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f8361e79-5f4c-eeee-75d9-7662732e3959">Warning(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ed9a4f02-4137-46a1-2f73-c6b53c402e77">Warning(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="93fe0104-e896-7f35-4c1c-838a272be5aa">Warning(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="818528a8-27cd-313f-ca79-d58dda653ab5">Warning(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="aecad114-f753-ac39-0dc4-b0f395e88205">Warning(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="fd2d4be8-0867-a83f-4307-ef16711881de">LogLevelWarningExtension</a>.)</td></tr></table>&nbsp;
<a href="#iconsolelogger-interface">Back to Top</a>

## Remarks

The interface is derived from interface ILogger and is used especially for console logging.

<b>Attention</b>: The implementation of this interface can only be used on Windows systems!


## See Also


#### Reference
<a href="6d0a4442-6eb5-7094-1757-b3a1f80fd8a8">Plexdata.LogWriter.Abstraction Namespace</a><br />