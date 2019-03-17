# IConsoleLogger Interface
 

This interface represents a concretization of the general logging interface.

**Namespace:**&nbsp;<a href="6d0a4442-6eb5-7094-1757-b3a1f80fd8a8">Plexdata.LogWriter.Abstraction</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console (in Plexdata.LogWriter.Console.dll) Version: 1.0.0.3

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
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ac876767-eb6a-1987-b9fa-b2054203818c">IsEnabled</a></td><td>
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
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ae4295cc-0ed3-4dff-833d-1596b6b5f00a">Critical(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="1f408f67-4f23-00d0-dade-f27bd1584a05">Critical(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5bfb575d-9b3b-7f38-5988-5709e227dc7f">Critical(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4ab4dd39-b0ae-716b-25fd-f36297efbfb5">Critical(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b5473fc7-9d72-e19d-2d95-7248c04ea4a8">Critical(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="fce6c3bf-e171-8e6f-fc2c-370a4c8906b5">Critical(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="8f6dfa2b-d780-4ff0-9336-3a7ab42b8e33">Critical(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7ef75e3f-c8fe-9f20-e9ff-5a1d92b5b949">Critical(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ff65dd3a-1190-86e6-3387-ca4e2b57c4f7">Critical(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b9d7e84a-4a50-63aa-5725-bc39db5bd7e4">Critical(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a64f05e2-2c67-b788-6a22-5335f444e106">Critical(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="04c0d9a1-731b-2b5f-c09e-9ced33113ab0">Critical(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Critical</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="9e9cfeb0-f322-4fec-a0fe-d7c483ea9c2c">Debug(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="703335f7-0ee8-b4af-24b8-e6344ecaef97">Debug(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ba36a318-7cbc-3fdc-502e-71cb432253a8">Debug(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="cef8f929-cd31-9427-3f06-27c467082b82">Debug(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7a9fe62c-7375-221f-e0f6-1d111835f0c9">Debug(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="2c3091a8-c5b4-f1b6-e2ba-2f88507f0513">Debug(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ca48f822-4696-3184-ff1d-a53348bd22c5">Debug(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="8c568488-76d0-b2ff-a4be-be4a5764f271">Debug(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="114c9fc8-ac0e-95a6-3ba4-1bef98d72c58">Debug(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="76bf46c3-efaa-61c3-fb45-8954756c4a95">Debug(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="66f6f241-221d-fa4b-fb6d-5a18f01ec32a">Debug(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="45c879d2-750d-755f-d9ae-ff84e39bd7e5">Debug(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Debug</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="c8590634-c0d5-0acf-9076-823a22b5d485">Error(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="cd3c73e8-5a38-4226-f2d2-e8753a7ec51f">Error(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="d4028097-affb-8ad6-8028-593b74e355f7">Error(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="28ba1992-9056-8fb2-0f43-f136ce1799bd">Error(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="c1b23b1b-21b8-68db-1b45-13e0e529ef32">Error(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a33b5693-fdd7-0001-8a0d-35dd88297e99">Error(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a3d20d54-66ed-5041-1724-9f9ac741794c">Error(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4d774dce-75ab-9751-a9c6-0f3eecea3893">Error(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="3d60606c-c456-d948-4da0-a6413e931a84">Error(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7d0eabc9-477f-0330-2f5c-536b9fc061b5">Error(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="8485a5e3-59db-c354-189d-3ed9cd2427b8">Error(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="10255d72-7993-70b0-0d3d-91fee0bc4450">Error(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Error</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ac447a9f-eab4-9398-e38d-612c79a4f329">Fatal(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="99f6e8ff-abd1-65dc-c63a-bc85f17846c7">Fatal(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="6a807cf3-9a82-c394-afbd-a3ffade41727">Fatal(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b3d02d63-a6c7-0ea2-9669-04a0d21228a7">Fatal(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="83fdd323-3fb0-9673-81bd-38979e244a90">Fatal(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7fa2439a-e7db-21b9-60c0-8ad70e3a9e6c">Fatal(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="d3a78e90-3c71-5b25-5860-15d3542cba8e">Fatal(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b796c38a-8835-3026-79b3-e2f45edab1e6">Fatal(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="6ebd3d02-3eb4-3aae-1acc-10752c39bfe1">Fatal(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="75679b7e-2074-ef78-e3f4-7727638bf7ea">Fatal(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4214531d-588b-c02e-18d2-f32c7f4d1a34">Fatal(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="875f0b54-56e3-55a0-761b-c7fdc9996dcd">Fatal(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Fatal</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="5bbf23ef-efd5-47bb-1d47-23ef32a0953b">Message(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="05de248f-2a0f-f6f5-9299-733c9f231a29">Message(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="39950462-0743-24ac-b67d-fd062ff59334">Message(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a15f2308-4331-209f-ad38-f7f4f59115ad">Message(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="932e8b36-4701-9b91-519b-17adcfe3c794">Message(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="beb4e14c-b89d-ecef-6bf6-5a9df4aaa089">Message(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="9d50970b-a487-b696-ea0d-cc3457351286">Message(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="d6f21585-6402-d430-1230-0797e83177e3">Message(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a639ed88-c53b-0d1b-9840-929eed69aad7">Message(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="59c67b08-ee12-c135-5b91-750f2be1af5a">Message(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="91b8e89f-3560-487c-bf9e-225108cf54e6">Message(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="8cb95aee-e858-6a52-6db6-3cf5194a6592">Message(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Message</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7500a294-f6d7-ee41-47a7-a618dc24edb7">Trace(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f5ff2e9c-f980-d1c5-a96a-c0a7c336f252">Trace(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="1fd3b4b3-1041-f889-ce54-21c9e69812f0">Trace(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="6d0b9a18-5ae5-7ac4-80b8-dac26d9b2750">Trace(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="014cbfd8-e891-f382-b1b8-0e6e753e0405">Trace(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="d87df630-94d3-9cb1-7837-06733968e89f">Trace(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b1a8b47a-9aae-aee8-49f3-dea9e11e88fb">Trace(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a06fdcba-ba44-1096-213f-4e56cb328259">Trace(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="d7f0805b-f44e-92a8-cc63-2e4b63b04dd1">Trace(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4b3c8019-10dd-dce5-e0de-57ed915fdb84">Trace(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="4e91eb38-4db1-92d3-089e-a2e9440f43b4">Trace(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="0e9e4364-1894-c2f1-755c-ea1827dbe66a">Trace(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Trace</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e270874f-391a-1116-09a8-6f155e521fc7">Verbose(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="9495223a-610e-6b85-604e-7275c7230c7e">Verbose(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b3911ec5-d53d-a68e-45dc-89778f8af152">Verbose(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="3ddc7c47-1767-ba95-ee1a-248591345863">Verbose(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="208fc72a-d18a-69d2-0817-9ddd9adc6d5c">Verbose(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="0086cdbf-5243-fa5b-c7f6-d599f5b056e6">Verbose(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="fa15144c-0776-d2bc-b5ee-d8f757a3f64f">Verbose(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="d37ce985-0299-0bc4-56d8-863ddb330db1">Verbose(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="555a5241-f5f9-c0b7-997c-c045b2926037">Verbose(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="39aa41ca-45ec-af9e-af3b-f5b74efce85b">Verbose(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="527663f5-f504-cfee-4c56-06574ff706c8">Verbose(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e9c45725-6cef-854a-08b0-4b886c322010">Verbose(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Verbose</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="12b14c22-a188-2cef-a866-0788efcf2fa4">Warning(String)</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="6e3fc2b8-5741-9e8a-a3e6-55843d3d4e59">Warning(Exception)</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="dbcf4968-9f36-8685-1c0d-6341d3d456c9">Warning(String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ec4893cb-76b6-500e-4c8f-d7a392440e2c">Warning(Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="772227b9-b973-cb39-cb50-186328b3ff14">Warning(String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="7c19a680-c0c3-b842-ac32-730c7ff6ac16">Warning(String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="a8ac3017-2718-d974-49dc-96f14c12d069">Warning(TScope)(TScope, String)</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="32a767e0-d514-3092-177f-06f583fb7580">Warning(TScope)(TScope, Exception)</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="06f83941-ec8a-7f29-1a9a-e9323fe78c02">Warning(TScope)(TScope, String, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ece1a431-06d5-6468-68ef-9dd7a7bcdd80">Warning(TScope)(TScope, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="51101d42-35c1-e97f-a6bc-feab593982ee">Warning(TScope)(TScope, String, Exception)</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="01280f40-b8ed-be55-9a98-78ad84ccb97a">Warning(TScope)(TScope, String, Exception, ValueTuple(String, Object)[])</a></td><td>Overloaded.  
This method writes the *message* and the *exception* for provided *scope* into the *logger* using <a href="9c6edfd9-4857-31e3-d418-3aa9e2e18a17">Warning</a> as logging level.
 (Defined by <a href="a38c94da-379e-2f2c-f82f-4ec82a308e4d">LogLevelILoggerExtension</a>.)</td></tr></table>&nbsp;
<a href="#iconsolelogger-interface">Back to Top</a>

## Remarks

The interface is derived from interface ILogger and is used especially for console logging.

<b>Attention</b>: The implementation of this interface can only be used on Windows systems!


## See Also


#### Reference
<a href="6d0a4442-6eb5-7094-1757-b3a1f80fd8a8">Plexdata.LogWriter.Abstraction Namespace</a><br />