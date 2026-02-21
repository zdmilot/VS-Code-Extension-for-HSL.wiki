This page covers practical HSL syntax: program structure, variable placement rules, comments, special characters, and statement types. For data types and their modifiers, see [[Data Types|Essentials/Data Types]]. For function definitions, see [[Functions|Essentials/Functions]].

---

## HSL Language Overview

HSL (Hamilton Standard Language) is a statically-typed, procedural language designed for laboratory automation. Key characteristics:

| Feature | Description |
|---------|-------------|
| **File extension** | `.hsl` (methods), `.hs_` (libraries), and `.sub` (sub-method files) |
| **Entry point** | `method Main()` - where execution begins |
| **Case sensitivity** | Identifiers are case-sensitive (`myVar` ≠ `MyVar`) |
| **Statement terminator** | Semicolon `;` required after every statement |
| **Code blocks** | Curly braces `{ }` define blocks |
| **Declaration order** | Variables must be declared at the top of their scope |

### Basic Structure

Every HSL program follows this general pattern:

```csharp
// 1. Include directives (import libraries)
#include "HSLExtensions.hsl"

// 2. Global declarations
variable globalCounter;
device ML_STAR("SystemLayout.lay", "ML_STAR", hslTrue);

// 3. Functions and methods
function DoSomething() variable
{
    variable result;
    result = 42;
    return(result);
}

method Main()
{
    variable x;
    x = DoSomething();
    // Your automation code here
}
```

---

## Translation Units

A **translation unit** is a single HSL source file accepted by the parser. It consists of:

1. **Control directives** (`#include`, `#define`, etc.) - must come first
2. **Declarations** (variables, structures, arrays)
3. **Function definitions**

The order matters: control directives → declarations → functions/methods.

```csharp
#include "HSLExtensions.hsl"  // 1. Control directives

variable globalVar;            // 2. Declarations
string globalStr;

function MyFunction()          // 3. Function definitions
{
    // ...
}

method Main()                  // 4. Method (entry point)
{
    // ...
}
```

---

## Control Directives

Control directives are used to control the parser. They generate debug information and the output listing. They can insert files with names into the input stream of the parser, introduce names to the global scope or conditional compile portions of a source file, and generate edit-time data.

| Directive | Description |
| --- | --- |
| `#include cstring` | Inserts the file with the name `cstring` into the input stream of the parser. The current input stream of the parser is stacked and the file with the name `cstring` becomes the new input stream of the parser. The character `eof` brings the paser to close the file with the name `cstring` and to continue the translation with the preceding input stream. Include directives can be nested. The file name specified in cstring can be relative or absolute. The file specified is searched in the following directories in the following sequence:   1. In the same directory of the file that contains the `#include` statement, and then in the directories of whichever files include that file. 2. In the directory that is listed under the registry key Methods. 3. In the directory that is listed under the registry key Library. 4. In the directories that are listed in the PATH environment variable. |
| `#include __filename__ cstring` | Inserts the file with the same name as the file that contains the `#include` statement, but with the extension `cstring` - into the input stream of the parser. Otherwise the directive has the same behavior as the `include` cstring directive. |
| `#define id constant` | Brings the parser to define the indicated name with the appropriate value in the global scope. The name is considered as pre-defined and cannot be used as l-value. |
| `#ifdef id` | The `#ifdef` directive, with `#endif` directive, controls compilation of portions of a translation unit. If the identifier after the `#ifdef` is defined, the line group immediately following the `#ifdef` directive is compiled. Otherwise, the line group immediately following the `#ifdef` directive, up to the matching `#endif` directive, won't be compiled. Each `#ifdef` directive in a translation unit must be matched by a closing `#endif` directive. `#ifdef` directives can be nested. |
| `#ifndef id` | The `#ifndef` directive checks for the opposite of the condition checked by `#ifdef`. If the identifier has not been defined, the condition is true (non-zero). Otherwise, the condition is false (0). Each `#ifndef` directive in a translation unit must be matched by a closing `#endif` directive. `#ifndef` directives can be nested. |
| `#endif` | The `#endif` directive closes a `#ifdef` or `#ifndef` directive. |
| `#pragma once` | Specifies that the file, in which the pragma resides, is only included once per namespace by the Analyze/Parser/Executor. This is especially useful not to share a library among multiple tasks/processes. |
| `#pragma global` | Specifies that the file, in which the pragma resides, is only included once outside of any namespace by the Analyze/Parser/Executor. This is especially useful to share a library among multiple tasks/processes. Remark: A library included in a global library is also global. |
| `debug = number` | **Obsolete.** Control of the debug information, number { 0, 1, 2, 3, 4, 5 }. Each level of the debug information contains all lower levels. 0 no debug information, 1 debug information of memory management, 2 debug information of symbol table management, 3 debug information of syntax tree evaluation during execution, 4 debug information of reduce steps during parsing, 5 debug information of tokens produced during scanning. |
| `echo = number` | **Obsolete.** Control of output listing, number { 0, 1 }. 0 no output listing, 1 output listing. |

### Block Markers

A block marker is a single-line control directive that generates edit-time data of blocks of HSL source code generated by compound steps. It begins with the characters `/*` followed by the characters `{{`, `}}`, `{{{`, or `}}}` and ends with the characters `*/`. The number and string constants accepted between these starting and ending character sequences specify the location (as one-based integral row and column number), the type of the block, the GUID of the pars package stored in the .med file and the CLSID of the compound step that has generated the source code within the block. Block markers should not occupy more than one line and cannot be nested within the same source file. They don't influence the meaning of the program. Control directives (e.g., block markers) are accepted at any scope outside and inside of function bodies. All `//` forms of block markers are equivalent to their corresponding `/*` form. The `/* {{` form of block markers prevents the Analyzer to analyze the specified block during a light parse. The `/* {{{` form of block markers enforces the Analyzer to analyze the specified block even during a light parse.

| Directive | Description |
| --- | --- |
| `/* {{ number cstring cstring */` | The `/* {{` directive, with the `/* }}` directive, groups the lines immediately following the `/* {{` directive up to the following `/* }}` directive within the same source file. Each `/* {{` directive within the same source file must be followed by a closing `/* }}` directive. `/* {{` directives can't be nested within the same source file. |
| `/* }} cstring */` | The `/* }}` directive closes a `/* {{` directive. |

### Conditional Compilation

Use conditional directives to include or exclude blocks of code from a source file based on the definition of a single identifier. Conditional compilation is useful for:

- Selectively including or excluding a source file
- Placing a unique include guard around the contents of an included file
- Creating debug-only code sections

#### Include Guards

Include guards prevent a file from being processed multiple times. There are two approaches:

**Method 1: Manual Include Guard with `#ifndef`**

MyMethod.hsl:
```csharp
#ifndef __utils_hsl__      // Check if not already defined
#include "utils.hsl"       // Include the file
#endif                     // End conditional
```

```csharp
method MyMethod()
{
    //...
}
```

Utils.hsl:
```csharp
#ifndef __utils_hsl__      // Include guard - start
#define __utils_hsl__ 1    // Define the guard symbol

function f()
{
    //...
}

#endif                     // Include guard - end
```

**Method 2: Using `#pragma once`**

A simpler alternative is to use `#pragma once` at the top of the file:

Utils.hsl:
```csharp
#pragma once               // File will only be included once per namespace

function f()
{
    //...
}
```

#### Comparison: `#pragma once` vs Include Guards

| Feature | `#pragma once` | `#ifndef` Guard |
|---------|----------------|-----------------|
| Simplicity | Single line | Requires matching `#endif` |
| Scope | Per namespace | Global symbol |
| Sharing between tasks | Use `#pragma global` | Requires careful naming |
| Compatibility | HSL-specific | C-style, portable |

---

## Variable Declaration Placement

> **CRITICAL:** Variable declarations MUST appear at the **top** of their enclosing scope. This is a compiler requirement that causes runtime errors if violated.

### Rules

1. **All declarations must come first** - before any executable statements in their scope
2. **No declarations inside control blocks** - not inside `if`, `for`, `while`, `loop`, or other nested blocks
3. **Valid scopes:** file level (after `#include`), functions, methods, and namespaces

### Valid Placement

```csharp
#include "HSLExtensions.hsl"  // Control directives first

variable globalVar;            // File-level declarations
string globalStr;

function MyFunction()
{
    variable localVar;         // Function declarations at top
    string localStr;
    timer t;
    
    localVar = 10;             // Executable code comes AFTER declarations
    if (localVar > 5)
    {
        // NO declarations allowed here - inside control block
        localStr = "greater";
    }
}

namespace MyNamespace
{
    variable nsVar;            // Namespace declarations at top
    
    function NsFunction()
    {
        variable funcVar;      // Function declarations at top
        // code...
    }
}
```

### Invalid Placement

```csharp
function BadExample()
{
    variable a;
    a = 10;                    // Executable statement
    variable b;                // ERROR: Declaration after code
    
    if (a > 5)
    {
        variable c;            // ERROR: Declaration inside control block
    }
    
    for (variable i = 0; i < 10; i++)  // ERROR: Declaration in for loop
    {
        // ...
    }
}
```

### Why This Matters

HSL allocates all local variables when entering a function/method. The compiler:
- Expects declarations to be parsed before any executable code
- Cannot handle declarations interleaved with statements
- Will produce a **runtime error** if rules are violated

---

## Comments

Comments are ignored by the parser.

### Single-Line Comments

```csharp
// This is a single-line comment
variable count;  // Inline comment
```

### Multi-Line Comments

```csharp
/* This is a comment */

/*
This is a
multiline comment
*/
```

> **Warning:** Multi-line comments cannot be nested.

```csharp
/* This is a /* nested */ comment */  // ERROR: can't nest comments
```

---

## Special Characters (Escape Sequences)

Use escape sequences for characters that can't be typed directly in strings:

| Escape | Character |
|--------|-----------|
| `\n` | Line feed (newline) |
| `\t` | Horizontal tab |
| `\'` | Single quote |
| `\"` | Double quote |
| `\\` | Backslash |

```csharp
f.Open("c:\\temp\\test.hsl", mode);  // Use \\ for backslash
Trace("Line 1\nLine 2");              // \n for newline
```

---

## Statements

Statements execute sequentially. HSL has five statement types:

| Type | Description |
|------|-------------|
| Simple | Assignments and expressions |
| Compound | `if/else`, loops, blocks |
| Jump | `break`, `return`, `abort`, `pause` |
| Control | Runtime parsing (`<<`) |
| Error Handler | Labeled error handling blocks |

### Simple Statements

Assignments and expression calculations, terminated with `;`

```csharp
v1 = 1;
v2 = v1;
v3 = v1 == v2;
v4 = Sin(v1 + v2);
arr[v1] = (v1 + v2)^2;
point.x = point.y = v1;
```

**String concatenation:**
```csharp
str = "Hello" + " " + "World";
```

**Sequence operations:**
```csharp
seq++;   // Increment current position
seq--;   // Decrement current position
```

### Selection (if/else)

```csharp
if (v2 != 0)
    v3 = v1 / v2;
else
    Trace("Division by zero!");

// With blocks
if (condition)
{
    statement1;
    statement2;
}
else
{
    statement3;
}
```

The `else` binds to the nearest preceding `if`.

### Iteration

**while** - repeats while condition is non-zero:
```csharp
while (v < MAX)
{
    // ...
    v++;
}
```

**for** - initialization, condition, increment:
```csharp
for (v = 0; v < MAX; v++)
{
    // ...
}
```

**loop** - executes exactly N times:
```csharp
loop (12)
{
    // ...
}
```

### Jump Statements

| Statement | Description |
|-----------|-------------|
| `break` | Exit current loop |
| `return` | Exit function (optionally with value) |
| `return(value)` | Exit function returning value |
| `abort` | Terminate program abnormally |
| `pause` | Suspend execution |

```csharp
while (1)
{
    if (MAX <= v)
        break;      // Exit loop
    v++;
}

return(targetSeq);  // Return value from function
```

### Error Handling

**onerror** - set up error handling:

| Statement | Description |
|-----------|-------------|
| `onerror goto label` | Jump to labeled handler on error |
| `onerror resume next` | Continue after error |
| `onerror goto 0` | Disable error handler |

**Error handler pattern:**
```csharp
method Main()
{
    onerror goto UnhandledError;
    // ... code that might error ...
    return;

    UnhandledError:
    {
        err.Clear();
        abort;
    }
}
```

**lock/unlock** - execute without interruption:
```csharp
lock;
onerror goto Unexpected;
ML_STAR.Aspirate();
ML_STAR.Dispense();
onerror goto 0;
unlock;

Unexpected:
{
    unlock;
    // handle error
}
```

### Control Statements (Runtime Parsing)

The `<<` operator is HSL's **runtime parsing operator**. It instructs the HSL runtime to parse and execute an HSL source file dynamically at the point it is encountered during execution. This is fundamentally different from the `#include` directive, which is processed at compile-time by the parser.

| Aspect | `#include` (compile-time) | `<<` (runtime) |
|--------|--------------------------|-----------------|
| **When processed** | During parsing/compilation, before execution begins | During execution, at the exact point the statement is reached |
| **Effect** | Source text is inserted into the parser's input stream as if it were part of the original file | The referenced file is parsed and its definitions (functions, variables) become available for the remainder of execution |
| **Use case** | Libraries, shared headers, include guards | Dynamically loading method logic, conditional imports, late binding of utility files |
| **File resolution** | Searched relative to the including file, then Methods, Library, and PATH directories | Same search order as `#include` |

**Syntax:**
```csharp
<< cstring;
```
Where `cstring` is a string literal or expression that evaluates to the path of an HSL file.

**Example:**
```csharp
method Main()
{
    << "c:\\vector\\methods\\utils.hsl";
    f1();  // Function from utils.hsl now available
}
```

> **Note:** Because the file is parsed at runtime, syntax errors in the referenced file will only be caught when execution reaches the `<<` statement, not during initial compilation.

## Syntax Errors

| Error Name | Description | Example |
| --- | --- | --- |
| Analyzing completed with error | Analyzing completed with errors. In most cases, fixing the errors reported in the code and recompiling will solve the problem. |  |
| Bad argument list | The parser detected an error in the function argument list before the specified symbol. | ```csharp<br>function foo(  // error 1202: error in function argument list before symbol ';'<br>{<br>    variable i;<br>    v = 1;<br>}<br>``` |
| Bad argument name | The parser<br>detected an error in the specified function argument name. | ```csharp<br>function foo(p1, 2p) // error 1205: bad function argument name : number 2<br>{<br>variable v;<br>v = 1;<br>}<br>``` |
| Bad argument statement | The parser detected an error in the function argument statement before the specified symbol. | ```csharp<br>string s1, s2;<br>s1 = "ABCD";<br>s2 = s1.Mid(2,); // error 1211: error in function argument statement before symbol ')'<br>``` |
| Bad array expression | The parser detected an error in the array expression before the specified symbol. | ```csharp<br>variable v, va[];<br>va = v;  // error 1225: error in array expression before symbol ';'<br>``` |
| Bad array size | The parser detected an error in the size of an array before the specified symbol. | ```csharp<br>long a[]; // error 1221: error in array size before symbol ']'<br>``` |
| Bad array type | The parser detected an error in the array type before the specified symbol. | ```csharp<br>function f(varArray[]) // error 1226: bad type of array identifier before varArray<br>{<br>variable index;<br>for (index = 0; index < varArray.GetSize(); index++)<br>varArray[index] = 0;<br>}<br>``` |
| Bad block | The parser detected an error in the block before the specified symbol. | ```csharp<br>method main()<br>begin   // error 1218: error in block before identifier 'begin'<br>variable v;<br>v = 1;<br>end<br>``` |
| Bad constant | The parser detected an error in the specified constant. | ```csharp<br>#define D -1  // error 1227: bad constant : symbol '-'<br>``` |
| Bad event expression | The parser detected an error in the event expression before the specified symbol. | ```csharp<br>event e;<br>e = 0; // error 1231: error in event expression before number 0<br>``` |
| Bad expression | The parser detected an error in the expression before the specified symbol. | ```csharp<br>variable v;<br><br>v = 2*;  // error 1215: error in expression before symbol ';'<br>``` |
| Bad file name | The parser detected an error in the specified file name. | ```csharp<br>method main()<br>{<br>    << utils.hsl; // error 1216: bad file name : identifier 'utils'<br>}<br>``` |
| Bad for expression | The parser detected an error in one of the for-expressions before the specified symbol. | ```csharp<br>for (i = 1; i < 10; +++i) // error 1214: error in for-expression before symbol '+'<br>    a[i] = i;<br>``` |
| Bad function name | The parser detected an error in the specified function name. | ```csharp<br>function 1foo() // error 1203: bad function name : number 1<br>{<br>    variable i;<br>}<br>``` |
| Bad function reference | The parser detected a reference of the method. The method marks the beginning and end of program execution and therefore cannot be referenced. | ```csharp<br>method main()<br>{<br>    Trace("main");<br>}<br><br>function foo()<br>{<br>    main();  // error 1223: bad function reference<br>}<br>``` |
| Bad member declaration | The parser detected an error in the data member declaration of a structure before the specified symbol. | ```csharp<br>struct<br>{<br>    char c;<br>    int x;  // error 1217: error in member declaration before identifier 'int'<br>} s;<br>``` |
| Bad member declaration list | The parser detected an error in the list of data member declarations of a structure before the specified symbol. | ```csharp<br>struct<br>{<br>    LONG i;  // error 1212: error in member declaration list before identifier 'LONG'<br>} s;<br>``` |
| Bad member function name | The parser detected an error in the specified member function name.> | ```csharp<br>string s;<br>s.Rigth(2);  // error 1204: bad member function name : identifier 'Rigth'<br>``` |
| Bad member selection | The parser detected an error in the selection a data member of a structure before the specified symbol. | ```csharp<br>struct<br>{<br>    long a[10];<br>} s;<br>s.[0] = 1;  // error 1210: error in member-selection before symbol '['<br>``` |
| Bad namespace name | The parser detected an error in the specified namespace name. | ```csharp<br>namespace 1A() // error 1228: bad namespace name : number 1<br>{<br>    variable i;<br>}<br>``` |
| Bad number | The parser detected an error in the number before the specified symbol. | ```csharp<br>debug = -1;  // error 1219: bad number before symbol '-'<br>``` |
| Bad object expression | The parser detected an error in the object expression before the specified symbol. | ```csharp<br>object o;<br>o = 0; // error 1229: error in object expression before number 0<br>``` |
| Bad program | The parser detected an error in the structure of the program before the specified symbol. | ```csharp<br>file f;<br>f.Open("worklist.txt", "r"); // error 1220: error in program structure at identifier 'f'<br>method main()<br>{<br>    variable v;<br>    v = 1;<br>}<br>``` |
| Bad sequence expression | The parser detected an error in the sequence expression before the specified symbol. | ```csharp<br>sequence s;<br>s = 0;   // error 1224: error in sequence expression before number 0<br>``` |
| Bad statement | The parser detected an error in the statement before the specified symbol. | ```csharp<br>variable v;<br>v = ;   // error 1206: error in statement before symbol ';'<br>``` |
| Bad string expression | The parser detected an error in string expression before the specified symbol. | ```csharp<br>string s;<br>s = 'a'; // error 1222: error in string expression before number 97<br>``` |
| Bad structure name | The parser detected an error in the specified structure name. | ```csharp<br>struct<br>{<br>    long a[10];<br>} 1s;   // error 1207: bad structure name : number 1<br>``` |
| Bad subscript expression | The parser detected an error in the subscript expression of an array before the specified symbol. | ```csharp<br>method Main()<br>{<br>    variable v;<br>    long a[1];<br>    a[?] = 1;  // error 1209: error in subscript expression before symbol '?'<br>}<br>``` |
| Bad timer expression | The parser detected an error in the timer expression before the specified symbol. | ```csharp<br>timer t;<br>t = 0; // error 1230: error in timer expression before number 0<br>``` |
| Bad variable declaration | The parser detected an error in a declaration of an array or structure tag variable before the specified symbol. | ```csharp<br>long [10];    // error 1201: error in variable declaration before symbol '['<br>struct s<br>{<br>    long 1a; // error 1201: error in variable declaration before number 1<br>};<br>``` |
| Bad variable list | The parser detected an error in the declarations list of variables before the specified symbol. | ```csharp<br>string "A";  // error 1213: error in variable declaration list before string "A"<br>``` |
| Bad variable name | The parser detected an error in the specified variable name. | ```csharp<br>variable v1, 2v; // error 1208: bad variable name : number 2<br>``` |
| Empty statement | The parser detected an empty statement. | ```csharp<br>method main()<br>{<br>    ;  // error 1314: empty statement<br>}<br>``` |
| Handler redefined | The parser detected a handler that appeared before more than one statement in the same function. | ```csharp<br>method Main()<br>{<br>    onerror goto MainError;<br>    DoSomething();<br>    return;<br><br>    MainError :<br>    {<br>        abort;<br>    }<br><br>    MainError :<br>    {<br>        abort;  // error 1326: 'MainError' : handler redefined<br>    }<br>}<br>``` |
| Handler undefined | The parser detected an `onerror goto` label, but the specified handler did not exist in the same function. | ```csharp<br>method Main()<br>{<br>    onerror goto MainError;<br>    DoSomething();<br>    return;<br>} // error 1325: handler 'MainError' was undefined<br>``` |
| Include file not found | The parser could not find the specified include file. | ```csharp<br>#include "c:\\nonexist.hsl" // error 1312: cannot open include file: 'c:\nonexist.hsl'<br>``` |
| Instrument needs a deck layout | The specified instrument needs a deck layout. | ```csharp<br>device d("ML_STAR"); // error 1331: instrument 'ML_STAR' needs a deck layout<br>``` |
| Instrument needs no deck layout | The specified instrument needs no deck layout. | ```csharp<br>device d("vacuumBox.lay"); // error 1332: instrument 'VACUUM_BOX' needs no deck layout<br>``` |
| Instrument not registered | The parser could not find the specified instrument in the registry. | ```csharp<br>device d("nonExistingInstrument");<br>// error 1330: instrument 'nonExistingInstrument' not registered<br>``` |
| Integer divide by zero (1) | # Integer divide by zero<br><br>The parser detected an integer divided by zero (0). | ```csharp<br>method main()<br>{<br>    variable v;<br>    v = 1 / (2-2); // error 1323: integer divide by zero<br>}<br>``` |
| Internal error | The parser failed to recover the parser's internal state following the detection of a syntax error in the program. In most cases, fixing the errors reported in the code and recompiling will solve the problem. |  |
| L-value is an array identifier | The parser detected a data reference that is an array. | ```csharp<br>method main()<br>{<br>    variable v;<br>    long i[5];<br>    i = 5;  // error 1321: 'i' : l-value is an array identifier<br>}<br>``` |
| L-value is not a structure identifier (1) | # L-value is not a structure identifier<br><br>The parser detected a data reference that isn't a structure. | ```csharp<br>method Main()<br>{<br>variable i;<br>struct s<br>{<br>long x;<br>};<br>    i.x = 5; // error 1319: 'i' : l-value is not a structure identifier<br>}<br>``` |
| L-value is not an array identifier (1) | # L-value is not an array identifier<br><br>The parser detected a data reference that isn't an array. | ```csharp<br>method main()<br>{<br>    variable i;<br>    i[3] = 5; // error 1320: 'i' : l-value is not an array identifier<br>}<br>``` |
| L-value is structure identifier | The parser detected a data reference that is a structure. | ```csharp<br>method main()<br>{<br>    variable v;<br>    struct<br>    {<br>        long i;<br>    } s;<br>    s = 0;  // error 1322: 's' : l-value is a structure identifier<br>}<br>``` |
| Layout file not found | The parser could not find the specified layout file. | ```csharp<br>device d("nonExistingLayoutFile.lay", "ML_STAR", hslTrue);<br>// error 1328: cannot open layout file: 'nonExistingLayoutFile.lay'<br>``` |
| Lexer string buffer overflow | The constant string exceeds the Lexer's string buffer. Split the string into smaler pieces. |  |
| Missing assignment | The parser expected an assignment to appear before the specified symbol. | ```csharp<br>debug 1;  // error 1103: missing '=' before number 1<br>``` |
| Missing closing brace | The parser expected a closing brace to appear before the specified symbol. |  |
| Missing closing bracket | The parser expected a closing bracket to appear before the specified symbol. | ```csharp<br>long a [10;  // error 1109: missing ']' before symbol ';'<br>``` |
| Missing closing parenthesis | The parser expected a closing parenthesis to appear before the specified symbol. | ```csharp<br>function foo()<br>{<br>    return (1;  // error 1105: missing ')' before symbol ';'<br>}<br>``` |
| Missing comma or closing parenthesis | The parser expected a comma or a closing parenthesis to appear before the specified symbol. | ```csharp<br>function foo(p1, p2  // error 1110: missing ',' or ')' before symbol '{'<br>{<br>variable v;<br>v = 1;<br>}<br>``` |
| Missing comma or semicolon | The parser expected a comma or a semicolon to appear before the specified symbol. | ```csharp<br>variable v1 v2;  // error 1111: missing ',' or ';' before identifier 'v2'<br>``` |
| Missing opening brace | The parser expected an opening brace to appear before the specified symbol. | ```csharp<br>struct s long a;};  // error 1106: missing '{' before symbol 'long'<br>``` |
| Missing opening bracket | The parser expected an opening bracket to appear before the specified symbol. | ```csharp<br>long a 10];  // error 1108: missing '[' before number 10<br>``` |
| Missing opening parenthesis | The parser expected an opening parenthesis to appear before the specified symbol. | ```csharp<br>method main )  // error 1104: missing '(' before symbol ')'<br>{<br>    variable i;<br>    v = 1;<br>}<br>``` |
| Missing period | The parser detected that there is missing a period before the specified symbol. Ensure that the method contains a period before the symbol and compile again. | ```csharp<br>device d("SystemDeckLayout.lay", "ML_STAR", hslTrue);<br>d Plate1.GetCount(); // error 1101: missing '.' before identifier 'Plate1'<br>``` |
| Missing semicolon | The parser expected a semicolon to appear before the specified symbol. | ```csharp<br>string posId, labId;<br>posId = "A1"  /* error 1102: missing ';' before identifier 'labId' */<br>labId = "Plate2";<br>``` |
| Missing statement | The parser expected a statement to appear before the specified symbol. | ```csharp<br>method main()<br>{<br>    variable v;<br>    ?   // error 1112: missing statement before symbol '?'<br>}<br>``` |
| Must return a value | The specified function<br>must return a value. | ```csharp<br>function f(timer t) variable<br>{<br>    t.SetTimer(2);<br>    t.WaitTimer(hslFalse);<br>} // error 1339: function 'f' must return a value<br>``` |
| Name too long | The specified name is too long. Enter a shorter name.<br><br>Names cannot be longer than 255 characters (including any [[namespace|Essentials/Data Types#namespaces]] qualifiers). |  |
| Nested comments | The parser detected nested comments. | ```csharp<br>/*<br>A<br>/* B */      // error 1306: can't have nested comments<br>C<br>*/<br>``` |
| Nested function definition | Function definitions cannot be nested. | ```csharp<br>function f0()<br>{<br>    Trace("+f0");<br>    function f1() // error 1305: can't have nested function definitions<br>    {<br>        return;<br>    }<br>    return;<br>    Trace("-f0");<br>}<br>``` |
| No method | The method keyword marks the beginning and end of program execution. A HSL program must have one method.<br><br>The method cannot have arguments. | ```csharp<br>function main()<br>{<br>    Trace("main");<br>}<br>// error 1309: no method<br>``` |
| Not a data member | The parser detected a data reference that isn't a data member of the calling object. | ```csharp<br>device d("SystemDeckLayout.lay", "ML_STAR", hslTrue);<br>method main()<br>{<br>    sequence s;<br>    s = d.Plate; // error 1318: 'Plate' : not a data member<br>}<br>``` |
| Not a member function | The parser detected a function reference that isn't a member function of the calling object. | ```csharp<br>string s;<br>s.IStr(1);  // error 1316: 'IStr' : not a member function<br>``` |
| Not an l-value | The parser detected a left operand that is not an l-value. | ```csharp<br>#define d1 1<br>#define d2 "a"<br>#define d3 'a'<br>method Main()<br>{<br>    d1 = 2;   // error 1324: 'd1' : not an l-value<br>    d2 = "b";  // error 1324: 'd2' : not an l-value<br>    d3 = 'b';  // error 1324: 'd3' : not an l-value<br>}<br>``` |
| Not schedulable | The specified statement is not schedulable. |  |
| Obsolete statement | The specified statement is obsolete. |  |
| Parser token buffer overflow | The Parser runs out of memory for the state stack. |  |
| Private function reference | The specified private function cannot be referenced outside of its definition file. | ```csharp<br>private function f() void<br>{<br><br>}<br>// File B.hsl:<br>#include "A.hsl"<br>function g() void<br>{<br>    f(); // error 1343: private function 'f' cannot be referenced outside of its definition file<br>}<br>``` |
| Private object reference | The specified private object cannot be referenced outside of its definition file. | ```csharp<br>private variable v;<br>// File B.hsl:<br>#include "A.hsl"<br>function f() void<br>{<br>    v; // error 1342: private object 'v' cannot be referenced outside of its definition file<br>}<br>``` |
| Redefined formal parameter | The specified identifier has already been defined as a formal parameter. | ```csharp<br>function foo(variable v, variable v) // error 1304: redefinition of formal parameter 'v'<br>{<br>}<br>``` |
| Redefined identifier | The specified identifier has already been declared. A variable must be specified once in a declaration before it can be used.<br><br>The following examples illustrate this error:<br><br>```csharp<br>{<br>    variable s;<br>    sequence s;         // error 1303: identifier 's' has already been defined<br>}<br><br>function foo(variable v) // error 1303: identifier 'v' has already been defined<br>{<br>    variable v;<br>}<br>``` |  |
| Redefined method | The method keyword marks the beginning and end of program execution. An HSL program must have exactly one method. | ```csharp<br>method A()<br>{<br>    Trace("A");<br>}<br><br>method B()<br>{<br>    Trace("B");<br>}   // error 1310: method has already been defined<br>``` |
| Redefined workflow | The workflow keyword marks the beginning and end of program execution. An HSL program can have at most one workflow. | ```csharp<br>workflow A()<br>{<br>    Trace("A");<br>}<br>workflow B()<br>{<br>    Trace("B");<br>}    // error 1340: workflow has already been defined<br>``` |
| Skipped block intitialization | The initialization of a block is skipped by an onerror goto statement. | ```csharp<br>method Main()<br>{<br>    onerror goto a;<br>    IStr("a");<br>    if (0)<br>    {<br>        a:<br>        {<br>            Trace("a");<br>        } // error 1334: initialization of block is skipped by onerror goto 'a'<br>    }<br>}<br>``` |
| Syntax error (1) | # Syntax error<br><br>The parser could not determine the meaning of an expression or statement within the source program.<br><br>The parser detected the syntax error at the specified line. | ```csharp<br>var v;  // error 1001: syntax error<br>method Main()<br>{<br>    v = 1;<br>}<br>``` |
| Syntax error before | The parser could not determine the meaning of an expression or statement within the source program.<br><br>The parser detected the syntax error at the specified line before the specified symbol. | ```csharp<br>method Main()<br>{<br>    variable v;<br>    v = 1 0; // error 1002: syntax error before number 0<br>}<br>``` |
| Too few arguments | The parser detected a function or an initialization of an object with too few arguments. |  |
| Too many arguments | The parser detected a function or an initialization of an object with too many arguments. | ```csharp<br>method main(arg) // error 1315: 'main' : too many arguments<br>{<br>    variable v;<br>    v = 1;<br>}<br>``` |
| Type mismatch (1) | # Type mismatch<br><br>The parser detected a mismatch between the types of an actual and the corresponding formal initializer of a variable. | ```csharp<br>string s(1); // error 1327: type mismatch<br>``` |
| Type mismatch in formal parameter | The parser detected a mismatch between the types of an actual and the corresponding formal parameter of a function. | ```csharp<br>function f(timer t) void<br>{<br>    // ...<br>}<br>method M() void<br>{<br>    variable v;<br>    f(v); // error 1337: type mismatch in formal parameter 1 of function 'f'<br>}<br>``` |
| Type mismatch in return value | The parser detected a mismatch between the types of the return value of a function declaration and the corresponding function definition. | ```csharp<br>function f();<br>function f() void  // error 1338: type mismatch in return value of function 'f'<br>{<br>}<br>``` |
| Undeclared identifier | The specified identifier was not declared. A variable must be specified in a declaration before it can be used.<br><br>Tips<br><br>* Make sure the identifier name is spelled correctly.<br>* Make sure the identifier is using the correct upper- and lowercase letters. | ```csharp<br>method main()<br>{<br>i = 0;  // error 1302: 'i' undeclared identifier<br>}<br>``` |
| Unexpected end of file | The parser detected an unexpected end of the file. | ```csharp<br>method main()<br>{<br>    Trace("main ");<br>    // error 1311: unexpected end of file found<br>``` |
| Unterminated character constant | The parser detected an unterminated character constant. | ```csharp<br>variable c;<br>c = 'a;  // error 1307: unterminated character constant<br>``` |
| Unterminated string | The parser detected an unterminated string. | ```csharp<br>string s;<br>s = "a;  // error 1308: unterminated string<br>``` |
| Wrong member function | The parser detected a function reference that is not a member function of the calling object. | ```csharp<br>string s;<br>s.Close();  // error 1317: 'Close' : wrong member function<br>``` |


