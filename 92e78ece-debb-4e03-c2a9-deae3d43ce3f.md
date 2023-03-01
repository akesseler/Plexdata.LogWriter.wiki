# SettingsValidationExtension.InvalidPathNameCharacters Field
 

The list of invalid path name characters.

**Namespace:**&nbsp;<a href="b5cff8b7-4fb7-7b99-b4bd-c56dea3dbfec">Plexdata.LogWriter.Internals.Extensions</a><br />**Assembly:**&nbsp;Plexdata.LogWriter.Persistent (in Plexdata.LogWriter.Persistent.dll) Version: 1.0.7.1

## Syntax

**C#**<br />
``` C#
private static readonly char[] InvalidPathNameCharacters
```


#### Field Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">Char</a>[]

## Remarks
This field holds the list of path name characters that are considered as invalid. Additionally to the system list of invalid path name characters, this list also contains the asterisk character (`*`) and the question mark character (`?`).

## See Also


#### Reference
<a href="0ef3fb9b-c4bc-a0ea-f480-1d7652b6e83e">SettingsValidationExtension Class</a><br /><a href="b5cff8b7-4fb7-7b99-b4bd-c56dea3dbfec">Plexdata.LogWriter.Internals.Extensions Namespace</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.io.path.getinvalidpathchars#System_IO_Path_GetInvalidPathChars" target="_blank">Path.GetInvalidPathChars()</a><br />