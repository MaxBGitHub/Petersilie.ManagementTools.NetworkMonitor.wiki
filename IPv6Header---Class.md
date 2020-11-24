_File: Petersilie.ManagementTools.NetworkMonitor.IPv6Header.cs_  
_Namespace: Petersilie.ManagementTools.NetworkMonitor_  

Implements [IIPHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IIPHeader---Interface).

This class represents a IPv4 datagram and can be created by passing a raw IPv6 packet to the constructor.

Overview: 
* [Constructors](#constructors)
* [Properties](#properties)
* [Methods](#methods)

<br />

## Constructors
```csharp
public IPv6Header(byte[] packet)
```
> Description: Initializes a new instance of a IPv6Header object.

<br />

*** 

## Properties

* [Packet](#packet)
* [Protocol](#protocol)
* [Version](#version)
* [TrafficClass](#trafficclass)
* [FlowLabel](#flowlabel)
* [PayloadLength](#payloadlength)
* [NextHeader](#nextheader)
* [HopLimit](#hoplimit)
* [Data](#data)
* [IPVersion](#ipversion)

<br />

### Packet
```csharp
public byte[] Packet { get; }
```
> Description: Raw packet data. For more information see [IHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IHeader---Interface).

<br />

### Protocol
```csharp
public Protocol Protocol { get; } = Protocol.IP;
```
> Description: Always IP for IPv6Header objects. For more information see [IHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IHeader---Interface)

<br />

### Version
```csharp
public byte Version { get; }
```
> Description: Bits 0-3. Always 6 in a IPv6 header.

<br />

### TrafficClass
```csharp
public byte TrafficClass { get; }
```
> Description: Bits 4-11. QoS (Bits 0-5 used for DSCP, bits 6-7 used for ECN).

<br />

### FlowLabel
```csharp
public int FlowLabel { get; }
```
> Description: Bits 12-31. QoS and real time applications.

<br />

### PayloadLength
```csharp
public ushort PayloadLength { get; }
```
> Description: Bits 32-47. Length of data payload (without header bytes but includes extension headers if any).

<br />

### NextHeader
```csharp
public byte NextHeader { get; }
```
> Description: Bits 48-55. Identifies the type of the next header (either IPv6 extension header or other protocol).

<br />

### HopLimit
```csharp
public byte HopLimit { get; }
```
> Description: Bits 56-63. Maximum amount of hops between routers.

<br />

### Data
```csharp
public byte[] Data { get; } = new byte[0];
```
> Description: Bits 320-?. Data payload containing the next header/protocol.

<br />

### IPVersion
```csharp
public IPVersion IPVersion { get; } = IPVersion.IPv6;
```
> Description: Internet protocol version 6.

<br />

***

## Methods

* [ToStream](#tostream)
* [ToByte](#tobyte)

<br />

### ToStream
```csharp
public System.IO.Stream ToStream()
```
> Description: Converts the protocol into a System.IO.Stream object.  
> Returns: System.IO.Stream that contains the raw byte data of the whole datagram.  
> Example: var ipv4Stream = ipv4Header.ToStream() as System.IO.MemoryStream;  

<br />

### ToByte
```csharp
public byte[] ToByte()
```
> Description: Converts the datagram into a byte[].  
> Returns: System.Byte[] that contains the raw byte data of the whole datagram.  
> Example: byte[] ipv4Bytes = ipv4Header.ToByte();  