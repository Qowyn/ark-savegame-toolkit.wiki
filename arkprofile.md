# ArkProfile

This fileformat contains the following sections in exactly this order
* Header
* Object list
* Additional Data (properties + other data)

## Header

Fields
* Int32 version - always 1 for this version

## Object list

Fields
* Int32 count - always 1
* For 1..count
    * Object object

## Additional Data

Contains a single chunk of data, propertiesOffset is an offset from the beginning of this file into this section.

Content of this chunk
* List of properties, terminated by a "None" property
* Int32 zero - 0
* Possibly additional data, depending on structGuid