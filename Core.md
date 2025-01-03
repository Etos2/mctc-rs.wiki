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

| Bits | Field | Description |
| --- | --- | --- |
| 8 | Length | Length of the entry (exluding Length and Guard) |
| 16 | CodecID | Unique ID of the Codec |
| 32-512 | CodecName | Ascii string (4-64 characters) |
| 8 | Guard | Null byte (0x00) |

### Reserved CodecIDs
Some CodecIDs are reserved.
Currently, CodecID 0xFFFF is reserved for indicating EoS.

# Record
Each record contains binary data which can be interpreted by the associated codec.
This association is accomplished with an ID, which consists of the CodecID and TypeID.
The CodecID establishes the association to a codec, and the TypeID established what is contained within the record.
The value is preceeded by a Length, and followed by a Guard (Null byte).

Note that length is 32 bits, and data exceeding ~4.3 GB will need to be separated into chunks. Codecs should be able to handle chunking even if other data from other codecs is inserted inbetween. It is recommended to keep data under the threshold to enable recursive records (e.g. a codec implements compression on records belong to other codecs).

| Bits | Field | Description |
| --- | --- | --- |
| 8-72 | CodecID | Associated Codec (prefix varint) |
| 8-72 | TypeID | The type of data contained (prefix varint) |
| 8-72 | Length | The length of the Value (prefix varint) |
| Var | Value | |
| 8 | Guard | Null byte (0x00) |

Note that the ID and length fields use a prefix varint, an encoding for a variable size integer. The first 8 bits encode the length via trailing zeros, guarded by a high bit. The bits left-most to the guard hold data. This byte is then followed by the rest of the bytes required to store the integer.

| Length | Capacity | Bits |
| --- | --- | --- |
| 0 | 7 bits | XXXXXXX1 |
| 1 | 14 bits | XXXXXX10 |
| 2 | 21 bits | XXXXX100 |
| 3 | 28 bits | XXXX1000 |
| 4 | 35 bits | XXX10000 |
| 5 | 42 bits | XX100000 |
| 6 | 49 bits | X1000000 |
| 7 | 56 bits | 10000000 |
| 8 | 64 bits | 00000000 |

### Reserved TypeIDs
Some TypeIDs may be reserved in the future.