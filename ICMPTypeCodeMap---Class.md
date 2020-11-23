_File: Petersilie.ManagementTools.NetworkMonitor.ICMPTypeCodeMap.cs_  
_Namespace: Petersilie.ManagementTools.Networkmonitor_  

Maps the Type field and Code field of a ICMP header to a descriptive localized string.

The class is only available internall.  
Descriptions can be accessed from within a initialized [ICMPHeader](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/ICMPHeader---Class) object.

## Methods

* [GetEntry](#getentry)
* [InitTypeCodeMap](#inittypecodemap)

<br />
<br />

### GetEntry
```csharp
public static string GetEntry(int type, int code)
```
> Description: Gets a string that is mapped to a specific combination of the type and code parameter.  
> Parameter type: The Type field value of a ICMP header.  
> Parameter code: The Code field value of a ICMP header.  
> Returns: A descriptive string for the combination of type and code.  
> Example: string desc = ICMPTypeCodeMap.GetEntry(3, 1);  

<br />

### InitTypeCodeMap
```csharp
private static void InitTypeCodeMap()
``` 
> Description: Initializes a new instance of a [NestedMap<TKey, TSubKey, TValue>](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/NestedMap---Class) object and 
maps all ICMP type/code combinations to a descriptive string.  