The MTCT container format consists of a header, table of codecs, followed by encoded binary data.
The binary data is encoded in a scheme similar to TLV (Type, Length, Value) where the data consists of records that define the contained vlaue.
Records are encoded as CodecId, TypeID, Length, Value and Gaurd (CTLVG).

Note that this format is **not** an interface description language, where records contain fundamental data types describing a data structure.
While a codec can implement something similar to this, the expectation is that records contain pre-defined data structures

These terms are defined as such:
**CodecID** - An ID belonging to an existing codec defined within the header file.
**TypeID** - The ID of the type, belonging to the preceeding codec.
**Length** - The length of the Value in bytes.
**Value/Content** - The binary contents of the record, which only the associated codec can correctly interpret.
**Gaurd** - A NULL byte corresponding to the end of a record.

All data is stored as little endian. However, the Value of a record's endianness is technically up to the discretion of the associated codec.

# Header
The header consists of a magic number, a version, and flags.

| Bits | Field | Description |
| --- | --- | --- |
| 32 | MagicByte | Fixed length ascii string ("MCTC") |
| 16 | Version | Currently unused (0) |
| 16 | Flags | Currently unused |
| 16 | CodecEntries | Amount of codec entries in the table |

# Codec Table
The codec table contains all required codecs to interpret the file.
They are encoded as entry length, CodecID, TypeID length, Length length, and name.

| Bits | Field | Description |
| --- | --- | --- |
| 8 | Length | Length of the entry (exluding this field) |
| 8 | CodecID | Unique ID of the Codec |
| 4 | TypeIDBytes| Amount of bytes in the TypeID |
| 4 | LengthBytes| Amount of bytes in the Length |
| 32-512 | CodecName | Ascii string (4-64 characters) |
| 8 | Guard | Null byte (0x00) |

# Record
Each record contains binary data which can be interpreted by the associated codec.
This association is accomplished with an ID, which consists of the CodecID and TypeID.
The CodecID establishes the association to a codec, and the TypeID established what is contained within the record.
The value is preceeded by a Length, and followed by a Guard (Null byte).

Note that the length of TypeID and Length varies, from 1 to 8 bytes.
CodecId, TypeID, Length, Value and Gaurd

| Bits | Field | Description |
| --- | --- | --- |
| 8 | CodecID | Associated Codec |
| 8-64 | TypeID | The type of data contained |
| 8-64 | Length | The length of the Value |
| Var | Value | |
| 8 | Gaurd | Null byte (0x00) |
