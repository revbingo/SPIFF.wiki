## Datatypes

Execution of any datatype instruction calls the notifyData() method on EventListeners.  All datatype instructions must be followed by a variable name for this piece of data.  Custom datatypes can be defined using the .datatype instruction.

<table>
<tr><td><b>Type</b></td><td><b>Description</b></td><td><b>Java type</b></td></tr>
<tr><td>byte</td><td>Reads a single byte.</td><td>byte</td></tr>
<tr><td>byte(<i>expression</i>)</td><td>Reads a single byte and errors if it does not match the value evaluated by <i>expression</i>.  This can also be used for short,int,long,float,double,ubyte,ushort and uint types. <i>expression</i> is any valid numeric expression e.g. short(0xCAFE), int(9000000), byte(numOfCols - 3)</td><td>byte</td></tr>
<tr><td>short</td><td>Reads two bytes</td><td>short</td></tr>
<tr><td>int</td><td>Reads four bytes</td><td>int</td></tr>
<tr><td>float</td><td>Reads four bytes as a floating point number</td><td>float</td></tr>
<tr><td>long</td><td>Reads eight bytes</td><td>long</td></tr>
<tr><td>double</td><td>Reads eight bytes as a floating point number</td><td>double</td></tr>
<tr><td>ubyte</td><td>Reads a single byte and treats as an unsigned value</td><td>short</td></tr>
<tr><td>ushort</td><td>Reads two bytes and treats as an unsigned value</td><td>int</td></tr>
<tr><td>uint</td><td>Reads four bytes and treats as an unsigned value</td><td>long</td></tr>
<tr><td>bits(<i>n</i>)<td>Reads <i>n</i> bits from the file. If <i>n</i> is not a multiple of 8, moves to start of the next byte</td><td>boolean[<i>n</i>]</td></tr>
<tr><td>bytes(<i>n</i>)<td>Reads <i>n</i> bytes from the file. This is useful to pass raw bytes to a receiver without any other conversion</td><td>byte[<i>n</i>]</td></tr>
<tr><td>string</td><td>Reads bytes from the file until a null byte (0x00) and creates a string using the default encoding (as given by <code>Charset.defaultCharset()</code>). Strings are always trimmed to remove excess whitespace</td><td>String</td></tr>
<tr><td>string(<i>ENCODING</i>)</td><td>Reads bytes from the file until a null byte (0x00) and creates a string using the specified encoding</td><td>String</td></tr>
<tr><td>string(<i>n</i>)</td><td>Reads <i>n</i> bytes from the file and creates a string using the default encoding</td><td>String</td></tr>
<tr><td>string(<i>n</i>,<i>ENCODING</i>)</td><td>Reads <i>n</i> bytes from the file and creates a string using the specified encoding</td><td>String</td></tr>
<tr><td>string("<i>str</i>")</td><td>Reads sufficient bytes from the file to match the specified string using the default encoding.  An exception is thrown if the expected string is not matched</td><td>String</td></tr>
<tr><td>string("<i>str</i>",<i>ENCODING</i>)</td><td>Reads sufficient bytes from the file to match the specified string using the specified encoding. An exception is thrown if the expected string is not matched</td><td>String</td></tr>
</table>

## Execution control

<table>
<tr><td><b>Instruction</b></td><td><b>Description</b></td></tr>
<tr><td>.if(<i>expr</i>) { <i>block...</i> }</td><td>Evaluates <i>expr</i> as a boolean, and executes the block if true</td></tr>
<tr><td>.else { <i>block...</i> } </td><td>When used after an .if instruction, specifies instructions to be executed if </i>expr</i> evaluates to false</td></tr>
<tr><td>.repeat(<i>expr</i>) { <i>block...</i> }</td><td>Repeats the block <i>expr</i> number of times</td></tr>
<tr><td>.jump <i>expr</i></td><td>Jumps to the byte position in the file specified by <i>expr</i>, regardless of the current position</td></tr>
<tr><td>.skip <i>expr</i></td><td>Skips <i>expr</i> bytes in the file relative to the current position</td></tr>
<tr><td>.set <i>varName</i> <i>expr</i></td><td>Creates a variable <i>varName</i> and sets its value to <i>expr</i></td></tr>
<tr><td>.mark <i>varName</i></td><td>Creates a variable <i>varName</i> and sets its value to the current byte position in the file</td></tr>
<tr><td>.define(<i>blockName</i>) { <i>block...</i> }</td><td>Defines, but does not execute, a block of instructions with the name <i>blockName</i></td></tr>
<tr><td>.include <i>blockName</i></td><td>Executes the block defined by <i>blockName</i> at this point in the file</td></tr>
<tr><td>.group(<i>groupName</i>)</td><td>Logically partitions data into a group.  Calls the notifyGroup() method on EventListeners</td></tr>
<tr><td>.datatype <i>typeName</i> <i>typeClass</i></td><td>Defines a new datatype <i>typeName</i> that is implemented by the specified fully qualified class name.  The class must be a subclass of com.revbingo.spiff.datatypes.Datatype.  If .datatype instructions are used, they must be the first instructions in the adf file.</td></tr>
</table>

## Options

<table>
<tr><td><b>Option</b></td><td><b>Description</b></td><td><b>Possible values</b></td></tr>
<tr><td>.setorder</td><td>Sets the endianness of the file</td><td>LITTLE_ENDIAN<br/>BIG_ENDIAN</td></tr>
<tr><td>.setencoding</td><td>Sets the default encoding to be used for decoding strings</td><td>US-ASCII<br/>UTF-8<br/>UTF-16BE<br/>UTF-16LE</td></tr>
</table>

## ClassBindingEventListener

Construct a listener and populate it from a file:
```java
ClassBindingEventListener<MyClass> listener = new ClassBindingEventListener<MyClass>(MyClass.class);
BinaryParser parser = new BinaryParser(listener):
parse.parse(new File("theAdfFile"), new File("theBinaryFile"));
MyClass result = listener.getResult();
```
Listener options:

<table>
<tr><td>listener.isStrict(<i>boolean</i>)</td><td>If true, the parser will throw an exception if a suitable binding cannot be found for a field.  If false, the parser will ignore unbound fields</td></tr>
<tr><td>listener.setSkipUnboundGroups(<i>boolean</i></td><td>If true, the listener will ignore any data within groups that do not have a matching binding.  If false, the listener will continue to try and bind data to the current context, even if the containing group could not be bound</td></tr>
</table>