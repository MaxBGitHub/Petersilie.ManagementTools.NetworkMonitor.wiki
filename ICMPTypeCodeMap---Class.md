_File: Petersilie.ManagementTools.NetworkMonitor.ICMPTypeCodeMap.cs_  
_Namespace: Petersilie.ManagementTools.Networkmonitor_  

Maps the Type field and Code field of a [ICMP](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/ICMPHeader---Class) header to a descriptive localized string.

The class is only available internall.  
Descriptions can be accessed from within a initialized [ICMPHeader](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/ICMPHeader---Class) object.


## Properties


### _entries
```csharp
private static NestedMap<int, int, string> _entries
```
> Description: Contains the localized mapping of type and code to description string.

<br />
<br />

## Methods

### GetEntry
``` public static string GetEntry(int type, int code)
