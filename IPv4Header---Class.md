_File: Petersilie.ManagementTools.NetworkMonitor.IPv4Header.cs_  
_Namespace: Petersilie.ManagementTools.NetworkMonitor_  

Implements [IIPHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IIPHeader---Interface).

This class represents a IPv4 datagram and can be created by passing a raw IPv4 packet to the constructor.

Overview:
* [Constrcutors](#constructors)
* [Properties](#properties)
* [Methods](#methods)

<br />

## Constructors
```csharp
public IPv4Header(byte[] packet)
```
> Descriptions: Initializes a new instance of a IPv4Header object.  

<br />

***

## Properties

* [Packet](#packet)
* [Protocol](#protocol)
* [Version](#version)
* [IHL](#ihl)
* [HeaderLength](#headerlength)
* [TOS](#tos)
* [TotalLength](#totallength)
* [Identification](#identification)
* [Flags](#flags)
* [FlagReserved](#flagreserved)
* [FlagDoNotFragment](#flagdonotfragment)
* [FlagMoreFramgent](#flagmoreframgent)
* [FlagNoMoreFragments](#flagnomorefragments)
* [FragmentOffset](#fragmentoffset)
* [TTL](#ttl)
* [HeaderChecksum](#headerchecksum)
* [SourceAddress](#sourceaddress)
* [DestinationAddress](#destinationaddress)
* [OptionsAndPadding](#optionsandpadding)
* [Data](#data)
* [IPVersion](#ipversion)

<br />

### Packet
```csharp
public byte[] Packet { get; }
```
> Description: Raw packet data. For more information see [IHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IHeader---Interface)  

<br />

### Protocol
```csharp
public Protocol Protocol { get; } = Protocol.IP;
```
> Description: Bits 72-79. This property will contain the next protocol which is within the data payload of the header after initialization. For more information see [IHeader interface](https://github.com/MaxBGitHub/Petersilie.ManagementTools.NetworkMonitor/wiki/IHeader---Interface)  

<br />

### Version
```csharp
public byte Version { get; }
```
> Description: Bits 0-3. Always 4 in a IPv4 header.

<br />

### IHL
```csharp
public byte IHL { get; }
```
> Description: Bits 4-7. IP header length.  

<br />

### HeaderLength
```csharp
public int HeaderLength { get; }
```
> Description: Calculates the length of the header without options and padding [(IHL * 32) / 8].  

<br />

### TOS
```csharp
public byte TOS { get; }
```
> Description: Bits 8-15. Type of service, used to set priority of datagram.  

<br />

### TotalLength
```csharp
public ushort TotalLength { get; }
```
> Description: Bits 16-31. Total length of packet in bytes (includes header).  

<br />

### Identification
```csharp
public ushort Identification { get; }
```
> Description: Bits 32-47. Used for reassembly on fragmented packets when combined with [Flags](#flags) and [Fragement offset](#fragement-offset).  

<br />

### Flags
```csharp
public bool[] Flags { get; } = new bool[3];
```
> Description: Bits 48-50.  
> * Bit 0 = Reserved.  
> * Bit 1 = DF (Do not fragment).  
> * Bit 2 = MF (More fragments).  

<br />

### FlagReserved
```csharp
public bool FlagReserved { get { return Flags[0]; } }
```
> Description: Bit 0 of [Flags](#flags).

<br />

### FlagDoNotFragment
```csharp
public bool FlagDoNotFragment { get { return Flags[1]; } }
```
> Description: Bit 1 of [Flags](#flags).  

<br />

### FlagMoreFramgent
```csharp
public bool FlagMoreFramgent { get { return Flags[2]; } }
```
> Description: Bit 2 of [Flags](#flags).  

<br /> 

### FlagNoMoreFragments
```csharp
public bool FlagNoMoreFragments { get { return Flags[0] && Flags[1] && Flags[2]; } }
```
> Description: True if all [Flag](#flags) bits are 0. Indicates that there are no more fragments remaining.  

<br />

### FragmentOffset
```csharp
public ushort FragmentOffset { get; }
```
> Description: Bits 51-63. Contains start position of fragment if packet is fragmented.  

<br />

### TTL
```csharp
public byte TTL { get; }
```
> Description: Bits 64-71. Time to live.  

<br />

### HeaderChecksum
```csharp
public ushort HeaderChecksum { get; }
```
> Description: Bits 80-95. Checksum of header.  

<br />

### SourceAddress
```csharp
public System.Net.IPAddress SourceAddress { get; }
```
> Description: Bits 96-127. Sender IPv4 address.  

<br />

### DestinationAddress
```csharp
public System.Net.IPAddress DestinationAddress { get; } 
```
> Description: Bits 128-159. IPv4 address of packet reciever.

<br />

### OptionsAndPadding
```csharp
public byte[] OptionsAndPadding { get; } = new byte[0]; 
```
> Description: Bits 160-?.  
> Possible option values:  
> * Strict Routing - Options contain whole path that packet needs to go.  
> * Free Routing - Options contain list of routers that the packet is not allowed to miss.  
> * Record Router - Records whole route.  
> * Timestamp - Options contain timestamp.  
> * Security: Defines how secret packet is.  

<br />

### Data
```csharp
public byte[] Data { get; } = new byte[0]; 
```
> Description: Bits ?-?. Data payload of datagram that contains the next protocol.  

<br />

### IPVersion
```csharp
public IPVersion IPVersion { get; } = IPVersion.IPv4;
```
> Description: Internet protocol version 4.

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

