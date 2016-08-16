# Basic Datatypes
The datatypes you will encounter are mostly the basic ones you may already know:
* Int8, UInt8(?): 1 byte integer, either signed or unsigned
* Int16, UInt16: 2 byte integer aka short, either signed or unsigned
* Int32, UInt32: 4 byte integer aka int, either signed or unsigned
* Int64, UInt64: 8 byte integer aka long, either signed or unsigned
* Float: 4 byte floating point IEEE 754 value
* Double: 8 byte floating point IEEE 754 value

# Special Datatypes
There are also some which require more explaining.

## String

Strings start with a Int32 value which contains the length and multibyte information.  
A string is a multibyte string if the length is negative, otherwise it will be a (probably) US-ASCII string.  
After the length field there are abs(length) of single byte characters or UTF-16 (2 byte) characters.  
The last character is always the null character.