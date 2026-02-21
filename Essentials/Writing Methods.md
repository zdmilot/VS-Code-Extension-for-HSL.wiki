# Writing Methods

The Hamilton Standard Language is written in text format, and is organized into [statements](https://example.com), [blocks](https://example.com) consisting of related sets of statements, [[functions|Essentials/Functions]], one [method](https://example.com), and [comments](https://example.com). Within a statement, use [[variables|Essentials/Variables]], immediate data such as strings and numbers, and expressions.

The following diagram shows the general structure of an HSL program:

```csharp
#include "Utils.hsl"     // control directives

variable v1, v2;         // global declarations
timer t1, t2;
file f1, f2;

function f()             // function definitions
{
    //...
}

function g()
{
    //...
}

method myMethod()        // "main" program
{
    //...

    if (f() == 0)
    {
        //...
        Trace("f failed\n");
    }
    if (g() == 0)
    {
        //...
        Trace("g failed\n");
    }
    //...
    return;
}
```

### Method

The method marks the beginning and end of program execution. Every HSL program must have exactly one method (a function characterized with the keyword `method`). The method:

- Can call other functions
- Does not take any arguments
- Does not return a value
- Cannot be called from within the program
- A `return` statement in the method terminates the program

```csharp
method myMethod()    // program start
{
    //...
    return;          // program end
}
```

The following example shows a complete method definition:

```csharp
device Ml_Star("SystemDeckLayout.lay", "ML_STAR", hslTrue);  // Global variable declarations

method myMethod                 // Method keyword followed by method name
() // No formal arguments allowed
{
    variable vol, currentPos;  // Local variable declarations
    vol = 10;                  // HSL statements
    Initialize();
    TipPickUp();
    for (currentPos = Ml_Star.SourceA.SetCurrentPosition(1);
        currentPos != 0;
        currentPos = Ml_Star.SourceA++)
    {
        Aspirate();
        Dispense();
    }
    TipEject();
    Ml_Star.StandardTips++;
}   // Method body
```

### Functions

A function is a collection of HSL statements. Functions can take any number of arguments and return a scalar value of type [`variable`](https://example.com), [`string`](https://example.com) or [`sequence`](https://example.com) or an aggregate value of type [`variable`](https://example.com), [`string`](https://example.com), [`sequence`](https://example.com), [`dialog`](https://example.com), [`object`](https://example.com), [`timer`](https://example.com), [`event`](https://example.com) or [`file`](https://example.com) (go to [[Returning a value|Essentials/Returning a Value]] for more information).

The following example shows the [definition of a function](https://example.com), which consists of a block of six statements.

```csharp
function TrimLeadingZeros    // Function keyword followed by function name
(string barcode)             // Formal arguments
{
    variable index, length; // Variable declarations
    string null;
    null = "0";             // HSL statements
    length = barcode.GetLength();
    for (index = 0; index < length; index++)
        if (null.Compare(barcode.Mid(index, 1)) != 0)
            break;
    return(IVal(barcode.Mid(index,length)));
}   // Function body
```

---

## Tracing

Tracing is essential for debugging and support. While some instrument functions are traced automatically, many programming tasks require manual tracing.

### What to Trace

Always trace the following:

- **Variables** - especially computed values
- **Comments** - section separators and milestones
- **Sequences** - when made or sorted during runtime
- **Arrays** - contents and modifications
- **Sub-method names** - entry and exit points

### Tracing Techniques

Make traces more visible by tracing multiple variables in one command and using special characters as separators:

```csharp
Trace("========================================");
Trace("Sample Count: ", intSampleCount, " | Volume: ", fltVolume, " | Plate: ", strPlateName);
Trace("========================================");
```

### Trace Modes

Use different trace modes for different purposes:

| Mode | Use Case |
|------|----------|
| **Standard** | Normal runtime logging |
| **Debug** | Detailed troubleshooting (produces many log entries) |

Debug mode is helpful for development but should be disabled for routine use to avoid excessive log file entries.

### Comments and Tracing

Most comments should be traced to the log file, especially those that separate different sections in a method. However, comments that explain code to other programmers (math operations, sequence manipulation, complex file handling) do not need to be traced.

### Statements

A [statement](https://example.com) consists of one or more items and symbols on a line. A semicolon terminates a statement.

```csharp
count = 5;
barcodeStr = "12345";
```

A group of statements that is surrounded by braces { } is called a block. Blocks of statements are used, for example, in functions and conditionals.

### Comments

An HSL [comment](https://example.com) is written in one of the following ways:

The `//` (slash, asterisk) characters, followed by any sequence of characters (including new lines), followed by the characters.

The `//` (two slashes) characters, followed by any sequence of characters. A new line not immediately preceded by a backslash terminates this form of comment. Therefore, it is commonly called a single-line comment.

```csharp
barcodeStr = "12345";

//
This is a multi-line comment that explains the preceding code statement.
The statement assigns a value to the barcodeStr variable. The value, which is contained between the quotation marks, is called a literal. A literal explicitly and directly contains information; it does not refer to the information indirectly. (The quote marks are not part of the literal.)
*/
```

### Assignments and Equality

The equals sign (=) is used to indicate the action of assigning a value. For example, a statement could read `count = 5;`, meaning that "Assign the value 5 to the variable `count`," or "`count` takes the value 5." If two values are compared to determine whether they are equal, use a pair of equals signs (==). This is discussed in detail in [[controlling program flow|Essentials/Controlling Program Flow]].

### Expressions

An expression is something that a person can read as a Boolean or numeric expression. Expressions contain symbol characters like "+" rather than words like "added to". Any valid combination of values, variables, operators, and expressions constitutes an expression.

`index = index + 1;`