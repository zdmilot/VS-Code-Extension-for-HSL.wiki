# Special Characters

HSL provides special characters that allow for the inclusion of characters that can't be typed directly into strings. Each of these characters begins with a backslash. The backslash is an escape character used to inform the HSL parser that the next character is special.

| Escape Sequence | Character |
| \n | Line feed (newline) |
| \t | Horizontal tab |
| \' | Single quotation mark |
| \" | Double quotation mark |
| \\ | Backslash |

Notice that since the backslash itself is used as the escape character, it is not possible to type a backslash directly within a string. Precede any backslash characters in a string with a backslash, i.e., type a double backslash (\\)

```csharp
file f;
string mode;
mode = hslWrite;
f.Open("c:\\temp\\test.hsl", mode);
f.WriteString("c:\\temp\\test.hsl");
```