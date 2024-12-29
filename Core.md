The MTCT container format consists of a header, table of codecs, followed by encoded binary data.
The binary data is encoded in a scheme similar to TLV (Type, Length, Value) where the data consists of records that define the contained vlaue.
Records are encoded as CodecId, TypeID, Length, Value and Guard (CTLVG).

Overall, the header asserts the type of data contained and any appriorate flags. The codec table contains the codecs utilised within this format, and specifies the layout of associated records. Records contain the binary data, encoded in the "CTLVG" format.

`[Header -> CodecEntries...] -> [Record... -> EoS]`

Note that this format is **not** an interface description language, where records contain fundamental data types describing a data structure.
While a codec can implement something similar to this, the expectation is that records contain pre-defined data structures

These terms are defined as such:
| Term | Description |
| --- | --- |
| Codec | An external specification defining how the contents of a record is interpreted |
| Type | Defines the type of content within a record |
| Value/ Content | The binary contents of the record, which only the associated codec can correctly interpret |
| Guard | A NULL byte corresponding to the end of a record |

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
They also define the format of a record, varying the length of TypeID and Length, allowing records to contain more data.

| Bits | Field | Description |
| --- | --- | --- |
| 8 | Length | Length of the entry (exluding Length and Guard) |
| 8 | CodecID | Unique ID of the Codec |
| 4 | TypeIDBytes| Amount of bytes in the TypeID |
| 4 | LengthBytes| Amount of bytes in the Length |
| 32-512 | CodecName | Ascii string (4-64 characters) |
| 8 | Guard | Null byte (0x00) |

### Reserved CodecIDs
Some CodecIDs are reserved.
Currently, CodecID 0xFF is reserved for indicated EoS.

# Record
Each record contains binary data which can be interpreted by the associated codec.
This association is accomplished with an ID, which consists of the CodecID and TypeID.
The CodecID establishes the association to a codec, and the TypeID established what is contained within the record.
The value is preceeded by a Length, and followed by a Guard (Null byte).

Note that the length of TypeID and Length varies depending on the Codec entry, from 1 to 8 bytes.
CodecId, TypeID, Length, Value and Guard. If Length is zero, then no Guard is present.

| Bits | Field | Description |
| --- | --- | --- |
| 8 | CodecID | Associated Codec |
| 8-64 | TypeID | The type of data contained |
| 8-64 | Length | The length of the Value |
| Var | Value | |
| 8 | Guard | Null byte (0x00) |

### Reserved TypeIDs
Some TypeIDs may be reserved in the future.