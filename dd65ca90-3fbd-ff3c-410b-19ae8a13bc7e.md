# ConsoleLoggerFacade.synchronizer Field
 

This field holds the instance of the internal synchronization object.

**Namespace:**&nbsp;<a href="695dbbcb-01f7-a299-a606-37af7b6f9c1f">Plexdata.LogWriter.Facades.Standard</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Console.Standard (in Plexdata.LogWriter.Console.Standard.dll) Version: 1.0.1.0

## Syntax

**C#**<br />
``` C#
private readonly Object synchronizer
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>

## Remarks
Writing data into a console window should be thread-safely locked. For this purpose this object is used.

## See Also


#### Reference
<a href="de49366c-5b45-d37f-fe44-0a82d82fd12c">ConsoleLoggerFacade Class</a><br /><a href="695dbbcb-01f7-a299-a606-37af7b6f9c1f">Plexdata.LogWriter.Facades.Standard Namespace</a><br /><a href="af429eae-a9cd-6ef7-f1a7-f76515f1a6d7">ConsoleLoggerFacade.Attach()</a><br /><a href="561432b3-12f8-8b38-a301-192c2170b08f">ConsoleLoggerFacade.Detach()</a><br /><a href="87a175cd-0705-4b8c-3af2-9018efc9bc46">ConsoleLoggerFacade.Write(String)</a><br />