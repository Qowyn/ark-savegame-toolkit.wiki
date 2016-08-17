# Basic Datatypes

The datatypes you will encounter are mostly the basic ones you may already know:

* Int8, UInt8: 1 byte integer, either signed or unsigned
* Int16, UInt16: 2 byte integer aka short, either signed or unsigned
* Int32, UInt32: 4 byte integer aka int, either signed or unsigned
* Int64, UInt64: 8 byte integer aka long, either signed or unsigned
* Float: 4 byte floating point IEEE 754 value
* Double: 8 byte floating point IEEE 754 value

# Special Basic Datatypes
There are also some which require more explaining.

## String

Strings start with a Int32 value which contains the length and multibyte information.  
A string is a multibyte string if the length is negative, otherwise it will be a (probably) US-ASCII string.  
After the length field there are abs(length) of single byte characters or UTF-16 (2 byte) characters.  
The last character is always the null character.

Fields
* Int32 length - the absolute value of length is the length in characters, including null termination character
* if length < 0
    * Int16[abs(length)] value - the value of the string, encoded as 2 byte UTF-16 characters
* else
    * Int8[length] value - the value of the string, encoded as 1 byte ASCII characters

    function readString()
      let length = readInt32()
      let isMultibyte = length < 0
      if isMultibyte then
        let value = readUTF16NullTerminated(abs(length))
      else
        let value = readASCIINullTerminated(length)
      end if
      return value
    end function

## Bool

Bool's are written as UInt32 values with 0 for false or 1 for true.

    function readBool()
      let value = readInt32()
      if value <> 0 then
        return true
      else
        return false
      end if
    end function

## Name

The Name type corresponds to the FName type from UE4. It's composed of a string and an int, which acts as an index. The way it is stored depends on the fileformat.

Files without deduplication store it as a string with the index appended or without an index, depending on context

    function readName()
      let string = readString()
      let underscorePosition = lastIndexOf('_', string)
      if isNumber(substring(string, underscorePosition)) then
        let nameIndex = parseNumber(substring(string, underscorePosition))
        let nameValue = substring(string, 0, underscorePosition)
      else
        let nameIndex = 0
        let nameValue = string
      end
      return new Name(nameValue, nameIndex)
    end function

Files with deduplication have a list of all possible nameValue values and store a "pointer"

    function readName()
      let listIndex = readInt32() - 1 // 1 based index
      let nameIndex = readInt32()
      let nameValue = listOfNames[listIndex]
      return new Name(nameValue, nameIndex)
    end function

## Object Reference

Object Reference is normally stored as 2 values. The first is an Int32 which determines the type of reference. The second value depends on the first:
- A value of 0 means an Int32 follows, which is an index into the Object list of the current file
- A value of 1 means a Name follows

In Version 5 of .ark files there seems to be a rare case of Object Reference without the first value. Those Object References are always of type 0.

    function readObjectReference()
      let referenceType = readInt32()
      if referenceType == 0 then
        let referenceValue = readInt32()
      else if referenceType == 1 then
        let referenceValue = readName()
      end
      return new ObjectReference(referenceType, referenceValue)
    end function

## Guid

A 16 byte or 128 bit long number, corresponds to the FGuid type from UE4. Objects contain one to know which internal structure follows after the properties.

Pseudocode based on source from the UnrealEngine 4.12

    function readGuid()
      let a = readInt32()
      let b = readInt32()
      let c = readInt32()
      let d = readInt32()
      return new Guid(a, b, c, d)
    end function

## Location Data

A Vector followed by a Rotation

    function readLocationData()
      let x = readFloat()
      let y = readFloat()
      let z = readFloat()
      let pitch = readFloat()
      let yaw = readFloat()
      let roll = readFloat()
      return new LocationData(x, y, z, pitch, yaw, roll)
    end function

# Object

The Object type corresponds to the UObject type from UE4 and represents an instance of an Actor or a Component.

Fields
* Guid structGuid - used to determine what data follows after the properties
* Name className - the name of the class this object is an instance of
* Bool item - true if this object is an item (which includes blueprints and engrams)
* Int32 nameCount - count of names which follow
* Name[] names - additional names for this object, in most cases 1 name if an actor and 2 names if its a component
* Bool unkBool - Bool with a yet unknown purpose, related to unkIndex and InstancedFoliage actors
* Int32 unkIndex - some index related to unkBool
* Bool hasLocation - if true the next field is LocationData
* LocationData location - only written if hasLocation is true
* Int32 propertiesOffset - points to the position where the properties are stored, exact meaning depends on file format
* Int32 unkInt - unknown value, currently always 0

# Embedded Data

Seems to be only present in singleplayer saves.

Fields
* String path - the thing this data belongs to
* Int32 partCount - count of parts to follow
* for 1..partCount
    * Int32 blobCount - how many blobs of data follow
    * for 1..blobCount
        * Int32 wordCount - how many 32 bit words are contained in this blob
        * for 1..wordCount
            * UInt32 data

    function readEmbeddedData()
      let path = readString()
      let partCount = readInt32()
      let parts = new Array(partCount)
      for part in parts do
        let blobCount = readInt32()
        let blobs = new Array(blobCount)
        for blob in blobs do
          let wordCount = readInt32()
          let words = new Array(wordCount)
          for word in words do
            word = readInt32()
          end
          blob = words
        end for
        part = blobs
      end for
      return new EmbeddedData(path, parts)
    end function

# Property

Property is a very dynamic type. Their size can range from as low as 8 bytes to several kilobytes.

Fields
* Name name - the name of the property, the special value "None" causes the property to end here
* if name <> "None"
    * Name type - the type of the property
    * Int32 dataSize - size in bytes of the property value
    * Int32 index - some properties are indexed, this field determines which index is handled by this entry

Everything that follows after the index field depends on the type or the property

For the following definitions Fields refer to fields outside of the "value area" and Value refers to fields inside the "value area". In other words, things in Fields do not increase dataSize, thins in Value do increase dataSize.

## Int8Property

dataSize = 1

Value
* Int8 value

## ByteProperty

Contains either an UInt8 value or an Enum name and a reference to an Enum value

dataSize = dynamic

Fields
* Name enumName

Value
* if enumName == "None"
    * UInt8 value
* else
    * Name enumValue

## Int16Property

dataSize = 2

Value
* Int16 value

## UInt16Property

dataSize = 2

Value
* UInt16 value

## IntProperty

dataSize = 4

Value
* Int32 value

## UInt32Property

dataSize = 4

Value
* UInt32 value

## Int64Property

dataSize = 8

Value
* Int64 value

## UInt64Property

dataSize = 8

Value
* UInt64 value

