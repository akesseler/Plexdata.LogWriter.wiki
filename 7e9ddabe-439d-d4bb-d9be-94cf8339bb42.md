# LoggerBase(*TSettings*).Settings Property 
 

The instance of applied logger settings.

**Namespace:**&nbsp;<a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Abstraction (in Plexdata.LogWriter.Abstraction.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
protected TSettings Settings { get; private set; }
```


#### Property Value
Type: <a href="3136c3cd-8f67-5ff6-3400-160bcf99a3dd">*TSettings*</a><br />An instance of type *TSettings* which must be of type <a href="87547d41-c3af-8d26-2663-8ba51d8ad2da">ILoggerSettings</a>.

## Remarks
The applied logger settings are shared between this class and derived classes.

## See Also


#### Reference
<a href="3136c3cd-8f67-5ff6-3400-160bcf99a3dd">LoggerBase(TSettings) Class</a><br /><a href="eb5bef20-9ddf-e33a-8bdb-a52d1896b031">Plexdata.LogWriter.Logging Namespace</a><br />