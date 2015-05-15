The Tags Datum Index (henceforth called Index) Has a 32 byte header, with two struct arrays following.
The first array after the header is an array of TagClasses arranged in groups of three in a hierarchical list of class -> parent class -> base class. When there is no parent or base class the TagClass entry is nulled.

# Header
_32 bytes_

| Offset | Label					  | Type           |
|--------|----------------------------|----------------|
|  0x00  |  Address to Classes array  |		Int32	   |
|  0x04  |  Classes array length	  |		Int32	   |
|  0x08  |  Address to Tags array	  |		Int32	   |
|  0x0C  |  Scenario				  |		TagIdent   |
|  0x10  |  Match-Globals			  |		TagIdent   |
|  0x14  |  ~unknown				  |		Int32	   |
|  0x18  |  Tags array length		  |		Int32	   |
|  0xC0  |  'sgat'					  |		char[4]	   |