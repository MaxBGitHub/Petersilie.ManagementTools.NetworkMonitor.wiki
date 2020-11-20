# IHeader - Interface

Every header that is not a Internet Protocol header should implement this interface.

## Properties

> byte[] Packet { get; }  

Raw packet data that contains header bytes.  
<br />
<br />

> Protocol Protocol { get; }  

Protocol enum to identify the protocol that implements this interface.
<br />
<br />

## Methods

> byte[] ToByte();

Function that converts the protocol that implements this interface back into a raw byte stream
<br />
<br />

> System.IO.Stream ToStream();

Function that converts the protocol that implements this interface back into a Stream object.


