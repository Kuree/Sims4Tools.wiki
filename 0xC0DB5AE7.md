#0xC0DB5AE7
<pre>
 WORD
 DWORD

 DWORD Count1
 String of length Count1

 DWORD Count2
 String of length Count2

 QWORD IID of the "Object Tuning" xml
 5 (no count field) of
   DWORD = "04 00 00 00"
   QWORD IID
   DWORD TID
   DWORD GID
   (Typically of MODL, RIG, FTPT etc)
   
 DWORD Count2
 For Count2
   DWORD
   
 DWORD Count of string
 String

 FLOAT Price
 
 WORD Count3
 For Count3
   DWORD entry type
   DWORD position in resource
</pre>

Entry Types
<pre>
BE AE 72 21 SHORT
94 83 D0 DC FLOAT

</pre>