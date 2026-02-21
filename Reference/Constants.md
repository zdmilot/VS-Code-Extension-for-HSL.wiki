# Constants

Integer and floating point constants can be used in accordance with the ANSI C standard. Character strings in double quotes and simple quotes are allowed. Unsigned types for constants are not supported.

There are different types of constants. Each constant has a data type.

```csharp
constant :
    number
    cstring
```

### Integer constant

An integer constant consists of a sequence of numbers (unsigned). It is interpreted decimal. If the sequence begins with 0x, it is interpreted hexadecimal. An integer constant has the type long of the ANSI C standard. The implementation-dependent range of the type long is defined in the standard header file <limits.h>.

Floating point constant:

A floating point constant consists of an integral section, a decimal point, a decimal fraction, the character E and an integral exponent with optional sign. Integral section and decimal fraction are sequences of numbers. Either the digits before the decimal point (the integer portion of the value) or the digits after the decimal point (the fractional portion) can be omitted, but not both. Either the decimal point or the exponent beginning with E can be missing (however, not both). A floating point constant has the type double of the ANSI C standard. The implementation-dependent range of the type double is defined in the standard header file <float.h>.

### Character constant

A character constant is a sequence of one or more characters, enclosed in simple quotes. The empty sequence is permitted. Character constants may contain neither the character ' nor be of several lines. In order to represent this and other specific characters, the following representations can be used:

| Meaning | Escaped character |
| --- | --- |
| new line | \n |
| horizontal tab | \t |
| backslash | \\ |
| single quotation mark | \' |
| double quotation mark | \" |
| bell (alert) | \a |
| backspace | \b |
| formfeed | \f |
| carriage return | \r |
| vertical tab | \v |
| ASCII character in decimal notation | \ddd |
| ASCII character in hexadecimal notation | \xhh |

### String constant

A string constant is a sequence of characters enclosed in double quotes. The empty sequence is permitted. In order to represent newline and double quotes in constant character strings, the same representations as in character constants must be used.

### Examples

valid:

```csharp
-1
0x1A
172
1.5
1.523E-1
'a'
'ab'
"This is a \n multiline text "
"\"This is a text in double qoutes\""
```

invalid:

```csharp
.5 // error: missing integer part
1.523E-1.5 // error: exponent not an integer
1.5 E 2   // error: space before(after) character E
""Text"" // error: double quotes in character string
```