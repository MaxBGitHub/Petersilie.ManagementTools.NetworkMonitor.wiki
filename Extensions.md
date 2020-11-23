_File: Petersilie.ManagementTools.NetworkMonitor.Extensions.cs_  
_Namespace: Petersilie.ManagementTools.NetworkMonitor_

Contains various extension methods for the native C# byte datatype.

These extension methods are only accessible from within the project.

***

## Methods

  * [LowNibble](#lownibble)
  * [HighNibble](#highnibble)
  * [AddLowNibble](#addlownibble)
  * [AddHighNibble](#addhighnibble)
  * [SetBit](#setbit)
  * [SetBits](#setbits)
  * [GetBit](#getbit)
  * [GetBits](#getbits)
  * [AddBits](#addbits)
  * [ToInt](#toint)
  * [ToByte](#tobyte)

<br />
<br />

### LowNibble

```csharp 
static byte LowNibble(this byte b)
```
> Extends System.Byte.  
> Description: Gets the lower part nibble of a byte.  
> Parameter b: Byte of which to get the nibble.  
> Returns: Lower part nibble of byte (first 4 Bits).  
> Example: var lowNibble = myByte.LowNibble();  

```csharp 
static byte LowNibble(this int i)
```
> Extends System.Int32.  
> Description: Gets the lower part nibble of a byte.  
> Parameter i: Integer (Int32) of which to get the nibble.  
> Returns: Lower part nibble of integer (first 4 Bits).  
> Example: var lowNibble = myInt.LowNibble();  
<br />
<br />

***

### HighNibble

```csharp 
static byte HighNibble(this byte b)
```
> Extends System.Byte.  
> Description: Gets the higher part nibble of a byte.  
> Parameter b: Byte of which to get the nibble.  
> Returns: High part nibble of byte (last 4 Bits).  
> Example: var highNibble = myByte.HighNibble();  

```csharp 
static byte HighNibble(this int i)
```
> Extends System.Int32.  
> Description: Gets the higher part nibble of a integer.  
> Parameter i: Integer (Int32) of which to get the nibble.  
> Returns: High part nibble of int (last 4 Bits).  
> Example: var HighNibble = myInt.HighNibble();  
<br />
<br />

***

### AddLowNibble

```csharp 
static byte AddLowNibble(this byte highNibble, byte lowNibble)
```
> Extends System.Byte.  
> Description: Combines a high part nibble and a low part nibble back into a byte.  
> Parameter highNibble: The higher part nibble.  
> Parameter lowNibble: The lower part nibble.  
> Returns: Byte combined of high part and low part nibble.  
> Example: myHighNibbleByte.AddLowNibble(myLowNibbleByte.LowNibble);  
<br />
<br />

***

### AddHighNibble
```csharp 
static byte AddHighNibble(this byte lowNibble, byte highNibble)
```
> Extends System.Byte.  
> Description: Combines a low part nibble and a high part nibble back into a byte.  
> Parameter lowNibble: The lower part nibble.  
> Parameter highNibble: The higher part nibble.  
> Returns: Byte combined of low part and high part nibble.  
> Example: myLowNibbleByte.AddHighNibble(myHighNibbleByte.HighNibble);  
<br />
<br />

***

### SetBit
```csharp 
static byte SetBit(this byte b, bool bitValue, int index)
```
> Extends System.Byte.  
> Description: Sets the Bit at the specified position to either 0 or 1.  
> Parameter b: The byte on which to set the Bit.  
> Parameter bitValue: Boolean representing the binary value of the Bit that is set.  
> Parameter index: The zero based index of the bit which will be set.  
> Returns: Byte with modified Bit.  
> Example: myByte.SetBit(False, 0); 
<br />
<br /> 

***

### SetBits
```csharp 
static byte SetBits(this byte b, bool bitValue, int startIndex, int endIndex)
```
> Extends System.Byte.  
> Description: Sets all Bits between the start index and the end index to the specified bitValue.  
> Parameter b: Byte which Bits to set.  
> Parameter bitValue: Boolean representing the binary value of the Bits that being set.  
> Parameter startIndex: Zero based start index, this is the first Bit that is set.  
> Parameter endIndex: Zero based end index, this is the last Bit that is set.
> Returns: Byte with set differently set Bits.  
> Example: var allBitsZero = myByte.SetBits(false, 0, 7);  
<br />
<br />

***

### GetBit
```csharp
static bool GetBit(this byte b, int index)
```
> Extends System.Byte.  
> Description: Gets the Bit at the specified index.  
> Parameter b: Byte to get the Bit from.  
> Parameter index: Zero based index of the Bit to get.  
> Returns: Bit at the specified index as bool.  
> Example: var bit = myByte.GetBit(3);  
<br />
<br />

***

### GetBits
```csharp 
static bool[] GetBits(this byte b)
```
> Extends System.Byte.  
> Description: Converts a byte into an array of Bits.  
> Parameter b: Byte that gets converted into Bits.  
> Example: bool[] bits = myByte.GetBits();  

```csharp
static bool[] GetBits(this byte b, int from, int to)
```
> Extends System.Byte.  
> Description: Extracts a range of Bits from a byte.  
> Parameter b: Byte to get Bit range from.  
> Parameter from: Zero based start index and first Bit to be included.  
> Parameter to: Zero based end index (to-1 is last Bit to be included).  
> Returns: Boolean array with Bits between the two indizes.  
> Example: var bits = myByte.GetBits(0, 5);  

```csharp
static bool[] GetBits(this int b, int from, int to)
```
> Extends System.Int32.  
> Description: Extracts a range of Bits from a byte.  
> Parameter i: Integer (Int32) to get Bit range from.  
> Parameter from: Zero based start index and first Bit to be included.  
> Parameter to: Zero based end index (to-1 is last Bit to be included).  
> Returns: Boolean array with Bits between the two indizes.  
> Example: var bits = myInt.GetBits(0, 5);  
<br />
<br />

***

### AddBits
```csharp
static bool[] AddBits(this bool[] src, byte b)
```
> Extends System.Boolean[].  
> Description: Adds Bits to the end of an existing array of Bits.  
> Parameter src: System.Boolean[] array that represents a Bit array.  
> Parameter b: Byte that gets converter into an array of Bits and is added to source array.  
> Returns: Source array extended by 8 Bits.  
> Example: var allBits = myBits.AddBits(myByte);  

```csharp
static bool[] AddBits(this bool[] src, bool[] bits)
```
> Extends System.Boolean[].  
> Description: Adds Bits to the end of an existing array of Bits.  
> Parameter src: System.Boolean[] array that represents a Bit array.  
> Parameter bits: Array of Bits that is added to source array.  
> Returns: Source array extended by an array of Bits.  
> Example: var allBits = myBits.AddBits(myOtherBits);  
<br />
<br />

***

### ToInt
```csharp
static int ToInt(this bool[] bits)
```
> Extends System.Byte.  
> Description: Converts an array of Bits to a integer (Int32).  
> Parameter bits: Array of Bits that is converted to an integer.  
> Returns: System.Int32.  
> Example: int myInt = myBitArray.ToInt();  
<br />
<br />

*** 

### ToByte
```csharp
static byte ToByte(this bool[] bits)
```
> Extends System.Byte.  
> Descriptions: Converts an array of bits to a byte.  
> Parameter bits: Array of Bits to convert into a byte (System.Byte).  
> Returns: System.Byte.  
> Example: byte myByte = myBitArray.ToByte(); 


