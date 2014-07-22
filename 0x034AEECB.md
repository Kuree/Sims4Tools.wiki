#CASP
<pre>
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
   --Decode Notes:  On Clothing Items:
  OFFSET : TGI Type pointed to
      00 : 0x015A1849 GEOM
      01 : NULL
      02 : NULL
      03 : 0x3453CF95 RLE2 Texture
      04 : 0x3453CF95 RLE2 Bumpmap??
      05 : NULL
      06 : 0xAC16FBEC UNKN List of GEOMs
      07 : NULL
      08 : NULL
      09 : 0xBA856C78 RLES Specular??

BYTE Count of TGIs in the TGIlist
For Count of TGIs
	QWORD Instance
	DWORD Group
	DWORD Type
</pre>