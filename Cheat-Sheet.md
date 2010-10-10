## Datatypes

<table>
<tr><td><b>Type</b></td><td><b>Description</b></td><td><b>Java type</b></td></tr>
<tr><td>byte</td><td>Reads a single byte</td><td>byte</td></tr>
<tr><td>short</td><td>Reads two bytes</td><td>short</td></tr>
<tr><td>int</td><td>Reads four bytes</td><td>int</td></tr>
<tr><td>long</td><td>Reads eight bytes</td><td>long</td></tr>
<tr><td>ubyte</td><td>Reads a single byte and treats as an unsigned value</td><td>short</td></tr>
<tr><td>ushort</td><td>Reads two bytes and treats as an unsigned value</td><td>int</td></tr>
<tr><td>uint</td><td>Reads four bytes and treats as an unsigned value</td><td>long</td></tr>
<tr><td>bits(<i>n</i>)<td>Reads <i>n</i> bits from the file. If <i>n</i> is not a multiple of 8, moves to start of the next byte</td><td>boolean[<i>n</i>]</td></tr>
<tr><td>string</td><td>Reads bytes from the file until a null byte (0x00) and creates a string using the default encoding</td><td>String</td></tr>
<tr><td>string(<i>ENCODING</i>)</td><td>Reads bytes from the file until a null byte (0x00) and creates a string using the specified encoding</td><td>String</td></tr>
<tr><td>string(<i>n</i>)</td><td>Reads <i>n</i> bytes from the file and creates a string using the default encoding</td><td>String</td></tr>
<tr><td>string(<i>n</i>,<i>ENCODING</i>)</td><td>Reads <i>n</i> bytes from the file and creates a string using the specified encoding</td><td>String</td></tr>
<tr><td>string("<i>str</i>")</td><td>Reads sufficient bytes from the file to match the specified string using the default encoding.  An exception is thrown if the expected string is not matched</td><td>String</td></tr>
<tr><td>string("<i>str</i>",<i>ENCODING</i>)</td><td>Reads sufficient bytes from the file to match the specified string using the specified encoding. An exception is thrown if the expected string is not matched</td><td>String</td></tr>
</table>

## Options

<table>
<tr><td><b>Option</b></td><td><b>Description</b></td><td><b>Possible values</b></td></tr>
<tr><td>.setorder</td><td>Sets the endianness of the file</td><td>LITTLE_ENDIAN<br/>BIG_ENDIAN</td></tr>
<tr><td>.setencoding</td><td>Sets the default encoding to be used for decoding strings</td><td>US-ASCII<br/>UTF-8<br/>UTF-16<br/>UTF-16LE</td></tr>
</table>