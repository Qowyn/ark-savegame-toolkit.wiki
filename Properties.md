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

dataSize = 1 or sizeOf(enumValue)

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

## FloatProperty

dataSize = 4

Value
* Float value

## DoubleProperty

dataSize = 8

Value
* Double value

## BoolProperty

BoolProperty is a very special property because the value is stored in the Fields area and as a Int8 instead of Bool

dataSize = 0

Fields
* Int8 value

## StrProperty

dataSize = sizeOf(value)

Value
* String value

## NameProperty

dataSize = sizeOf(value)

Value
* Name value

## ObjectProperty

dataSize = sizeOf(value), rarely 4

Value
* ObjectReference value

## StructProperty

For additional information see [[Structs]]

dataSize = sizeOf(value)

Fields
* Name structType

Value
* Struct value

## ArrayProperty

The weak point of the ark file format. For additional information see [[Arrays]]

dataSize = sizeOf(value)

Fields
* Name arrayType

Value
* Array value