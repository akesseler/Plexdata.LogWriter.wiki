# Plexdata.LogWriter.Settings Namespace
 

The Plexdata.LogWriter.Settings namespace contains all supported classes that represent logger settings.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="3f9b8a18-8059-344b-0a59-130e9cdaefd2">CompositeLoggerSettings</a></td><td>
The class to provide settings for all of the composite logging writers.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="f2d5b8d2-0e59-6195-8f0a-38397068de44">ConsoleLoggerSettings</a></td><td>
The class to provide settings for all of the console logging writers.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="addd1c54-c286-2368-249c-25abe6a93410">LoggerSettings</a></td><td>
The abstract base class of all provided logger settings implementations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="78beab50-0041-5622-3d57-fe5e1e612417">LoggerSettingsBuilder</a></td><td>
The default implementation that builds the logger settings from external configuration.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="14925824-a997-2bdd-0765-5e807f8986d6">MailLoggerSettings</a></td><td>
The class to provide settings for all of the mail logging writers.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="49562615-e15a-d47a-bf4a-e3d7f63c67f5">NetworkLoggerSettings</a></td><td>
The class to provide settings for all of the network logging writers.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="3d0c20cd-fc0a-843e-a97e-351091e7cfb8">PersistentLoggerSettings</a></td><td>
The class to provide settings for all of the persistent logging writers.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="5ea74454-31ad-f4d0-f19d-ee9a10af3765">StreamLoggerSettings</a></td><td>
The class to provide settings for all of the stream logging writers.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Private enumeration](media/privenumeration.gif "Private enumeration")</td><td><a href="8620282a-4cca-23d4-debd-e7678545686c">LoggerSettingsBuilder.FileTypes</a></td><td>
An internal enumeration to manage all supported file types.</td></tr></table>

## Remarks
The logger settings classes provide information that are essential for each of the supported <i>Plexdata Logging Writers</i>.