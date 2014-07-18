##0x034AEECB - CASP
```
DWORD version
DWORD offset bytes to tgilist count (position + 8)
DWORD preset count?

BYTE[] count of string
For byte[] 
	name of item

FLOAT catalog priority

BYTE[23]

DWORD Count1
For Count1
	DWORD
	
DWORD[3]
BYTE
DWORD[3]
WORD

BYTE Count2
For Count2
	DWORD
	
DWORD[2]

BYTE Count3
For Count3
	WORD
	"00 00 00 01 00 00 00 00 00 20 00 00 00 80 00 00"
	BYTE Count4
	For Count4
		BYTE index into tgilist
		

BYTE[10] More indices into tgilist

BYTE Count of TGIs in the TGIlist
For Count of TGIs
	QWORD Instance
	DWORD Group
	DWORD Type
```