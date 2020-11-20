_File: Petersilie.ManagementTools.NetworkMonitor.IHeader.cs_  
_Namespace: Petersilie.ManagementTools.NetworkMonitor_

Every header that is not a Internet Protocol header should implement this interface.

## Properties

  * [Packet](#packet)
  * [Protocol](#protocol)

***

### Packet
```csharp
byte[] Packet { get; }
```
> Description: Raw packet data that contains header bytes and data payload.  
<br />
<br />

***
 
### Protocol
```csharp
Protocol Protocol { get; }
```
> Description: Protocol enum that can be used in the class that implements this interface to determine which Protocol is beeing implemented.
<br />
<br />


## Methods

* [ToByte](#tobyte)
* [ToStream()](#tostream--)

***

### ToByte
```csharp
byte[] ToByte()
```
> Description: Function that converts the protocol that implements this interface back into a raw byte stream
<br />
<br />

***

### ToStream()
```csharp
System.IO.Stream ToStream()
```
> Description: Function that converts the protocol that implements this interface back into a Stream object.


