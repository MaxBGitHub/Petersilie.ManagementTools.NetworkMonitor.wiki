_File: Petersilie.ManagementTools.NetworkMonitor.IHeader.cs_  
_Namespace: Petersilie.ManagementTools.NetworkMonitor_

Every header that is not a Internet Protocol header should implement this interface.

## Properties

> Packet.get() : byte[]

Raw packet data that contains header bytes.  
<br />
<br />

> Protocol.get() : Petersilie.ManagementTools.NetworkMonitor.Protocol

Protocol enum to identify the protocol that implements this interface.
<br />
<br />

## Methods

> ToByte() : byte[]

Function that converts the protocol that implements this interface back into a raw byte stream
<br />
<br />

> ToStream() : System.IO.Stream

Function that converts the protocol that implements this interface back into a Stream object.


