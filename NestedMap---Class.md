_File: Petersilie.ManagementTools.NetworkMonitor.NestedMap.cs_  
_Namespace: Petersilie.ManagementTools.NetworkMonitor_  

Wrapper class for a nested Dictionary.

Used for mapping ICMP type/code field combination to a descriptive string.

This class is generic and only available from within the Petersilie.ManagementTools.NetworkMonitor namespace.
It uses the 3 generic arguments: TKey, TSubKey, TValue.  
TKey and TSubKey are used to retrieve a specific value which is stored in TValue.

Overview:
* [Indexer](#indexer)
* [Methods](#methods)

<br />

***

## Indexer

* [this[TKey key, TSubKey subKey]](#this-tkey-key--tsubkey-subkey-)
* [this[TKey]](#this-tkey-)

<br />
<br />

### this[TKey key, TSubKey subKey]
```csharp
public Tuple<TKey, TSubKey, TValue> this[TKey key, TSubKey subKey]
```
> Description: Indexer to retrieve the string mapped to the specific key/sub-key combination.  
> Parameter key: The key that is used on the first level Dictionary<TKey, TValue>.  
> Parameter subKey: The key that is used on the second level Dictionary<TKey, TValue>.  
> Returns: Tuple<TKey, TSubKey, TValue> that contains the two identifying keys and the associated string.  
> Example: var tuple = myNestedMap[3, 1];  

<br />

### this[TKey]
```csharp 
public Dictionary<TSubKey, TValue> this[TKey key]
```
> Description: Indexer to retrieve a second level Dictionary which holds TSubKey/TValue variations.  
> Parameter key: The key that is used to retrieve the Dictionary that is associated with that key.  
> Returns: A Dictionary<TSubKey, TValue> containing specific strings for that TKey.  
> Example: var dict = myNestedMap[0];

<br />
<br />

***

## Methods

* [Add](#add)

<br />
<br />

### Add
```csharp
public void Add(TKey key, TSubKey subKey, TValue value)
```
> Description: Adds a new key/subkey/value combination.  
> Parameter key: The first and primary key.  
> Parameter subKey: The second key.  
> Parameter value: The value that is associated with the specific key/sub-key combination  
> Example: myNestedMap.Add(0, 1, "my mapped value);  