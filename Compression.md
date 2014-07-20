#Overview

<p>The Sims 4 uses two different compression algorithm, i.e., the DEFLATE compression and traditional DBPF compression.</p>

##DEFLATE Compression
<p>The input stream has several header indicating that it uses DEFLATE algorithm. Most common ones are 0x78DA and 0x7801. The latter one uses less effective algorithm. After two bytes, the standard DEFLATE library can handle the rest of the stream.</p>

<p>NOTE: The compression flag of each entry index has nothing to do with the type of compression. You should read the first two bytes and tell the library which one to use.</p>

##Traditional DBPF Compression
<p>The idea behind the compression is to reuse previously decoded strings. For example, if the word "heureka" occurs twice in a file, the second occurrence would be encoded by pointing to the first, thus lowering the size of the file.</p>
<p>The compression is done by defining control characters that tell three things: </p>

1. How many characters of plain text that follow should be appended to the output.
2. How many characters should be read from the already decoded text (and appended to the output)
3. Where to read the characters from in the already decoded text. 

<p>Thus, the algorithm to decompress these files goes like this: </p>

<p>Read the header, which is formatted like so:</p>
<pre>
 Offset 00 - 0xFB
 Offset 01 - Compression type (0x10 | [0x40] | [0x80])
 Offset 02 - Uncompressed Size of file (4 bytes if type contains 0x80, otherwise 3 bytes)
</pre>

<p>After the header (Offset 5 or 6, depending on the compression type flags) is the start of the actual compressed file data, which is handled like so:</p>
<pre>
 { 
 	- Read the next control character. 
 	- Depending on the control character, read 0-3 more bytes that are a part of the control character.
 	- Inspect the control character.  From this, find out ''how many'' characters should be read and ''where from''.
 	- Read 0-''n'' characters from source and append them to the output. (''n'' being the "how many" data from above)
 	- Copy 0-''n'' characters from somewhere in the output to the end of the output. (''n'' in this case is the 
 } 
</pre>

###Control Characters

<p>There are 4 types of control characters. These are used with different restrictions on how many characters that can be read and from how far behind these can be read. The following conventions are used to describe them:</p>

<strong>CC length</strong>
<ul>
<li>Length of control character.</li>
</ul>
<strong>Num plain text</strong>
<ul>
<li>Number of characters immediately after the control character that should be read and appended to output.</li>
</ul>
<strong>Num to copy</strong>
<ul>
<li>Number of chars that should be copied from somewhere in the already decoded output and added to the end of the output.</li>
</ul>
<strong>Copy offset</strong>
<ul>
<li>Where to start reading characters when copying from somewhere in the already decoded output.</li>
<li>This is given as an offset from the current end of the output buffer, i.e. an offset of 0 means that you should copy the last character in the output and append it to the output. And offset of 1 means that you should copy the second-to-last character.</li>
</ul>
<strong>byte0</strong>
<ul>
<li>first byte of control character.</li>
</ul>
<strong>Bits</strong>
<ul>
<li>Bits of the control character.</li>
<ul>
<li>p - num plain text</li>
<li>c - num to copy</li>
<li>o - copy offset</li>
<li> - identifier.</li>
</ul>
</ul>

<p>Note: It can sometimes be confusing when a control character states that you should copy for example 10 characters 5 steps from the end of the output. Clearly, you cannot read more than 5 characters before you reach the end of the buffer. The solution is to read and write one character at the time. Each time you read a character you copy it to the end thereby increasing the size of the output. By doing this, even offset 0 is possible and would result in duplicating the last character a number of times. This is utilized by the compression to recreate repeating text, for example bars of repeating dashes.</p>

###0x00 - 0x7F

<pre>
 CC length: 2 bytes
 Num plain text: byte0 & 0x03
 Num to copy: ( (byte0 & 0x1C) &gt; &gt; 2) + 3
 Copy offset: ( (byte0 & 0x60) &lt; &lt; 3) + byte1 + 1
</pre>

<pre>
 Bits: 0oocccpp oooooooo
 Num plain text limit: 0-3
 Num to copy limit: 3-11
 Maximum Offset: 1023
</pre>

###0x80 - 0xBF

<pre>
 CC length: 3 bytes
 Num plain text: ((byte1 & 0xC0) &gt; &gt; 6 ) & 0x03
 Num to copy: (byte0 & 0x3F) + 4
 Copy offset: ( (byte1 & 0x3F) &lt; &lt; 8 ) + byte2 + 1
</pre>
<pre>
 Bits: 10cccccc ppoooooo oooooooo
 Num plain text limit: 0-3
 Num to copy limit: 4-67
 Maximum Offset: 16383
</pre>

###0xC0 - 0xDF

<pre>
 CC length: 4 bytes
 Num plain text: byte0 & 0x03
 Num to copy: ( (byte0 & 0x0C) &lt; &lt; 6 )  + byte3 + 5
 Copy offset: ((byte0 & 0x10) &lt; &lt; 12 ) + (byte1 &lt; &lt; 8 ) + byte2 + 1
</pre>

<pre>
 Bits: 110occpp oooooooo oooooooo cccccccc
 Num plain text limit: 0-3
 Num to copy limit: 5-1028
 Maximum Offset: 131071
</pre>

###0xE0 - 0xFB
<p>This is the simplest form of control character. The only thing it does is tell how many plain text characters follow. <br>The formula for this is: (C - 0xDF) * 4.<br> Thus a value of 0xE0 means that you should read 4 characters of plain text and append to the output.</p>
<pre>
 CC length: 1 byte 
 Num plain text: ((byte0 & 0x1F) &lt; &lt; 2 ) + 4
 Num to copy: 0 
 Copy offset: -  
</pre>
<pre>
 Bits: 111ppppp 
 Num plain text limit: 4-112 (Multiples of 4)
 Num to copy limit: 0 
 Maximum Offset: - 
</pre>

###0xFC - 0xFF
<pre>
 CC length: 1 byte 
 Num plain text: (byte0 & 0x03)
 Num to copy: 0 
 Copy offset: - 
</pre>
<pre>
 Bits: 111ppppp 
 Num plain text limit: 3
 Num to copy limit: 0 
 Maximum Offset: -
</pre>

<p>Compressed data MUST end with a code in the range 0xFC to 0xFF.  If the data is an exact fit to the size, 0xFC can be used as a null code.  While community tools properly handle data without the ending byte, Sims 3 will keep reading until it encounters it, usually resulting in a crash.</p>

###Compression Types

<p>In addition to compression tagged as 0x10FB, there are other values that can be orred into the 0x10 byte.</p>
<ul>
<li>0x40 : Sims 3 seems to have two compression and decompression routines.  The coding is identical between them, however data tagged with 0x40 only uses a subset of the available codes, and limits the window to a much smaller size than would otherwise be possible.  If data is written that goes beyond these limits, it will crash Sims 3. (Q: What codes are restricted?  What window size is allowed?)</li>
<li>0x80 : If the uncompressed data is longer than 16mb, the size won't fit in the normal 3 bytes in the header.  Adding 0x80 in to the compression type increases the uncompressed size field to 4 bytes.</li>
</ul>