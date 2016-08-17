# Arrays

Arrays are currently the most error prone thing to read. While they contain the Type of property which they are an array of, they do not containt their additional fields.

This makes ArrayProperty ambiguous for the following arrayType values
* ByteProperty
* ObjectProperty
* ArrayProperty
* StructProperty

Fields
* Int32 count - how many elements of arrayType follow
* for 1..count
    * Value area of a Property with the type arrayType