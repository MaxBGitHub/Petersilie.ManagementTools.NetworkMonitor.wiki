_File: Petersilie.ManagementTools.NetworkMonitor.IIPHeader.cs_  
_Namespace: Petersilie.ManagementTools.NetworkMonitor_

This interface should only be inherited of classes that are a implementation of a Internet Protocol.

The IIPHeader interface inherits the [IHeader](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IHeader---Interface) interface

## Properties

  * [IPVersion](#ipversion)
  * [SourceAddress](#sourceaddress)
  * [DestinationAddress](#destinationaddress)

***

### IPVersion
```csharp
IPVersion IPVersion { get; }
```
> Description: IPVersion enum to define which Internet Protocol version the class is representing that inherits from this interface
<br />
<br />

***

### SourceAddress
```csharp 
System.Net.IPAddress SourceAddress { get; }
```
> Description: The Source Address field of either a IPv4 protocol or a IPv6 protocol
<br />
<br />

***

### DestinationAddress
```csharp
System.Net.IPAddress DestinationAddress { get; }
```
> Description: The Destination Address field of either a IPv4 protocol or a IPv6 protocol