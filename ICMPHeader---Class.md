_File: Petersilie.ManagementTools.NetworkMonitor.ICMPHeader.cs_  
_Namespace: Petersilie.ManagementTools.NetworkMonitor_  

Implements [IHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IHeader---Interface).

This class represents a ICMP datagram and can be created by passing a raw ICMP packet to the constructor.

Overview:  
* [Constructors](#constructors)
* [Properties](#properties)
* [Methods](#methods)

<br />

## Constructors
```csharp
public ICMPHeader(byte[] packet)
```
> Description: Initializes a new instance of a ICMPHeader object.

***

## Properties

  * [Packet](#packet)
  * [Protocol](#protocol)
  * [TypeCodeDescription](#typecodedescription)
  * [Type](#type)
  * [Code](#code)
  * [Checksum](#checksum)
  * [Data](#data)

<br />

### Packet
```csharp
public byte[] Packet { get; }
``` 
> Description: Raw packet data. For more information see [IHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IHeader---Interface)

<br />

### Protocol
```csharp 
public Protocol Protocol { get; } = Protocol.ICMP;
```
> Description: Protocol.ICMP. For more information see [IHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IHeader---Interface)

<br />

### TypeCodeDescription
```csharp
public string TypeCodeDescription { get; }
```
> Description: Contains the description for the specific combination of type and code for the ICMP datagram.

<br />

### Type
```csharp 
public byte Type { get; }
```
> Description: ICMP type field.  

<br />

### Code
```csharp
public byte Code { get; }
```
> Description: ICMP subtype field.

<br />

### Checksum
```csharp
public ushort Checksum { get; }
```
> Description: Internet checksum (RFC 1071) for error checking.

<br />

### Data
```csharp
public byte[] Data { get; }
```
> Description: ICMP error messages contain a data section that includes
a copy of the entire IPv4 header, plus at least the first eight bytes of
data from the IPv4 packet that caused the error message.

***

## Methods

  * [ToStream](#tostream)
  * [ToByte](#tobyte)

### ToStream
```csharp
public System.IO.Stream ToStream()
```
> Description: Converts the protocol into a System.IO.Stream object.  
> Returns: System.IO.Stream that contains the raw byte data of the whole datagram.  
> Example: var icmpStream = icmpHeader.ToStream() as System.IO.MemoryStream;  

<br />

### ToByte
```csharp
public byte[] ToByte()
```
> Description: Converts the protocol into a byte[].  
> Returns: System.Byte[] that contains the raw byte data of the whole datagram.  
> Example: byte[] icmpBytes = icmpHeader.ToBytes();  