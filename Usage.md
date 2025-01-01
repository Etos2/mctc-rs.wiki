The Multiple Codec TLV Container is easy to use. Overall, you have to push the name of your codec into the codec table alongside an ID. The ID and Name must **not** match any other codecs present in the file, remember to read the codec table first before pushing your own codec. Additionally, ensure that your chosen CodecID is not reserved (e.g. 0xFFFF is reserved for EoS).

Records consist of a CodecID, TypeID, Length, Value and Gaurd. To push a new record into a stream, push the respective CodecID, TypeID (discussed below), Length, binary data and finally a null byte (0x00) into the stream.

TypeIDs are used to indicate what type of binary data is contained within the binary blob. How you use this depends on your use case. If you are pushing different data structures into the stream, then each datastructure can be distinguished by a unique TypeId. TypeIDs can also be used to vaguely describe the contents of a binary blob, for example it could be used to denote if an array consists of different string encodings (UTF8, Unicode, etc).

You can also wrap other records within your own data. If you're writing a generic wrapper (say a compression codec), then you must store the CodecId, TypeId, and Length in order to correctly recreate the data. 

# Writing your own specification
Your specification should at minimum indicate *what* TypeID represents. For example:

| Type | Example Field | Description |
| --- | --- | --- |
| 0x00 | Header | Describes any state/ properties of your codec |
| 0x01 | A | Some datastructure |
| 0x02 | B | Another datastructure |
| 0x03 | Image(RGB) | RGB data, prefixed with length + height |
| 0x04 | Image(RGBA) | RGBA data, prefixed with length + height |