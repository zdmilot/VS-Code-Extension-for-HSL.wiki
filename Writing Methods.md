The Hamilton Standard Language is written in text format, and is organized into [statements](Syntax#statements), [blocks](Syntax#translation-units) consisting of related sets of statements, [functions](Functions), one [method](#method), and [comments](Syntax#comments). Within a statement, use [variables](Data Types#declaring-variables), immediate data such as strings and numbers, and expressions.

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

A function is a collection of HSL statements. Functions can take any number of arguments and return a scalar value of type [variable](Data Types#type-descriptions), [string](Data Types#type-descriptions) or [sequence](Data Types#type-descriptions) or an aggregate value of type [variable](Data Types#type-descriptions), [string](Data Types#type-descriptions), [sequence](Data Types#type-descriptions), [dialog](Data Types#type-descriptions), [object](Data Types#type-descriptions), [timer](Data Types#type-descriptions), [event](Data Types#type-descriptions) or [file](Data Types#type-descriptions) (go to [Returning a value](Functions#returning-a-value) for more information).

The following example shows the [definition of a function](Functions#creating-own-functions), which consists of a block of six statements.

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

### Block Scope for Declarations

Local declarations must be at the top of their **current code block** (`{ ... }`).

- At function level, declare locals before statements in the function body.
- If you need temporary locals later, create a nested block and declare them at the top of that inner block.

```csharp
function ReadSomething()
{
    variable strLine;
    file f;

    strLine = f.ReadString();

    {
        variable intReadResult;
        variable blnSkipRow;
        variable strCheck;
        // use temporary locals only in this block
    }
}
```

```csharp
function ReadSomething()
{
    variable strLine;
    file f;

    strLine = f.ReadString();
    variable intReadResult;  // invalid: declaration after statements in same block
}
```

Use inner braces to limit scope, reduce name collisions, and keep the surrounding function namespace clean. See [Declaring Variables](Data Types#declaring-variables) for the full rule.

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

A [statement](Syntax#statements) consists of one or more items and symbols on a line. A semicolon terminates a statement.

```csharp
count = 5;
barcodeStr = "12345";
```

A group of statements that is surrounded by braces { } is called a block. Blocks of statements are used, for example, in functions and conditionals.

### Comments

An HSL [comment](Syntax#comments) is written in one of the following ways:

The `/*` (slash, asterisk) characters, followed by any sequence of characters (including new lines), and closed by `*/`, define a multi-line comment.

The `//` (two slashes) characters, followed by any sequence of characters. A new line not immediately preceded by a backslash terminates this form of comment. Therefore, it is commonly called a single-line comment.

```csharp
barcodeStr = "12345";

/*
This is a multi-line comment that explains the preceding code statement.
The statement assigns a value to the barcodeStr variable. The value, which is contained between the quotation marks, is called a literal. A literal explicitly and directly contains information; it does not refer to the information indirectly. (The quote marks are not part of the literal.)
*/
```

### Assignments and Equality

The equals sign (=) is used to indicate the action of assigning a value. For example, a statement could read `count = 5;`, meaning that "Assign the value 5 to the variable `count`," or "`count` takes the value 5." If two values are compared to determine whether they are equal, use a pair of equals signs (==). This is discussed in detail in [controlling program flow](Controlling Program Flow).

### Expressions

An expression is something that a person can read as a Boolean or numeric expression. Expressions contain symbol characters like "+" rather than words like "added to". Any valid combination of values, variables, operators, and expressions constitutes an expression.

`index = index + 1;`

---

## Method Organization Best Practices

### Comments

Using comments is a basic requirement for organization and clarity. Use comments to separate and explain each section in a method so a non-programmer can follow the flow.

- Make major section comments visually distinct when possible (for example separators or framing characters).
- Trace most section-level comments to the log file.
- Keep explanatory programmer-only comments (for complex math, sequence manipulation, and file logic) untraced when appropriate.
- Add a header comment at the beginning of a method or sub-method library with a short description and version history.
- Write comments in English for international distribution (local-language duplicates can be added if needed).

### Grouping

Grouping helps organize large methods by collapsing related blocks (for example variable declarations or barcode logic).

- Use grouping for long or complex sections.
- Differentiate groups consistently (for example by icon conventions used by your team).
- Treat grouping as complementary to comments, not a replacement.

### Naming Labware, Sequences, and System Decks

Default deck names are often unclear. Rename assets so method steps and logs remain readable.

- Prefer descriptive labware names such as `SourcePlate96_01` over auto-generated names.
- Remove unused sequences to reduce clutter.
- For custom sequences and variables, follow [Data Types - Naming Conventions](Data Types#naming-conventions).
- If a system deck belongs to one method, use the method name plus `_layout`.
- If a system deck supports multiple methods, name it after the process plus `_layout`.

### Sub-Methods and Libraries

Break long workflows into sub-methods to improve readability and maintenance.

- Keep top-level workflow readable by extracting repeated or complex blocks.
- Use libraries for reusable capabilities across methods.
- Follow detailed limits and conventions in [Writing Libraries - Design Guidelines](Writing Libraries#design-guidelines).

### User Dialogs

User dialogs strongly influence runtime usability.

- Start from standard templates and keep text/icons clear.
- Size dialogs and fonts for readability at the operating station.
- Group related inputs/outputs visually.
- When dialogs are chained, provide a back-navigation option where feasible.
- Consider ASW standard dialogs when required functionality is unavailable in custom dialogs, or when high standardization is required.
- For long methods, use status-style dialogs to expose progress to operators.

### File Handling

Use defensive file handling to prevent runtime interruptions and data loss.

- Copy input files and process the copy rather than the original.
- Write outputs first to a local reliable path (for example Hamilton LogFiles path), then copy to network/final destinations.
- Ensure output directories have confirmed read/write permissions.
- For file command failures, implement user-facing recovery paths with clear retry/cancel messaging.
- Integrate explicit runtime handling patterns from [Understanding User-Defined Error Handling](Runtime Errors#user-defined-runtime-error-handling).