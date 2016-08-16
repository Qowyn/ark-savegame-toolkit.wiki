# Basic Datatypes

The datatypes you will encounter are mostly the basic ones you may already know:

* Int8, UInt8(?): 1 byte integer, either signed or unsigned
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

