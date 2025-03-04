The MTCT container format consists of a header, table of codecs, followed by encoded binary data.
The binary data is encoded in a scheme similar to TLV (Type, Length, Value) where the data consists of records that define the contained vlaue.
Records are encoded as CodecId, TypeID, Length, Value and Guard (CTLVG).

Overall, the header asserts the type of data contained and any appriorate flags. The codec table contains the codecs utilised within this format, and specifies the layout of associated records. Records contain the binary data, encoded in the "CTLVG" format.

`[Header -> CodecEntries...] -> [Record... -> EoS]`

Note that this format is **not** an interface description language, where records contain fundamental data types describing a data structure.
While a codec can implement something similar to this, the expectation is that records contain pre-defined data structures

## Terms
| Term | Description |
| --- | --- |
| Codec | An external specification defining how the contents of a record is interpreted |
| Type | Defines the type of content within a record |
| Value/ Content | The binary contents of the record, which only the associated codec can correctly interpret |
| Guard | A NULL byte corresponding to the end of a record |

## Prefix Varint
Note that the ID and length fields use a prefix varint, an encoding for a variable size integer. The first 8 bits, known as the tag, encode the length via trailing zeros, guarded by a high bit. The bits left-most to the guard hold data. This byte is then followed by the rest of the bytes required to store the integer.
The bytes column is inclusive of the tag byte.

| Bytes | Capacity | Bits |
| --- | --- | --- |
| 1 | 7 bits | XXXXXXX1 |
| 2 | 14 bits | XXXXXX10 |
| 3 | 21 bits | XXXXX100 |
| 4 | 28 bits | XXXX1000 |
| 5 | 35 bits | XXX10000 |
| 6 | 42 bits | XX100000 |
| 7 | 49 bits | X1000000 |
| 8 | 56 bits | 10000000 |
| 9 | 64 bits | 00000000 |

# Header
The header consists of a magic number, a version, and flags.

| Bits | Field | Description |
| --- | --- | --- |
| 32 | MagicByte | Fixed length ascii string ("MCTC") |
| 32 | Length | Length of following data (excluding magic bytes and itself but including Guard of final codec entry) |
| 16 | Version | Currently unused (0) |
| 16 | Flags | Currently unused |
| 16 | CodecEntries | Amount of codec entries in the table |

# Codec Table
The codec table contains all required codecs to interpret the file.
The position of the codec in the table is it's ID.
Entries can be empty for lazy deletion, in which case the length is 0x00 and there is no Guard byte.

| Bits | Field | Description |
| --- | --- | --- |
| 8 | Length | Length of the entry (excluding itself and including Guard), can be empty |
| 16 | Version | Incremental version number, higher is newer |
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
| PV | CodecID | Associated Codec (prefix varint) |
| PV | TypeID | The type of data contained (prefix varint) |
| PV | Length | The length of the Value (prefix varint, includes guard) |
| 0-Alot | Value | |
| 8 | Guard | Null byte (0x00) |

### Reserved TypeIDs
Some TypeIDs may be reserved in the future.