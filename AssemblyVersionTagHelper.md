This tag helper will display version of entry assembly in various format.

## Syntax

```html
<assembly-version display="Revision" />
<assembly-version display="BuildTime" 
                  time-kind="Local" 
                  time-format="yyyy-MM-dd HH:mm" />
```

## Attributes

* **display** - format of displayed values. May be:
  * `Major`, `Minor`, `Build`, `Revision` (default) - displays version with precision to specified component. 
  * `BuildTime` - tries to decode version as a point in time.
* **time-kind** - kind of the time value, may be `Utc` (default), `Local` or `Unspecified`.
* **time-format** - may be any [standard](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings) or [custom](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) date and time format string. Default `g` (general with short time).

## Remarks for BuildTime display mode

This mode expect that the version denotes date and time of build. For example version `2019.05.10.1234` means _May 10, 2019 12:34_. If the value cannot be converted to valid `DateTime`, the value is displayed in default (`Revision`) format.

To automatically generate this versioning in .NET Core project, you may specify the following versioning in your `.csproj` file:

```xml
<Version>$([System.DateTime]::UtcNow.ToString('yyyy.MM.dd.HHmm'))</Version>
<AssemblyVersion>$([System.DateTime]::UtcNow.ToString('yyyy.MM.dd.HHmm'))</AssemblyVersion>
<FileVersion>$([System.DateTime]::UtcNow.ToString('yyyy.MM.dd.HHmm'))</FileVersion>
```

## Acknowledgements

This tag helper is inspired by [Assembly version tag helper for ASP.NET Core ](https://gunnarpeipman.com/aspnet/assembly-version-tag-helper/) from [Gunnar Peipman](https://twitter.com/gpeipman).