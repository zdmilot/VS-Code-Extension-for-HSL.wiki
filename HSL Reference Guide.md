# 1. HSL Programming Language Reference

This guide is a language-focused reference for HSL syntax, semantics, data types, operators, control flow, functions, and object/data-element APIs.

> **Tip:** Use this guide as a reference while coding. Start with [Syntax](#2-syntax), then jump to [Data Types](#3-data-types), [Functions](#6-functions), or [Data Element Functions](#7-data-element-functions) as needed.

# 2. Syntax

This page covers practical HSL syntax: program structure, variable placement rules, comments, special characters, and statement types. For data types and their modifiers, see [[3. Data Types|Data Types]]. For function definitions, see [[6. Functions|Functions]].

---

## HSL Language Overview

HSL (Hamilton Standard Language) is a statically-typed, procedural C/C++-style language designed for laboratory automation. It is the underlying programming language that the **STARline**, **NIMBUS**, and **VANTAGE** platforms are operated from. While you can use HSL to completely program these instruments, it takes considerable effort to write a whole method in HSL directly. HSL is most commonly used to **create libraries**.

**VENUS** is actually a code generator that creates HSL code for you. When you program in VENUS, the Method Editor produces an `.med` file, but at runtime the **Run Engine** (compiler) actually runs the generated HSL file, not the `.med` file directly. The HSL file is compiled (translated into machine-executable form) just before it is run, and this compilation happens every time.

Key characteristics:

| Feature | Description |
|---------|-------------|
| **File extension** | `.hsl` (methods/libraries), `.hs_` and `.hsi` (includes/internal implementation), `.smt` (step module templates), `.stp` (step template parameter bindings), and `.sub` (sub-method files) |
| **Entry point** | `method main()` - where execution begins |
| **Case sensitivity** | Identifiers are case-sensitive (`myVar` ≠ `MyVar`) |
| **Statement terminator** | Semicolon `;` required after every statement |
| **Code blocks** | Curly braces `{ }` define blocks |
| **Declaration order** | Variables must be declared at the top of their scope |

> **Important:** The `.hs_` extension is only a naming convention and does **not** make a file read-only by itself. Read-only behavior is controlled by the metadata footer described below.

### HSL Editor and Compiler

The **HSL Method Editor** is a separate standalone program located at:

```
C:\Program Files (x86)\Hamilton\Bin\HxHslMetEd.exe
```

The editor is essentially a text editor with HSL awareness. In fact, you can write an HSL file using any plain text editor.

Unlike a traditional C/C++ program (where you compile once and then run the compiled binary), an HSL file is compiled just before it is run, and this happens every time you execute the method. The compilation is handled by the **Microlab STAR Run** program (the Run Engine).

### HSL Source File Types

There are two primary HSL file types:

| Extension | Name | Purpose |
|-----------|------|--------|
| `.hsl` | Header / declaration file | Contains function declarations, variable declarations, and the public interface of a library |
| `.hs_` | Source / implementation file | Contains the actual function implementations (the code that makes functions work) |

There are three main reasons for separating declarations from implementations:

1. **Usability**: Another programmer can look at just the header file to understand what functions are available and how to call them, without needing to understand the internal implementation.
2. **Encapsulation**: Helper functions declared in the implementation file are not visible when the header file is included by other code, keeping the public interface clean.
3. **Maintainability**: Splitting declaration from implementation makes the codebase easier to manage and read.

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

## HSL File Footer Metadata (Read-Only and Integrity)

Hamilton-authored HSL-type files commonly carry a metadata footer as the **last line** of the file. For integrity and read-only interpretation, this footer is the authoritative source, not the Windows file read-only attribute.

### Footer Format

```csharp
// $$author=NAME$$valid=V$$time=TIMESTAMP$$checksum=HEXHASH$$length=NNN$$
```

### Footer Fields

| Field | Type | Description |
|-------|------|-------------|
| `author` | string | Account name that last saved the file |
| `valid` | integer (`0` or `1`) | Validation/read-only flag interpreted by Hamilton editors |
| `time` | string | Last-save timestamp, typically `YYYY-MM-DD HH:MM` |
| `checksum` | hex string | Hamilton checksum (CRC-like) for file content above the footer |
| `length` | integer | Internal length indicator used by Hamilton tooling |

### Footer Examples

Hamilton-validated library (read-only):

```csharp
// $$author=ContainerAdministrator$$valid=1$$time=2024-06-14 18:46$$checksum=ab13e496$$length=099$$
```

User-created/editable library:

```csharp
// $$author=walton_s$$valid=0$$time=2014-09-08 09:22$$checksum=2a469957$$length=085$$
```

### Read-Only Behavior

- If the footer contains `$$valid=1$$`, Method Editor opens the file as read-only.
- If the footer contains `$$valid=0$$` (or the footer is missing), the file is editable.
- The OS-level read-only flag and ACLs are separate from this HSL-level editor behavior.

### Checksum Behavior

- `$$checksum=...$$` is generated by Hamilton tools for tamper/change detection.
- Editing file content outside Hamilton tools can invalidate the footer checksum.
- `AddCheckSum()` and `VerifyCheckSum()` are available for checksum-oriented workflows; see [Built-in Library Functions](6. Functions#built-in-library-functions).

### Files Without Footer

Some files may not contain the metadata footer (for example hand-authored files or legacy assets). In that case, Hamilton tooling treats them as editable and there is no Hamilton-native read-only/integrity footer state to evaluate.

### Integrity Verification Workflow

When validating protected system libraries, a practical workflow is:

1. Capture footer fields (`valid`, `checksum`, `author`, `time`, `length`) from a known-good baseline.
2. Compare current footer state against that baseline.
3. Treat any of the following as integrity failures:
    - `valid` changed from `1` to `0`
    - `checksum` changed
    - Footer removed

For these workflows, prioritize HSL footer-bearing file types (`.hsl`, `.hs_`, `.smt`). Non-footer resources (for example binary assets) typically require a separate external hashing strategy when strict integrity tracking is required.

### Footer Parsing Examples

```javascript
const regex = /\$\$author=(.+?)\$\$valid=(\d)\$\$time=(.+?)\$\$checksum=([a-f0-9]+)\$\$length=(\d+)\$\$/;
const match = lastLine.match(regex);
if (match) {
    const author = match[1];
    const valid = parseInt(match[2], 10);
    const time = match[3];
    const checksum = match[4];
    const length = parseInt(match[5], 10);
}
```

```python
import re

pattern = r'\$\$author=(.+?)\$\$valid=(\d)\$\$time=(.+?)\$\$checksum=([a-f0-9]+)\$\$length=(\d+)\$\$'
m = re.search(pattern, last_line)
if m:
    author, valid, time, checksum, length = m.groups()
    valid = int(valid)
```

### Footer Signal Summary

| Indicator | Controls Read-Only? | Useful for Integrity? | Notes |
|-----------|:-------------------:|:---------------------:|-------|
| `.hs_` extension | No | No | Naming convention only |
| `$$valid=1$$` | Yes | Yes | Primary HSL read-only/validation signal |
| `$$checksum=...$$` | No | Yes | Detects content changes |
| Windows read-only attribute | No | No | Not the HSL editor control mechanism |

---

## Translation Units

A **translation unit** is a single HSL source file accepted by the parser. It consists of:

1. **Control directives** (`#include`, `#define`, etc.) - must come first
2. **Declarations** (variables, structures, arrays)
3. **Function definitions**

The order matters: control directives → declarations → functions/methods.

> **Tip:** Keep this order strict in every file to reduce parser errors and make code reviews easier.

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
| `#include cstring` | Inserts the file with the name `cstring` into the parser input stream. The current input stream is stacked, and the file with the name `cstring` becomes the new input stream. When the end of the included file is reached, the parser closes that file and continues translation with the preceding input stream. Include directives can be nested. The file name specified in cstring can be relative or absolute. The file specified is searched in the following directories in the following sequence:   1. In the same directory of the file that contains the `#include` statement, and then in the directories of whichever files include that file. 2. In the directory that is listed under the registry key Methods. 3. In the directory that is listed under the registry key Library. 4. In the directories that are listed in the PATH environment variable. |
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

A block marker is a single-line control directive that generates edit-time data of blocks of HSL source code generated by compound steps. It begins with the characters `/*` followed by the characters `{{`, `}}`, `{{{`, or `}}}` and ends with the characters `*/`. The number and string constants accepted between these starting and ending character sequences specify the location (as one-based integral row and column number), the type of the block, the GUID of the pars package stored in the .med file, and the CLSID of the compound step that generated the source code within the block. Block markers should not occupy more than one line and cannot be nested within the same source file. They do not influence the meaning of the program. Control directives (e.g., block markers) are accepted at any scope outside and inside function bodies. All `//` forms of block markers are equivalent to their corresponding `/*` form. The `/* {{` form of block markers prevents the Analyzer from analyzing the specified block during a light parse. The `/* {{{` form of block markers enforces analysis of the specified block even during a light parse.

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

Use escape sequences for characters that can't be typed directly in strings.

For the complete list (single source of truth), see [Escape Sequences](3. Data Types#escape-sequences) in [[3. Data Types]].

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

**Community Note:** HSL does **not** have a `switch` / `case` statement. Use chained `if` / `else if` blocks instead. Venus 6 added `AND` / `OR` keywords for compound conditions in `if` / `else` statements, but these are Venus-level constructs — in raw HSL, continue to use `&&` and `||`. *(Source: [Venus Feature Requests](https://labautomation.io/t/venus-feature-requests/248), [Venus Questions](https://labautomation.io/t/venus-questions/314))*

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

> **Tip:** Resolve the first reported parser error first. Later errors are often cascading symptoms.

The following table lists all syntax errors that the HSL parser can produce. Each entry includes the error name, a description of the cause, and a code example that triggers the error. The `%s` placeholder in descriptions is replaced with the relevant identifier, character, or string at parse time.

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
| Lexer string buffer overflow | The constant string exceeds the Lexer's string buffer. Split the string into smaller pieces. |  |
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
| Name too long | The specified name is too long. Enter a shorter name.<br><br>Names cannot be longer than 255 characters (including any [namespace](3. Data Types#namespaces) qualifiers). |  |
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
| Skipped block initialization | The initialization of a block is skipped by an onerror goto statement. | ```csharp<br>method Main()<br>{<br>    onerror goto a;<br>    IStr("a");<br>    if (0)<br>    {<br>        a:<br>        {<br>            Trace("a");<br>        } // error 1334: initialization of block is skipped by onerror goto 'a'<br>    }<br>}<br>``` |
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



# 3. Data Types

HSL provides elementary data types for declaring variables and working with data. This page explains the built-in types, how scope and naming affect correctness, and how HSL data types differ from COM automation types.

## At a Glance

If you are new to HSL, read in this order:

1. **Elementary Data Types** - what you can declare
2. **Declaring Variables** - how to declare and initialize correctly
3. **Arrays** - fixed-size vs dynamic arrays and reference behavior
4. **Type Conversion / Number / String / Booleans** - value rules and conversions
5. **Predefined Constants / Reserved Keywords** - names and constants you must not redefine

For quick lookup, jump directly to the section you need.

---

## Scope

Understanding scope is fundamental to HSL programming. Scope determines where a variable can be accessed and how long it exists.

### Types of Scope

| Scope | Description | Example |
|-------|-------------|---------|
| **Local** | Defined within a block; accessible only within that block and enclosed blocks | Variables inside `{ }` |
| **Global** | Defined outside all blocks; accessible anywhere in the file after declaration | Variables at file level |
| **Structure** | Member of a structure; accessible only via `.` operator on structure instance | `struct.member` |

### Local Scope

Variables declared inside a block are local to that block:

```csharp
{
    variable v;
    v = 5;      // v is only accessible here
}
// v is not accessible here
```

### Global Scope

Variables declared outside all functions are global:

```csharp
variable v;      // global

method myMethod()
{
    v = 5;       // accessible in any function
}
```

A local variable can have the same name as a global variable, but they are entirely distinct. Changing one has no effect on the other. Inside the function, only the local version is used.

### Structure Scope

Structure member names are local to their structure:

```csharp
struct s
{
    long i;
};
s.i = 5;        // accessed via . operator
```

### Namespaces

HSL provides a single global namespace, which can cause name clashes. Namespaces solve this by attaching an identifier to names declared inside them.

**Problem - Global name clash:**
```csharp
/* one.hsl */
variable path;

/* two.hsl */
variable path;     // ERROR: clashes with one.hsl
```

**Solution - Using namespaces:**
```csharp
/* one.hsl */
namespace One
{
    variable path;    // becomes One::path
}

/* two.hsl */
namespace Two
{
    variable path;    // becomes Two::path
}
```

Now both files can be used together because `One::path` and `Two::path` are distinct.

> **Note:** Declarations at file scope, outside all namespaces, are members of the global namespace.

#### Nested Namespaces

Namespaces can be nested within other namespaces. Every namespace must appear at file scope or within another namespace:

```csharp
namespace Outer
{
    variable j(6);
    
    namespace Inner
    {
        variable f(9.993);
    }
}

method main()
{
    namespace local { }  // ERROR: not at global scope
}
```

#### Extending Namespaces

A namespace can be split across multiple parts of a translation unit:

```csharp
namespace A
{
    variable i;
    variable j;
}

namespace B
{
    // other declarations
}

namespace A
{
    // extension - adds to namespace A
    function f1();
    function f2(variable i);
}
```

#### Defining Members Outside Namespace

Members can be defined outside their namespace using explicit qualification, but must be declared first:

```csharp
namespace Q
{
    namespace V
    {
        function f();
    }

    function V::f() { }    // OK - f() was declared
    function V::g() { }    // ERROR - g() not yet declared

    namespace V
    {
        function g();
    }
}
```

---

## Naming Rules

Names consist of letters and digits. The first character must be a letter. The underscore (`_`) is considered a letter. HSL is **case-sensitive** (`Counter` ≠ `counter`).

| Rule | Description |
|------|-------------|
| First character | Must be a letter (A-Z, a-z) or underscore (`_`) |
| Subsequent characters | Letters, digits, or underscores |
| Maximum length | 255 characters (including namespace qualifiers) |
| Reserved names | Cannot use keywords or predefined constants |

**Valid names:**
```csharp
var_1
tempVar
_count
Part9
Number_Of_Items
```

**Invalid names:**
```csharp
variable      // ERROR: reserved keyword
1var          // ERROR: starts with a digit
96_nunc_flat  // ERROR: starts with a digit
S&W           // ERROR: & is not a valid character
```

### Undefined Variables

A declared variable without an assigned value is undefined:

```csharp
variable index;
index = index + 1;  // ERROR: index is undefined
```

### Naming Conventions

For consistency and readability, follow this naming format:

```
[scope]_[type]VariableName
```

#### Scope Prefixes

| Scope | Prefix | Description |
|-------|--------|-------------|
| Task-local | `t_` | Visible in the main method and its sub-methods |
| Local | `l_` | Visible only within the sub-method where it was defined |
| Global | `g<Namespace>_` | Visible across methods (use sparingly) |
| Function input | `i_` | Input parameter for functions |
| Function output | `o_` | Output parameter for functions |
| Function in/out | `io_` | Input and output parameter |

#### Type Prefixes

| Type | Prefix |
|------|--------|
| Integer | `int` |
| String | `str` |
| Float | `flt` |
| Boolean | `bln` |
| Object | `obj` |
| Array | `arr` |
| Pipetting Sequence | `seq` |
| Transport Sequence | `trp` |
| File, timer, device handle | `hdl` |
| Other variable types | `var` |

#### Examples

```csharp
t_intProcessedSamples    // Task-local, integer
l_strFilePath            // Local, string
i_fltPipettingVolume     // Function input, float
o_arrSampleBarcodes      // Function output, array
io_seqTips               // Function input and output, sequence
gWorkflow_blnSimulateShaker  // Global, Boolean
l_hdlWorklist            // Local, file handle
```

#### Function Parameter Pattern (Venus-facing)

For function parameters shown in Venus, use the more explicit `x_y_z` pattern:

- `x`: direction (`i`, `o`, `io`)
- `y`: container class (`var`, `arr`, `seq`)
- `z`: descriptive camelCase name

For `var` or `arr` values, begin `z` with the value-type prefix (`int`, `str`, `bln`, `hex`, `flt`) to keep parameter meaning visible at call sites.

Examples:

```csharp
i_var_fltInputVolume
o_arr_strSampleIds
io_seqProcessPositions
```

This parameter pattern is compatible with the broader naming convention above and is recommended when API clarity in Venus function dialogs is important.

#### Best Practices

- Use English for variable names
- Avoid abbreviations unless very common
- Avoid numbers unless they clarify the content
- Prioritize readability and clarity over brevity
- Avoid all caps except for device names like `ML_STAR`
- Keep scope as small as possible; avoid global variables except for sub-method libraries and scheduler methods

### Variable Usage Guidelines

- Use variables for values that repeat or can change; keep fixed values fixed when variability is unnecessary.
- Declare variables at the beginning of the method or local sub-method for quick discovery.
- For long variable lists, organize declarations with grouping/comments in the method editor.
- After declaration, select variables from dropdown lists where available to reduce typographical errors.
- Avoid hidden startup assignments (for example variable-window-only initialization patterns that are not obvious at method start).
- Remove unused variables regularly to reduce confusion and maintenance risk.

---

## Data Types vs Automation Types

HSL has two distinct type systems that serve different purposes:

| Concept | Purpose | Description |
|---------|---------|-------------|
| **Data Types** | HSL's native type system | Built-in types like `variable`, `sequence`, `device`, `timer`, etc. used for declaring variables and objects in HSL code |
| **Automation Types** | COM/OLE interoperability | VT_* types (VT_BSTR, VT_DISPATCH, etc.) that define how HSL maps to external COM objects. See [Automation Types](7. Data Element Functions#automation-types) for the full mapping table |

---

## Elementary Data Types

The following elementary data types are available: `variable`, `sequence`, `string`, `device`, `dialog`, `object`, `timer`, `event`, `file`, `resource`, `error`, `char`, `short`, `long`, `float`, `uchar`, `ushort`, and `ulong`.

The elementary data types are divided into two groups:

| Group | Types | Usage |
|-------|-------|-------|
| **type** | `variable`, `sequence`, `string`, `device`, `dialog`, `object`, `timer`, `event`, `file`, `resource`, `error` | Declared directly as HSL objects and variables |
| **storage** | `char`, `short`, `long`, `float`, `uchar`, `ushort`, `ulong` | Used for user-defined vectors and structures (fixed storage layout) |

---

## Type Descriptions

| Type | Description |
|------|-------------|
| `variable` | A loosely-typed variable that can hold integers, floats, strings, or booleans. The type is determined by the value assigned. |
| `sequence` | A collection of labware positions used for pipetting operations. Has special [element functions](7. Data Element Functions) for iteration. |
| `string` | A sequence of characters enclosed in double quotes. Supports [element functions](7. Data Element Functions). |
| `device` | Represents an instrument (e.g., ML_STAR) and its deck layout. Provides access to sequences and instrument commands. |
| `dialog` | Used for creating input/output dialog boxes to interact with users. |
| `object` | An automation object (COM object) for interacting with external applications and libraries. |
| `timer` | Used to create time delays and schedule events. |
| `event` | Used for thread synchronization between parallel tasks. |
| `file` | Used for reading/writing files (text, CSV, Excel, databases) and serial communications. |
| `resource` | Represents a schedulable resource (e.g., an instrument) in the Scheduler. Has [element functions](7. Data Element Functions) for enabling/disabling units and querying availability. See [[11. Scheduler]] for details. |
| `error` | Represents runtime error information. |

---

## Objects

In HSL, objects are collections of [data elements](7. Data Element Functions#data-elements) and [element functions](7. Data Element Functions). An element function is a function that is a member of an object (e.g., `device.GetSequence("SomeSequence")`), and a data element is a value that is a member of an object (e.g., `device.SomeSequence`).

---

## Declaring Variables

Variables must be declared before using them. Use the type keywords (`variable`, `sequence`, `string`, `device`, `dialog`, `object`, `timer`, `event`, `file`, or `resource`) to declare.

### Declaration Placement and Block Scope

In HSL, declarations must appear at the start of the **current code block** (the current `{ ... }` scope), before statements in that same block.

- File-level declarations are at the start of file/namespace scope.
- Function locals are at the start of the function body block.
- You can introduce a new nested `{ ... }` block inside a function and declare new locals at the top of that inner block.

This means declarations can appear "later" in a function only when they are actually at the start of a **new inner block**.

**Legal: outer block + nested inner block declarations**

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
        // use inner-block temporaries here
    }
}
```

**Illegal: declaration after statements in the same block**

```csharp
function ReadSomething()
{
    variable strLine;
    file f;

    strLine = f.ReadString();
    variable intReadResult;  // invalid in this block
}
```

Nested blocks are often used to limit temporary variable scope, avoid name collisions, and keep the outer block namespace clean.

```csharp
variable count, less, factor;
string barcode;
barcode = "12345";  // string type
count = 5;          // numeric type
less = count < 10;  // Boolean type
factor = 2.71;      // numeric type
```

### Declaration Examples

Elementary types:

```csharp
variable v1, v2, v3[];
sequence q1, q2[];
string s1, s2[];
device d1("SystemDeckLayout.lay", "ML_STAR", hslTrue), d2("SystemDeckLayout.lay", "ML_STAR_2", hslTrue);
dialog g1, g2[];
object o1, o2[];
timer t1, t2[];
event e1, e2[];
file f1, f2[];
```

### Initializers

Initializers specify the initial value for objects using function-style syntax:

| Type | Initializer Description |
|------|------------------------|
| `variable` | One expression resulting in integer, float, or string value |
| `sequence` | No initializer accepted |
| `string` | One expression resulting in a string value |
| `device` | See [Device Initialization](#device-initialization) below |
| `dialog` | One string expression for the dialog title |
| `object` | No initializer accepted |
| `timer` | Two optional strings: timer name and view name |
| `event` | One string expression for the event name (named event) |
| `file` | One string expression for the connection string to data source |
| `type id[]` | One integer expression for the initial array size |

#### Device Initialization

The `device` type has three initialization forms:

**1. No initializer** - Uses deck template from registry:
```csharp
device ML_STAR;
```

**2. One initializer** - Deck layout file or registry key:
```csharp
device ML_STAR("OldStyleLayout.lay");           // Old style (obsolete)
device decklessInstrument("A_DECKLESS_INSTR");  // Registry key
```

**3. Three initializers** (recommended) - System deck layout:
```csharp
device ML_STAR("SystemLayout.lay", "ML_STAR", hslTrue);
device ML_STAR_Ref("", "", hslTrue);  // Reference, assign later
ML_STAR_Ref = ML_STAR;                // Now references ML_STAR
```

> **Note:** Always use the three-initializer form in new methods!

The deck layout file is searched in:
1. Directory of the file containing the declaration
2. Directory under registry key `Methods`
3. Directory under registry key `Library`
4. Directories in the PATH environment variable

### Declaration Modifiers

| Modifier | Description |
|----------|-------------|
| `static` | Name not exported by Analyzer (file-local) |
| `private` | Name not exported unless in the source file supplied to Analyzer |
| `const` | Object cannot be modified after initialization |
| `global` | Object shared system-wide (across processes/tasks in workflows) |

**Community Note — `static` Controls Visibility, Not Lifetime:** Unlike C/C++, the `static` keyword in HSL does **not** control the memory lifetime of a variable. It only controls whether the name is exported by the Analyzer (i.e., whether it is visible outside the file). A `static` variable in HSL is still destroyed when its scope ends — it does **not** persist between function calls. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

```csharp
static variable internalCounter;
const variable MAX_WELLS(96);
global device ML_STAR("SystemLayout.lay", "ML_STAR", hslTrue);
```

> **Note:** When a global object (like a device) is declared repeatedly, all declarations become aliases for the same instance.

### Structures

A structure defines an object with named components of different types:

```csharp
struct point
{
    long x;
    long y;
};
```

Structure members use storage types (`char`, `short`, `long`, `float`, `uchar`, `ushort`, `ulong`) and can include fixed-size arrays:

```csharp
struct sample
{
    long id;
    float concentration;
    char name[32];
};
```

### Vectors (Fixed-Size Arrays)

A vector is an object with a fixed number of items of the same storage type:

```csharp
long arr[10];
float values[100];
```

---

## Arrays

HSL supports two types of arrays: **fixed-size arrays** (vectors) and **dynamic arrays**.

### Fixed-Size Arrays

Fixed-size arrays have a predetermined number of elements and use storage types:

| Storage Type | Description |
|--------------|-------------|
| `char` | Array of signed 8-bit characters |
| `short` | Array of signed 16-bit integers |
| `long` | Array of signed 32-bit integers |
| `float` | Array of floating-point numbers |
| `uchar` | Array of unsigned 8-bit characters |
| `ushort` | Array of unsigned 16-bit integers |
| `ulong` | Array of unsigned 32-bit integers |

```csharp
long arr[10];        // Fixed array of 10 longs
char buffer[256];    // Fixed array of 256 chars
```

### Dynamic Arrays

Dynamic arrays can grow or shrink at runtime and use the main data types:

| Type | Dynamic Array Support |
|------|----------------------|
| `variable` | Yes |
| `sequence` | Yes |
| `string` | Yes |
| `dialog` | Yes |
| `object` | Yes |
| `timer` | Yes |
| `event` | Yes |
| `file` | Yes |
| `device` | **No** - cannot create device arrays |

**Declaring a dynamic array:**
```csharp
string barcodes[];       // Empty dynamic array of strings
variable values[];       // Empty dynamic array of variables
```

**Resizing a dynamic array:**
```csharp
barcodes.SetSize(10);    // Resize to 10 elements
```

### Array Element Functions

| Function | Description |
|----------|-------------|
| `SetSize(n)` | Set array size to n elements |
| `GetSize()` | Get current number of elements |
| `SetAt(index, value)` | Set element at index |
| `GetAt(index)` | Get element at index |
| `AddAsLast(value)` | Add element to end of array |
| `operator[]` | Access element by index |

### Assigning Arrays

Arrays of the same type can be assigned to each other, copying all elements:

```csharp
string barcodes_1[], barcodes_2[];
barcodes_1 = ML_STAR.LoadCarrier();
barcodes_2 = barcodes_1;    // Copy all elements
```

**Note:** Both arrays must be the exact same type. To copy between different types, loop through elements individually.

### Passing Arrays to Functions

Arrays are **always passed by reference**. When a function modifies an array parameter, it modifies the original array:

```csharp
function Trace3DPoint(variable point[])
{
    variable index;
    for (index = 0; index < point.GetSize(); index++)
        Trace("x", IStr(index), " = ", point[index]);
}

variable point[];
point = Get3DPoint();
Trace3DPoint(point);    // Original array can be modified
```

### Returning Arrays from Functions

Functions can return dynamic arrays:

```csharp
function Get3DPoint()
{
    string prompt;
    variable index, point[];
    prompt = "Enter x";
    for (index = 1; index <= 3; index++)
        point.AddAsLast(InputBox(prompt + IStr(index), "Get Input", "i"));
    return point;
}

variable point[];
point = Get3DPoint();
```

### Array Pass-by-Value vs Pass-by-Reference

| Type | Set/Get Elements | Pass to Function |
|------|------------------|------------------|
| `variable` | By value | By reference |
| `sequence` | By value | By reference |
| `string` | By value | By reference |
| `device` | Not allowed | By reference |
| `dialog` | By reference | By reference |
| `object` | By reference | By reference |
| `timer` | By reference | By reference |
| `event` | By reference | By reference |
| `file` | By reference | By reference |

### Array Examples

**Array of strings:**
```csharp
method Main()
{
    variable index, upperBound;
    string barcodes[];

    ML_STAR.Initialize("9f2777b5_cdb5_11d3_809708005ad23dc7");
    barcodes = ML_STAR.LoadCarrier("a41b01f4_d22c_11d3_809b08005ad23dc7");

    upperBound = barcodes.GetSize() - 1;
    for (index = 0; index <= upperBound; index++)
    {
        Trace("barcodes[", index, "] = ", barcodes[index]);
    }
}
```

**Array of timers:**
```csharp
function WaitForMultipleTimers(timer ta[])
{
    variable index;
    for (index = 0; index < ta.GetSize(); index++)
    {
        ta[index].WaitTimer();
        Trace("timer[", IStr(index), "] expired");
    }
}

function SetMultipleTimers(timer timers[], variable timeouts[])
{
    variable index;
    if (timers.GetSize() != timeouts.GetSize())
        return(0);
    for (index = 0; index < timers.GetSize(); index++)
        timers[index].SetTimer(timeouts[index]);
    return(1);
}

method Main()
{
    variable index, timeouts[];
    timer timers[];

    timers.SetSize(10);
    timeouts.SetSize(timers.GetSize());

    for (index = 0; index < timeouts.GetSize(); index++)
        timeouts[index] = 2 * index;

    SetMultipleTimers(timers, timeouts);
    WaitForMultipleTimers(timers);
}
```

### Array Caveats

**Reference types and local scope:** When returning arrays containing references to local objects (`dialog`, `object`, `timer`, `event`, `file`), accessing elements outside the function causes a runtime error:

**This will NOT work:**
```csharp
function f()
{
    timer t;
    timer timerArr[];
    timerArr.AddAsLast(t);    // t is local, will be destroyed
    return(timerArr);
}

method m()
{
    timer timerArr[];
    timerArr = f();
    timerArr[0].SetTimer(10);  // ERROR: timer was destroyed
}
```

**This WILL work:**
```csharp
function f()
{
    timer timerArr[];
    timerArr.SetSize(1);       // Array owns the timer
    return(timerArr);
}

method m()
{
    timer timerArr[];
    timerArr = f();
    timerArr[0].SetTimer(10);  // OK: timer owned by array
}
```

**Key point:** Array elements created by `SetSize()` are owned by the array and persist. Elements added via `AddAsLast()` with local variables reference objects that may be destroyed.

**Community Note — Simulating 2D Arrays:** HSL does **not** support multi-dimensional arrays natively. To simulate a 2D array, use a flat 1D array and calculate indices manually with the formula `index = row * numCols + col`. For example:

```csharp
// Simulate a 3x4 2D array
variable numCols(4);
variable arr[];
arr.SetSize(3 * numCols);
// Set element at row 1, col 2
arr.SetAt(1 * numCols + 2, value);
// Get element at row 2, col 3
variable result;
result = arr.GetAt(2 * numCols + 3);
```

**Community Note — Dictionaries (Key/Value Pairs):** For dynamic key/value storage, use the Dictionary library from HSLExtensions. Dictionaries use the `Scripting.Dictionary` COM object (Microsoft Scripting Runtime). **Important caveats:**
- Dictionaries are **globally scoped** — any code with the dictionary handle can access it, even across libraries.
- Dictionary values can store `variable` types (integers, floats, strings) but **cannot store sequences**.
- There is no built-in `Eval()` function in HSL — you cannot dynamically create variable names at runtime. Use dictionaries instead.
- *(Source: [2D Arrays](https://labautomation.io/t/2d-arrays/852), [Returning a Dictionary](https://labautomation.io/t/returning-a-dictionary/939), [Venus Questions](https://labautomation.io/t/venus-questions/314))*

---

## Type Conversion

Since HSL is loosely-typed, `variable` objects have no fixed type; their type matches their current value. Use these functions to convert between types:

| Function | Description |
|----------|-------------|
| `IStr(value)` | Convert integer to string |
| `FStr(value)` | Convert float to string |
| `IVal(string)` | Convert string to integer |
| `FVal(string)` | Convert string to float |

```csharp
variable start, end;
string text;
start = 1;
end = 10;
text = "Count from " + IStr(start) + " to " + IStr(end);
// Result: "Count from 1 to 10"
```

**Community Note — Additional Type Conversion Functions:** The `HSLStrLib` library provides additional conversion functions beyond the built-in `IStr`/`FStr`/`IVal`/`FVal`:

| Function | Description |
|----------|-------------|
| `StrIVal(string)` | Convert string to integer |
| `StrFVal(string)` | Convert string to float |
| `StrIStr(integer)` | Convert integer to string |
| `StrFStr(float)` | Convert float to string |
| `StrFStrEx(float, precision)` | Convert float to string with specified decimal places |
| `StrHexIStr(integer)` | Convert integer to hexadecimal string |
| `StrAsciiToStr(asciiCode)` | Convert ASCII code to character |
| `StrStrToAscii(string)` | Convert character to ASCII code |

The `HSLExtensions` library (Core namespace) also provides conversion functions. The HSLExtensions library is generally preferred over older libraries because it does **not** require DLL registration — it can be included as pure HSL source. *(Source: [Convert String to Int](https://labautomation.io/t/convert-string-to-int/547), [Convert Boolean to String](https://labautomation.io/t/convert-boolean-to-string/510))*

---

## String Data Type

Strings are delineated by double quotation marks. A string is an object with special [element functions](7. Data Element Functions).

**Valid strings:**
```csharp
"This is a \n multi-line text "
"\"This is a text in double quotes\""
"42"
""    // zero-length string
```

**Invalid strings:**
```csharp
""Text"" // error: double quotes in character string
```

---

## Number Data Type

HSL supports both integer and floating-point numbers.

### Integers

Can be positive, 0, or negative. Represented in decimal (base 10) or hexadecimal (base 16).

Hexadecimal integers use a leading `0x` (lowercase x) and can contain digits 0-9 and letters A-F (case-insensitive). Hexadecimal numbers can be negative but not fractional.

### Floating-Point

Can contain a decimal point, an uppercase `E` for scientific notation, or both.

**Valid numbers:**
```csharp
-1
0x1A              // hexadecimal = 26
010               // decimal 10
172
1.5
1.523E-1          // = 0.1523
0.0001
1E-4              // equivalent to 0.0001
0xff              // hexadecimal = 255
0x37CF            // hexadecimal = 14287
```

**Invalid numbers:**
```csharp
.5                // error: missing integer part
1.523E-1.5        // error: exponent not an integer
1.5 E 2           // error: space before/after E
```

---

## Booleans

HSL does not have a dedicated boolean type. Instead, numeric values are used:
- `0` is considered **false**
- Any non-zero value is considered **true**

### Boolean Constants

HSL provides two predefined constants for boolean values:

| Constant | Value | Meaning |
|----------|-------|---------|
| `hslTrue` | 1 | True |
| `hslFalse` | 0 | False |

**Example:**
```csharp
variable isValid;
isValid = hslTrue;           // Set to true
if (isValid) { /* ... */ }   // Evaluates as true

isValid = hslFalse;          // Set to false
if (!isValid) { /* ... */ }  // Evaluates as true (not false = true)
```

For more information on comparisons, see [[5. Controlling Program Flow|Controlling Program Flow]].

---

## Common Pitfalls

- Always initialize variables before reading them (uninitialized variables are undefined).
- Use `0.5`, not `.5`, for floating-point literals.
- Arrays are passed by reference, so function changes affect the caller.
- Avoid returning arrays that contain references to local objects created with `AddAsLast()`.
- Do not reuse reserved keywords or predefined constants as variable names.

**Community Note — Variable Initialization Determines Type:** When passing a variable to a library function as an output parameter, you **must** initialize it to the correct type beforehand. For example, if a library function outputs a string into a variable, that variable must be initialized as `""` (empty string) before the call — otherwise you may get a `"left hand side of expression is not a number"` runtime error. The HSL runtime does not automatically cast output parameters to the expected type. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

---

## Constants

Integer and floating point constants can be used in accordance with the ANSI C standard. Character strings in double quotes and simple quotes are allowed. Unsigned types for constants are not supported. Constants are either **numbers** (integer or float) or **strings** (in quotes).

### Integer Constants

An integer constant consists of a sequence of numbers (unsigned). It is interpreted as decimal. If the sequence begins with `0x`, it is interpreted as hexadecimal. An integer constant has the type `long` of the ANSI C standard.

### Floating Point Constants

A floating point constant can include a decimal point, an `E` exponent, or both. In HSL examples, an integer part is required before the decimal point (for example, use `0.5` instead of `.5`). The exponent, when present, must be an integer and cannot contain spaces.

### Character Constants

A character constant is a sequence of one or more characters enclosed in single quotes (`'`). The empty sequence is permitted.

### Escape Sequences

To represent special characters in strings and character constants:

| Meaning | Escaped Character |
|---------|------------------|
| New line | `\n` |
| Horizontal tab | `\t` |
| Backslash | `\\` |
| Single quote | `\'` |
| Double quote | `\"` |
| Bell (alert) | `\a` |
| Backspace | `\b` |
| Formfeed | `\f` |
| Carriage return | `\r` |
| Vertical tab | `\v` |
| ASCII (decimal) | `\ddd` |
| ASCII (hex) | `\xhh` |

### Constant Examples

**Valid:**
```csharp
-1
0x1A
172
1.5
1.523E-1
'a'
'ab'
"This is a \n multiline text "
"\"This is a text in double quotes\""
```

**Invalid:**
```csharp
.5            // error: missing integer part
1.523E-1.5    // error: exponent not an integer
1.5 E 2       // error: space before/after E
""Text""      // error: double quotes in character string
```

---

## Predefined Constants

The following constants are built into HSL and do not need to be defined before use. These names are **reserved** and cannot be used as variable names.

### Boolean Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslTrue` | 1 | True |
| `hslFalse` | 0 | False |
| `hslInfinite` | n/a | Infinite time-out value |

### Dialog Button Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslOKOnly` | 0 | Display OK button only |
| `hslOKCancel` | 1 | Display OK and Cancel buttons |
| `hslAbortRetryIgnore` | 2 | Display Abort, Retry and Ignore buttons |
| `hslYesNoCancel` | 3 | Display Yes, No and Cancel buttons |
| `hslYesNo` | 4 | Display Yes and No buttons |
| `hslRetryCancel` | 5 | Display Retry and Cancel buttons |

### Default Button Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslDefButton1` | 0 | First button is default |
| `hslDefButton2` | 256 | Second button is default |
| `hslDefButton3` | 512 | Third button is default |

### Dialog Icon Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslError` | 16 | Error Message icon |
| `hslQuestion` | 32 | Warning Query icon |
| `hslExclamation` | 48 | Warning Message icon |
| `hslInformation` | 64 | Information Message icon |

### Dialog Return Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslOK` | 1 | OK button was selected |
| `hslCancel` | 2 | Cancel button was selected |
| `hslAbort` | 3 | Abort button was selected |
| `hslRetry` | 4 | Retry button was selected |
| `hslIgnore` | 5 | Ignore button was selected |
| `hslYes` | 6 | Yes button was selected |
| `hslNo` | 7 | No button was selected |

### Input Type Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslInteger` | "i" | Input value is an integer |
| `hslFloat` | "f" | Input value is a float |
| `hslString` | "s" | Input value is a string |

### File Mode Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslRead` | "r" | Open for reading (file must exist) |
| `hslWrite` | "w" | Open for writing (creates/overwrites) |
| `hslAppend` | "a" | Open for appending (creates if needed) |

### File Delimiter Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslCSVDelimited` | "," | Comma-delimited (default) |
| `hslTabDelimited` | "\t" | Tab-delimited |
| `hslFixedLength` | "" | Fixed width fields |
| `(custom delimiter)` | `"*"` (example) | Any non-quote character can be used as a delimiter (for example `*`). |
| `hslAsciiText` | "\n" | Newline-delimited |

### File Position Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslCurrent` | 0 | Start at current row (default) |
| `hslFirst` | 1 | Start at first row |
| `hslLast` | 2 | Start at last row |

### Window Style Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslHide` | 1 | Hide window |
| `hslShow` | 2 | Show window at current size/position |
| `hslShowMaximized` | 3 | Show maximized |
| `hslShowMinimized` | 4 | Show minimized |

### Execution Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslSynchronous` | 1 | Block until program terminates |
| `hslAsynchronous` | 2 | Do not block |

### Parser Constants

| Name | Value | Meaning |
|------|-------|---------|
| `HSL_RUNTIME` | (predefined) | Defined at run-time only, not edit-time |
| `HSL_SCHEDULE` | (predefined) | Defined in scheduling/workflow context |
| `HSL_ACTION_METHOD` | (predefined) | Defined in action method context |

#### HSL_RUNTIME Usage

The `HSL_RUNTIME` constant enables faster edit-time parsing by providing stub implementations:

```csharp
#ifndef __HSLMthLib_hsl__
#define __HSLMthLib_hsl__ 1

// Interface (empty stubs for edit-time)
#ifndef HSL_RUNTIME
function MthMin(variable number1, variable number2) {}
function MthMax(variable number1, variable number2) {}
#endif

// Implementation (used at run-time)
#ifdef HSL_RUNTIME
#include "HSLMthLibImpl.hsl"
#endif

#endif
```

### Additional Dialog Button Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslCancelTryContinue` | 6 | Display Cancel, Try Again, and Continue buttons |

### Data Type Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslDate` | "d" | Input value is a date |

### Sequence Position Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslBegin` | (predefined) | Beginning of sequence |
| `hslEnd` | (predefined) | End of sequence |
| `hslByLabwareId` | (predefined) | Access by labware identifier |
| `hslByPositionId` | (predefined) | Access by position identifier |

### Scheduler Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslSchedulingStart` | (predefined) | Use scheduling start time for task activation |
| `hslLatestTaskStart` | (predefined) | Use latest task start time |
| `hslLatestTaskEnd` | (predefined) | Use latest task end time |
| `hslUseDefault` | (predefined) | Use default value for scheduler settings |

### Color Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslWhite` | (predefined) | White color |
| `hslBlack` | (predefined) | Black color |
| `hslGray` | (predefined) | Gray color |
| `hslDarkGray` | (predefined) | Dark gray color |
| `hslRed` | (predefined) | Red color |
| `hslDarkRed` | (predefined) | Dark red color |
| `hslYellow` | (predefined) | Yellow color |
| `hslDarkYellow` | (predefined) | Dark yellow color |
| `hslGreen` | (predefined) | Green color |
| `hslDarkGreen` | (predefined) | Dark green color |
| `hslCyan` | (predefined) | Cyan color |
| `hslDarkCyan` | (predefined) | Dark cyan color |
| `hslBlue` | (predefined) | Blue color |
| `hslDarkBlue` | (predefined) | Dark blue color |
| `hslMagenta` | (predefined) | Magenta color |
| `hslDarkMagenta` | (predefined) | Dark magenta color |

### Serial Communication Constants

#### Parity Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslNoParity` | 0 | No parity |
| `hslOddParity` | 1 | Odd parity |
| `hslEvenParity` | 2 | Even parity |
| `hslMarkParity` | 3 | Mark parity |
| `hslSpaceParity` | 4 | Space parity |

#### Stop Bit Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslOneStopBit` | 0 | One stop bit |
| `hslOne5StopBits` | 1 | 1.5 stop bits |
| `hslTwoStopBits` | 2 | Two stop bits |

#### Handshaking Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslNoHandshaking` | (predefined) | No handshaking |
| `hslXonXoff` | (predefined) | XON/XOFF software handshaking |
| `hslRequestToSend` | (predefined) | RTS/CTS hardware handshaking |
| `hslRequestToSendXonXoff` | (predefined) | Combined RTS/CTS and XON/XOFF |

#### Data Mode Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslBinaryMode` | (predefined) | Binary data mode |
| `hslASCIIMode` | (predefined) | ASCII data mode |

### Timer Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslStoppable` | (predefined) | Timer can be stopped by user |
| `hslNotStoppable` | (predefined) | Timer cannot be stopped by user |
| `hslTimerExpired` | (predefined) | Timer expired normally |
| `hslTimerStopped` | (predefined) | Timer was stopped by user |

### Sound Constants

| Name | Value | Meaning |
|------|-------|---------|
| `hslSoundAlias` | (predefined) | Sound is a system alias |
| `hslSoundFileName` | (predefined) | Sound is a file name |

---

## Working with Files

The `file` type is used for reading and writing data files (text, CSV, Excel, databases) and serial communications. This section provides practical examples of working with files in HSL.

> **Note:** This section is intentionally example-heavy. If your goal is only to learn HSL data types, you can skim this section and revisit it when implementing file/database I/O.

**Design recommendations for custom tables:**

1. Keep data rows consistent so each field aligns in the same column.
2. Add a heading row to avoid manual column naming later.
3. Include a unique key column for row identification.
4. Prefer field names without spaces or special characters.

### Example 1: Microsoft Excel File

Input: Excel file test.xls, table Table1

| FName | LName | PNumber |
|---|---|---|
| Beni | Andenmatten | 255 |
| Rene | Keller | 256 |
| Thomas | Benz | 257 |
| Joerg | Jenal | 413 |
| Linus | Jegher | 257 |

```csharp
method Main()
{
    variable rc(0), row (0);
    variable fname("FName"); // column header, first name
    variable lname("LName"); // column header, last name
    variable pnumber("PNumber"); // column header, phone number

    variable xlsDataSource("test.xls Table1$");
    variable xlsSQLSelect1("SELECT LName FROM [Table1$] WHERE LName LIKE 'J%'");
    variable xlsSQLSelect2("SELECT * FROM [Table1$]");
    file f;

    Trace("+Main");

    // add the LName-column to the record
    rc = f.AddField(lname, lname, hslString);
    Trace("AddField, rc = ", rc);

    // query all last names beginning with J
    rc = f.Open(xlsDataSource, hslAppend, xlsSQLSelect1);
    Trace("Open, rc = ", rc);

    // trace all last names beginning with J
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("lname = ", lname);
    }

    // add the FName-column to the record
    rc = f.AddField(fname, fname, hslString);
    Trace("AddField, rc = ", rc);

    // add the PNumber-column to the record
    rc = f.AddField(pnumber, pnumber, hslInteger);
    Trace("AddField, rc = ", rc);

    // requery all records
    rc = f.Open("", hslAppend, xlsSQLSelect2);
    Trace("Open, rc = ", rc);

    // trace all records
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("pnumber = ", pnumber);
    }

    // add a new record to the address list
    fname = "Stephan";
    lname = "Gieriet";
    pnumber = 300;
    rc = f.WriteRecord();
    Trace("WriteRecord, rc = ", rc);

    // trace all records with phone number 257
    for (row = f.Seek(0, hslFirst, "PNumber = 257");
        row != 0;
        row = f.Seek(0, hslCurrent, "PNumber = 257"))
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("pnumber = ", pnumber);
    }

    // close the file data source
    rc = f.Close();
    Trace("Close, rc = ", rc);

    Trace("-Main");
}
```

Output: Excel file test.xls, table Table1

| FName | LName | PNumber |
|---|---|---|
| Beni | Andenmatten | 255 |
| Rene | Keller | 256 |
| Thomas | Benz | 257 |
| Joerg | Jenal | 413 |
| Linus | Jegher | 257 |
| Stephan | Gieriet | 300 |

### Example 2: Text File

Input: Text file test.txt:
```
"FName","LName","PNumber"
"Beni","Andenmatten",255
"Rene","Keller",256
"Thomas","Benz",257
"Joerg","Jenal",257
```

```csharp
method Main()
{
    variable rc(0), row(0);
    variable fname("FName");    // column header, first name
    variable lname("LName");    // column header, last name
    variable pnumber("PNumber"); // column header, phone number

    variable txtDataSource("test.txt");
    variable txtSQLSelect1("SELECT LName FROM [test#txt] WHERE LName LIKE 'J%'");
    variable txtSQLSelect2("SELECT * FROM [test#txt]");

    file f;

    Trace("+Main");

    // add the LName-column to the record
    rc = f.AddField(lname, lname, hslString);
    Trace("AddField, rc = ", rc);

    // query all last names beginning with J
    rc = f.Open(txtDataSource, hslAppend, txtSQLSelect1);
    Trace("Open, rc = ", rc);

    // trace all last names beginning with J
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("lname = ", lname);
    }

    // add the FName-column to the record
    rc = f.AddField(fname, fname, hslString);
    Trace("AddField, rc = ", rc);

    // add the PNumber-column to the record
    rc = f.AddField(pnumber, pnumber, hslInteger);
    Trace("AddField, rc = ", rc);

    // requery all records
    rc = f.Open("", hslAppend, txtSQLSelect2);
    Trace("Open, rc = ", rc);

    // trace all records
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("pnumber = ", pnumber);
    }

    // add a new record to the address list
    fname = "Stephan";
    lname = "Gieriet";
    pnumber = 300;
    rc = f.WriteRecord();
    Trace("WriteRecord, rc = ", rc);

    // trace all records with phone number 257
    for ( row = f.Seek(0, hslFirst, "PNumber = 257");
        row != 0;
        row = f.Seek(0, hslCurrent, "PNumber = 257"))
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("pnumber = ", pnumber);
    }

    // close the file data source
    rc = f.Close();
    Trace("Close, rc = ", rc);

    Trace("-Main");
}
```

Output: Text file test.txt

```
"FName","LName","PNumber"
"Beni","Andenmatten",255
"Rene","Keller",256
"Thomas","Benz",257
"Joerg","Jenal",257
"Stephan","Gieriet",300
```

### Example 3: Microsoft Jet Database

Input: Microsoft Access data source Nordwind.mdb

Table: Employees

| Employee ID | Last Name | First Name | Title | Birth Date |
|---|---|---|---|---|
| 1 | Davolio | Nancy | Sales Representative | 08.12.48 |
| 2 | Fuller | Andrew | Vice President, Sales | 19.02.52 |
| 3 | Leverling | Janet | Sales Representative | 30.08.63 |
| 4 | Peacock | Margaret | Sales Representative | 19.09.37 |
| 5 | Buchanan | Steven | Sales Manager | 04.03.55 |
| 6 | Suyama | Michael | Sales Representative | 02.07.63 |
| 7 | King | Robert | Sales Representative | 29.05.60 |
| 8 | Callahan | Laura | Inside Sales Coordinator | 09.01.58 |
| 9 | Dodsworth | Anne | Sales Representative | 27.01.66 |

```csharp
method Main()
{
    file f;
    variable fname;  // First Name
    variable lname;  // Last Name
    variable bdate;  // Birth Date
    variable mdbDataSource("\\Temp\\Nordwind.mdb Employees");
    variable accSQLSelect("SELECT * FROM Employees");

    // add the FirstName, LastName and BirthDate-column to the record
    f.AddField("FirstName", fname, hslString);
    f.AddField("LastName", lname, hslString);
    f.AddField("BirthDate", bdate, hslString);

    // query all records
    f.Open(mdbDataSource, hslAppend, accSQLSelect);

    // trace all records
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("bdate = ", bdate);
    }

    // add a new record to the table Employees
    fname = "Beni";
    lname = "Andenmatten";
    bdate = "28.11.63";
    f.WriteRecord();

    // close the data source
    f.Close();
}
```

Output: Table: Employees

| Employee ID | Last Name | First Name | Title | Birth Date |
|---|---|---|---|---|
| 1 | Davolio | Nancy | Sales Representative | 08.12.48 |
| 2 | Fuller | Andrew | Vice President, Sales | 19.02.52 |
| 3 | Leverling | Janet | Sales Representative | 30.08.63 |
| 4 | Peacock | Margaret | Sales Representative | 19.09.37 |
| 5 | Buchanan | Steven | Sales Manager | 04.03.55 |
| 6 | Suyama | Michael | Sales Representative | 02.07.63 |
| 7 | King | Robert | Sales Representative | 29.05.60 |
| 8 | Callahan | Laura | Inside Sales Coordinator | 09.01.58 |
| 9 | Dodsworth | Anne | Sales Representative | 27.01.66 |
| 10 | Andenmatten | Beni |  | 28.11.63 |

### Example 4: Fundamental Microsoft Jet SQL for HSL

This method demonstrates the basic mechanisms of using SQL (Structured Query Language) to work with data in HSL. It covers:

- Retrieving records
- Restricting the result set
- Sorting the result set
- Using aggregate functions
- Updating records in a table
- Grouping records in a result set
- Inserting records into a table
- Deleting records from a table

This method is a good place to start for inexperienced users for querying data with SQL in a database.

Step over the statements in the method and read the comments to learn the most basic and most often used SQL statements. As a data source, the method uses the table shown below.

This table is stored in an ASCII text file, a Microsoft Excel file and a Microsoft Access database. The method demonstrates how to access the table in each of these databases.

Input: Text file FundamentalSQL.txt or Excel file FundamentalSQL.xls, table PipettingData

| Labware ID | Position ID | Barcode | OD | Volume |
| --- | --- | --- | --- | --- |
| Plate\_1 | 1 | B0003 | 1.2 | 0 |
| Plate\_1 | 2 | A0003 | 0.8 | 0 |
| Plate\_1 | 3 | C0002 | 0.9 | 0 |
| Plate\_1 | 4 | B0002 | 1.5 | 0 |
| Plate\_1 | 5 | A0002 | 1 | 0 |
| Plate\_1 | 6 | C0001 | 1.1 | 0 |
| Plate\_1 | 7 | B0001 | 0.7 | 0 |
| Plate\_1 | 8 | A0001 | 0.5 | 0 |
| Plate\_2 | 1 | B0006 | 1.1 | 0 |
| Plate\_2 | 2 | A0006 | 1.8 | 0 |
| Plate\_2 | 3 | C0005 | 0.9 | 0 |
| Plate\_2 | 4 | B0005 | 1 | 0 |
| Plate\_2 | 5 | A0005 | 1 | 0 |
| Plate\_2 | 6 | C0004 | 1.1 | 0 |
| Plate\_2 | 7 | B0004 | 0.7 | 0 |
| Plate\_2 | 8 | A0004 | 0.9 | 0 |

```csharp
method Main()
{
    file f;
    variable delim(", ");
    variable labwareID;
    variable positionID;
    variable barcode;
    variable od;
    variable volume;
    variable numberOfRecords;
    variable totalOD;
    variable averageOD;
    variable minimumOD;
    variable maximumOD;

    // RETRIEVING RECORDS

    // The most basic and most often used SQL statement is the
    // SELECT statement. SELECT statements are the workhorses of
    // all SQL statements, and they are commonly referred to as
    // select queries. Use the SELECT statement to retrieve
    // data from the database tables, and the results are usually
    // returned in a set of records (or rows) made up of any number
    // of fields (or columns). The table or tables to select from,
    // using the FROM clause, must be designated. The basic
    // structure of a SELECT statement is:
    // SELECT field list FROM table list

    // To select all the fields from a table, use an asterisk (*).
    // For example, the following statement selects all the fields
    // and all the records from the table:

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.SetDelimiter(hslCSVDelimited);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT * FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT * FROM [FundamentalSQL#txt]");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // To limit the fields retrieved by the query, use the
    // field names instead. For example:

    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT [Position ID], Barcode FROM [FundamentalSQL#txt]");
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "SELECT [Position ID], Barcode FROM [FundamentalSQL#txt]");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // To designate a different name for a field in the result set,
    // use the AS keyword to establish an alias for that field.

    f.AddField("Position Number", positionID, hslString, 20);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT [Position ID] AS [Position Number] FROM [FundamentalSQL#txt]");
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "SELECT [Position ID] AS [Position Number] FROM [FundamentalSQL#txt]");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // RESTRICTING THE RESULT SET

    // More often than not, it is not desired to retrieve all records
    // from a table rather than only a subset of those records
    // based on some qualifying criteria. To qualify a SELECT
    // statement, use a WHERE clause, which specifies
    // exactly which records to retrieve.
    // A WHERE clause can contain up to 40 such expressions, and
    // they can be joined with the And or Or logical operators.
    // Using more than one expression allows to further filter
    // out records in the result set.

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT * FROM [FundamentalSQL#txt] WHERE OD < 0.8 OR 1.2 < OD");
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "SELECT * FROM [FundamentalSQL#txt] WHERE OD < 0.8 OR 1.2 < OD");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // SORTING THE RESULT SET

    // To specify a particular sort order on one or more fields in
    // the result set, use the optional ORDER BY clause. Records
    // can be sorted in either ascending (ASC) or descending (DESC)
    // order; ascending is the default. Fields referenced in the
    // ORDER BY clause do not have to be part of the SELECT statement's
    // field list, and sorting can be applied to string and numeric
    // values. Always place the ORDER BY clause at the end of the
    // SELECT statement.

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT * FROM [FundamentalSQL#txt] ORDER BY OD DESC, [Position ID] ASC");
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "SELECT * FROM [FundamentalSQL#txt] ORDER BY OD DESC, [Position ID] ASC");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // USING AGGREGATE FUNCTIONS TO WORK WITH VALUES

    // Aggregate functions are used to calculate statistical and
    // summary information from data in tables. These functions
    // are used in SELECT statements, and all of them take fields
    // or expressions as arguments.

    // To count the number of records in a result set, use the
    // Count function. Using an asterisk with the Count function
    // causes Null values to be counted as well.

    f.AddField("Number of Records", numberOfRecords, hslInteger, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Count(*) AS [Number of Records] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Count(*) AS [Number of Records] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("numberOfRecords = ", numberOfRecords);
    f.RemoveFields();

    // To find the average value for a column or expression of
    // numeric data, use the Avg function.

    f.AddField("Average OD", averageOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Avg(OD) AS [Average OD] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Avg(OD) AS [Average OD] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("averageOD = ", averageOD);
    f.RemoveFields();

    // To find the total of the values in a column or expression of
    // numeric data, use the Sum function.

    f.AddField("Total OD", totalOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Sum(OD) AS [Total OD] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Sum(OD) AS [Total OD] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("totalOD = ", totalOD);
    f.RemoveFields();

    // To find the minimum value for a column or expression, use
    // the Min function.

    f.AddField("Minimum OD", minimumOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Min(OD) AS [Minimum OD] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Min(OD) AS [Minimum OD] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("minimumOD = ", minimumOD);
    f.RemoveFields();

    // To find the maximum value for a column or expression, use
    // the Max function.

    f.AddField("Maximum OD", maximumOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Max(OD) AS [Maximum OD] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Max(OD) AS [Maximum OD] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("maximumOD = ", maximumOD);
    f.RemoveFields();

    // UPDATING RECORDS IN A TABLE

    // Updating data in a linked table is not supported by the Text
    // ISAM driver. Therefore this example continues with the identical
    // table, named PipettingData, in a Microsoft Excel file.

    // To update all the records in a table, specify the table name,
    // and then use the SET clause to specify the field or fields to
    // be changed.

    // Note: Updating a record in a table, commonly referred to as action
    // query, does not really open the data source. So, the data source
    // must not be closed.

    f.Open("FundamentalSQL.xls PipettingData", hslAppend,
            "UPDATE PipettingData SET Volume = 100");

    // In most cases, the UPDATE statement needs to be qualified with a
    // WHERE clause to limit the number of records changed.

    f.Open("FundamentalSQL.xls PipettingData", hslAppend,
            "UPDATE PipettingData SET Volume = 120 WHERE OD > 1.2");

    // Trace all records

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.AddField("Volume", volume, hslFloat, 0);
    f.Open("FundamentalSQL.xls PipettingData", hslRead);
    labwareID = positionID = barcode = od = volume = "";
    Trace(">>>>", "UPDATE PipettingData SET Volume = 100");
    Trace(">>>>", "UPDATE PipettingData SET Volume = 120 WHERE OD > 1.2");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od, delim, volume);
    }
    f.RemoveFields();

    // GROUPING RECORDS IN A RESULT SET

    // The key to grouping records is that one or more fields in each
    // record must contain the same value for every record in the
    // group. To create a group of records, use the GROUP BY clause
    // with the name of the field or fields to group with.

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Number of Records", numberOfRecords, hslInteger, 0);
    f.AddField("Average OD", averageOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT [Labware ID], Count(*) AS [Number of Records], Avg(OD) AS [Average OD] \
            FROM [FundamentalSQL#txt] GROUP BY [Labware ID]");
    labwareID = numberOfRecords = averageOD = "";
    Trace(">>>>", "SELECT [Labware ID], Count(*) AS [Number of Records], Avg(OD) AS \
                [Average OD] FROM [FundamentalSQL#txt] GROUP BY [Labware ID]");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, numberOfRecords, delim, averageOD);
    }
    f.RemoveFields();

    // INSERTING RECORDS INTO A TABLE

    // Deleting data in a linked table is not supported by the Text and
    // Excel ISAM driver. In order to delete the record, now insert
    // in a table (in this example, the identical table named
    // PipettingData) in a Microsoft Jet database.

    // There are essentially two methods for adding records to a table.
    // The first is to add one record at a time; the second is to add
    // many records at a time. In both cases, use the SQL statement
    // INSERT INTO to accomplish the task. INSERT INTO statements are
    // commonly referred to as append queries.

    // To add one record to a table, use the field list to define
    // which fields to put the data in, and then supply the data
    // itself in a value list. To define the value list, use the VALUES
    // clause.

    // Note: Updating a record in a table, commonly referred to as action
    // query, does not really open the data source. So, the data source
    // must not be closed.

    f.Open("FundamentalSQL.mdb PipettingData", hslAppend,
            "INSERT INTO PipettingData VALUES ('Plate_3', '1', 'H0001', 0, 0)");

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.AddField("Volume", volume, hslFloat, 0);
    f.Open("FundamentalSQL.mdb PipettingData", hslRead);
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "INSERT INTO PipettingData VALUES ('Plate_3', '1', 'H0001', 0, 0)");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // DELETING RECORDS FROM A TABLE

    // To delete the data currently in a table, use the
    // DELETE statement, which is commonly referred to as a delete
    // query, also known as truncating a table. The DELETE statement
    // can remove one or more records from a table and generally takes
    // this form: DELETE FROM table list

    // The DELETE statement does not remove the table structure, only
    // the data that is currently being held by the table structure.
    // To remove all the records from a table, use the DELETE statement
    // and specify from which table or tables to delete all records.
    // In most cases, the DELETE statement needs to be
    // qualified with a WHERE clause to limit the number of records
    // to be removed.

    // Note: Deleting a record from a table, commonly referred to as action
    // query, does not really open the data source. So, the data source
    // must not be closed.

    f.Open("FundamentalSQL.mdb PipettingData", hslAppend,
            "DELETE FROM PipettingData WHERE [Labware ID] = 'Plate_3'");

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.Open("FundamentalSQL.mdb PipettingData", hslRead);
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "DELETE FROM PipettingData WHERE [Labware ID] = 'Plate_3'");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    return;
}
```

Output: Excel file FundamentalSQL.xls, table PipettingData

| Labware ID | Position ID | Barcode | OD | Volume |
| --- | --- | --- | --- | --- |
| Plate\_1 | 1 | B0003 | 1.2 | 100 |
| Plate\_1 | 2 | A0003 | 0.8 | 100 |
| Plate\_1 | 3 | C0002 | 0.9 | 100 |
| Plate\_1 | 4 | B0002 | 1.5 | 120 |
| Plate\_1 | 5 | A0002 | 1 | 100 |
| Plate\_1 | 6 | C0001 | 1.1 | 100 |
| Plate\_1 | 7 | B0001 | 0.7 | 100 |
| Plate\_1 | 8 | A0001 | 0.5 | 100 |
| Plate\_2 | 1 | B0006 | 1.1 | 100 |
| Plate\_2 | 2 | A0006 | 1.8 | 120 |
| Plate\_2 | 3 | C0005 | 0.9 | 100 |
| Plate\_2 | 4 | B0005 | 1 | 100 |
| Plate\_2 | 5 | A0005 | 1 | 100 |
| Plate\_2 | 6 | C0004 | 1.1 | 100 |
| Plate\_2 | 7 | B0004 | 0.7 | 100 |
| Plate\_2 | 8 | A0004 | 0.9 | 100 |

---

### Community Notes — File Handling Pitfalls

**`schema.ini` Caching Bug:** When reading CSV files with the Microsoft Jet driver, Windows creates a `schema.ini` file in the CSV's directory that caches the inferred column types. If you read a CSV, then write new data to a different CSV in the **same directory**, the cached `schema.ini` may cause the new file's columns to be misinterpreted. **Workaround:** Use unique directories for each file, or delete `schema.ini` before opening a new file. Alternatively, opening in `hslAppend` mode bypasses `TypeGuessRows` inference. *(Source: [Vector Database](https://labautomation.io/t/vector-database/221))*

**`TypeGuessRows` Registry Fix:** By default, the Jet/ACE driver reads the first 8 rows to guess column types. If those rows contain only numeric data but later rows have strings, data will be silently dropped. Fix this by setting the registry value `TypeGuessRows` to `0` (scan all rows):
- Key: `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Jet\4.0\Engines\Excel` (or `Text`)
- Value: `TypeGuessRows` = `0`

**CSV Table Naming:** When using SQL queries on CSV files via the Jet driver, reference the CSV as `[filename#csv]` in the `FROM` clause. For Excel files, reference sheets as `[Sheet1$]`.

**`SELECT COUNT(*)` with CSV:** The `SELECT COUNT(*)` query may not work reliably with CSV files. Instead, loop through records and count manually, or use a database file.

**SQL INNER JOIN in HSL:** SQL `INNER JOIN` works between sheets in the same Excel workbook. For CSV files, a workaround is to read both CSVs, write each as separate sheets of a new XLS file, then perform the JOIN on that workbook. Example syntax:
`"SELECT [Sheet1$].[ID], [Value1], [Value2] FROM [Sheet1$] INNER JOIN [Sheet2$] ON [Sheet1$].[ID] = [Sheet2$].[ID]"`

**CSV Merging via ASCII Mode:** CSV files can be processed as raw ASCII files (using `hslAppend` mode) instead of database tables. Read each line as a comma-delimited string, split strings into arrays using the HSLExtensions String library's `Split` function, merge arrays with the Array library's concatenate function, and rejoin with the `Join` delimiter function. Append `"\n"` for new lines when writing back. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

**Unique Filenames Per Run:** Use `HSLTimLib` to generate timestamps for unique output filenames per run, preventing overwrites. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

---

## Reserved Keywords

The following words are reserved in HSL and cannot be used as variable names. They can only be used with their pre-defined meaning.

![HSL Keywords](image/hsl_keywords_table.png)

### Core Language Keyword Reference

The table below covers the core reserved keywords and special preprocessor token used in methods and libraries.

| Keyword | Description |
|---------|-------------|
| `abort` | Stops execution immediately through a controlled abnormal termination path (often used in fatal handlers). |
| `break` | Exits the current `for` / `while` / `loop` block early and continues with the next statement after the loop. |
| `char` | Character scalar type; strings are made from character sequences. |
| `const` | Declaration modifier that prevents reassignment/modification after initialization. |
| `device` | Declares a device object (for example `ML_STAR`) with optional layout/name initialization; for modern code, prefer full initializer form. |
| `debug` | Legacy parser control (`debug = n`, levels 0-5); obsolete and not recommended for new code. |
| `define` | Used in `#define id constant` to create a parser-defined name in global scope that is not assignable as an l-value. |
| `dialog` | Declares/initializes a dialog object used for user-facing prompts and input/output interactions. |
| `echo` | Legacy output-listing control (`echo = 0|1`); obsolete and generally avoided in current code. |
| `else` | Alternate branch executed when the paired `if` condition evaluates false. |
| `endif` | Closes a `#ifdef` or `#ifndef` conditional compilation region. |
| `error` | Built-in runtime error type/object context used for error handling state; not user-instantiated in the usual way. |
| `event` | Event synchronization object type, commonly used in asynchronous/thread coordination scenarios. |
| `file` | File/connection object type; used with data-source connection strings and file-oriented operations. |
| `float` | Floating-point numeric type for decimal values. |
| `for` | Counted/conditional loop form with initializer, condition, and iteration expression. |
| `function` | Declares a callable function; may be combined with modifiers such as `static`, `private`, `const`, `global`, and `synchronized`. |
| `global` | Scope/storage modifier for cross-namespace/cross-context sharing when explicitly needed. |
| `goto` | Label jump keyword used directly and in `onerror goto ...` error-routing patterns. |
| `if` | Conditional branching keyword; executes its block only when the condition is true. |
| `ifdef` | Conditional compilation directive branch that compiles when an identifier is defined. |
| `ifndef` | Conditional compilation directive branch that compiles when an identifier is not defined. |
| `include` | Include directive keyword (`#include ...`) that injects another source file into parser input. |
| `lock` | Starts a protected execution region intended to run without interruption until `unlock`. |
| `long` | Signed integer type used for integral arithmetic and indexing scenarios. |
| `loop` | Loop construct used for repeated execution under HSL loop semantics. |
| `method` | Program entry-point declaration for non-library files; HSL methods take no parameters and are not callable like normal functions. |
| `namespace` | Defines a named declaration region to prevent collisions between symbols from different files/libraries. |
| `next` | Used with `resume` in error handling (`resume next`) to continue execution after an error point. |
| `object` | Automation/COM object type; declared first, then associated with a created external object as needed. |
| `once` | Used with `#pragma once` so the file is included once per namespace in analysis/parse/execute flow. |
| `onerror` | Enables error-handling behavior (`onerror goto label`, `onerror resume next`, `onerror goto 0`). |
| `pause` | Suspends execution, typically taking effect at the next safe point outside protected `lock`/`unlock` regions. |
| `pragma` | Introduces parser pragmas such as `#pragma once` and `#pragma global`. |
| `private` | Visibility modifier restricting symbol usage outside the defining file/scope context. |
| `return` | Ends a function/method; can optionally return a value (`return(x);`) for functions with return types. |
| `resume` | Continues execution after an error handler; commonly used as `resume next`. |
| `sequence` | Sequence object type representing ordered labware positions and related operations. |
| `short` | Signed integer type used for compact integer declarations. |
| `static` | Declaration modifier that keeps a symbol local to file scope (not exported by Analyzer). |
| `struct` | Declares a structure composed of named members of potentially different types. |
| `string` | Text type representing a sequence of characters. |
| `synchronized` | Function modifier enabling synchronized execution semantics in multi-threaded usage. |
| `timer` | Timer object type, optionally initialized with name/view-name metadata for timing/display behavior. |
| `unlock` | Ends a `lock`-protected execution region. |
| `variable` | General scalar value type (integer, float, or string at runtime). |
| `void` | Return-type marker indicating that a function returns no value. |
| `while` | Condition-controlled loop that repeats while the expression remains true. |
| `__filename__` | Special include token used as `#include __filename__ cstring` to include the current file base name with a different extension. |

### Additional Scalar Type Keywords

| Keyword | Description |
|---------|-------------|
| `uchar` | Unsigned character/integer scalar type. |
| `ushort` | Unsigned short integer scalar type. |
| `ulong` | Unsigned long integer scalar type. |

### Directive Notes

- `#pragma once` includes a file once **per namespace**.
- `#pragma global` includes a file once **outside namespaces** (global include behavior).
- For include-search order and directive behavior details, see [Control Directives](2. Syntax#control-directives).

### Scheduler Keywords

| Keyword | Description |
|---------|-------------|
| `workflow` | Define a workflow |
| `activity` | Define a schedulable activity block |
| `actionblock` | Define an action block within activity |
| `resource` | Declare a scheduling resource |
| `schedule` | Schedule a workflow |
| `reschedule` | Reschedule a running workflow |
| `scheduleronly` | Code executed only by scheduler |
| `executoronly` | Code executed only by executor |
| `oncancelaction` | Handler for cancelled actions |
| `oncanceltask` | Handler for cancelled tasks |
| `schedulerprompt` | Control scheduler warning dialogs |

See [[11. Scheduler|Scheduler]] documentation for details.

# 4. Operators

HSL has a full range of operators, including arithmetic, logical, bit-wise, assignment, and access operators.

![HSL Operators](image/hsl_operators_table.png)

Associativity describes how operators with the same precedence are grouped when evaluated in sequence. `left` means evaluation proceeds from left to right (for example, `a - b - c` is interpreted as `(a - b) - c`), while `right` means evaluation proceeds from right to left (for example, `a = b = c` is interpreted as `a = (b = c)`).

The following table lists all HSL operators in order from lowest to highest precedence. Operators in the same row share the same precedence level.

| Symbol | Operator | Associativity |
|---|---|---|
| <code>::</code><br><code>.</code> | scope resolution<br>member access | left<br>left |
| <code>&#124;&#124;</code><br><code>&amp;&amp;</code><br><code>&#124;</code><br><code>&amp;</code> | logical OR<br>logical AND<br>bitwise OR<br>bitwise AND | left<br>left<br>left<br>left |
| <code>&lt;</code><br><code>&lt;=</code><br><code>==</code><br><code>!=</code><br><code>&gt;=</code><br><code>&gt;</code> | less than<br>less than or equal to<br>equal<br>not equal<br>greater than or equal to<br>greater than | left<br>left<br>left<br>left<br>left<br>left |
| <code>%</code> | remainder | left |
| <code>+</code><br><code>-</code> | add<br>subtract | left<br>left |
| <code>*</code><br><code>/</code> | multiply<br>divide | left<br>left |
| <code>!</code> | not | right |
| <code>^</code> | power | right |
| <code>-</code> | unary minus operator | right |
| <code>++</code><br><code>--</code> | increment<br>decrement | left<br>left |
| <code>=</code> | assignment | right |
| <code>&lt;&lt;</code> | runtime parsing (see [[Syntax#control-statements-runtime-parsing|Control Statements]]) | n/a |

## Operator Precedence

Operators in HSL are evaluated in a particular order. This order is known as operator precedence. Each box in the preceding table contains operators with the same precedence, and each row has lower precedence than the rows below it.

Use parentheses to alter the order of evaluation. The expression within parentheses is fully evaluated before its value is used in the remainder of the statement.

An operator with higher precedence is evaluated before one with lower precedence. For example:
```csharp
z = 78 \* (96 + 3 + 45)
```
This expression contains five operators: =, \*, (), +, and +. According to precedence, they are evaluated in the following order: (), \*, +, +, =.

Evaluation of the expression within the parentheses is first: There are two addition operators, and they have the same precedence: 96 and 3 are added together and 45 is added to that total, resulting in a value of 144.

Multiplication is next: 78 and 144 are multiplied, resulting in a value of 11232.

Assignment is last: 11232 is assigned into z.

## Operator Definitions

<table>
	<thead>
		<tr>
			<th>Title</th>
			<th>Description</th>
			<th>Syntax</th>
			<th>Remarks</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>[Addition](#operator-definitions)</td>
			<td>Used to sum two numbers.</td>
			<td>result = expression1 + expression2<br><br>The + operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>Any <a href="Operators#expressions">expression</a>.</td></tr><tr><td>expression2</td><td>Any expression.</td></tr></tbody></table></td>
			<td>Either both of the expressions must evaluate to a number, or both of the expressions must evaluate to a string. Otherwise, a run-time error is generated by the comparison operator.</td>
		</tr>
		<tr>
			<td>[Assignment](#operator-definitions)</td>
			<td>Assigns a value to a variable.</td>
			<td>result = expression<br><br>The = operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression</td><td>Any <a href="Operators#expressions">expression</a>.</td></tr></tbody></table></td>
			<td></td>
		</tr>
		<tr>
			<td>[Bitwise AND](#operator-definitions)</td>
			<td>Performs a bit-wise AND on two expressions.</td>
			<td>result = expression1 &amp; expression2<br><br>The &amp; operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>Any numeric <a href="Operators#expressions">expression</a>.</td></tr><tr><td>expression2</td><td>Any numeric expression.</td></tr></tbody></table></td>
			<td>The &amp; operator looks at the binary representation of the values of two expressions and does a bit-wise AND operation on them. The result of this operation behaves as follows:<br><br>0101 (expression1)<br><br>1100 (expression2)<br><br>----<br><br>0100 (result)<br><br>Any time both of the expressions have a 1 in a digit, the result has a 1 in that digit. Otherwise, the result has a 0 in that digit.<br><br>If either of the expressions does not evaluate to a number, a run-time error is generated by the &amp; operator.</td>
		</tr>
		<tr>
			<td>[Bitwise OR](#operator-definitions)</td>
			<td>Performs a bitwise OR on two expressions.</td>
			<td>result = expression1 | expression2<br><br>The | operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>Any numeric <a href="Operators#expressions">expression</a>.</td></tr><tr><td>expression2</td><td>Any numeric expression.</td></tr></tbody></table></td>
			<td>The | operator looks at the binary representation of the values of two expressions and does a bit-wise OR operation on them. The result of this operation behaves as follows:<br><br>0101 (expression1)<br><br>1100 (expression2)<br><br>----<br><br>1101 (result)<br><br>Any time either of the expressions has a 1 in a digit, the result will have a 1 in that digit. Otherwise, the result will have a 0 in that digit.<br><br>If either of the expressions does not evaluate to a number, a run-time error is generated by the | operator.</td>
		</tr>
		<tr>
			<td>[Comparison Operators](#operator-definitions)</td>
			<td>Returns a Boolean value indicating the result of the comparison.</td>
			<td>expression1 comparisonoperator expression2<br><br>The Comparison operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>expression1</td><td>Any <a href="Operators#expressions">expression</a>.</td></tr><tr><td>comparisonoperator</td><td>Any comparison operator.</td></tr><tr><td>expression2</td><td>Any expression.</td></tr></tbody></table></td>
			<td>Either both of the expressions must evaluate to a number, or both of the expressions must evaluate to a string. Otherwise, a run-time error is generated by the comparison operator.</td>
		</tr>
		<tr>
			<td>[Division](#operator-definitions)</td>
			<td>Used to divide two numbers and to return a numeric result.</td>
			<td>result = expression1 / expression2<br><br>The / operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>Any numeric <a href="Operators#expressions">expression</a>.</td></tr><tr><td>expression2</td><td>Any numeric expression.</td></tr></tbody></table></td>
			<td>If either of the expressions does not evaluate to a number, a run-time error is generated by the / operator.</td>
		</tr>
		<tr>
			<td>[Increment and Decrement](#operator-definitions)</td>
			<td>Increment or decrement an object of type variable by one.</td>
			<td>result = identifier ++<br><br>result = identifier --<br><br>result = ++ identifier<br><br>result = -- identifier<br><br>identifier ++<br><br>identifier --<br><br>++ identifier<br><br>-- identifier<br><br>The ++ and -- operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>identifier</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr></tbody></table></td>
			<td>The increment and decrement operators are used as a shortcut to modify the value stored in an object of the type variable. The value of an expression containing one of these operators is the value before the increment/decrement if the operand precedes the operator (postfix expression) and the value after the increment/decrement if the operand succeeds the operator (prefix expression). The result is not an l-value.<br><br>```csharp<br>variable i, j, m, n;<br>m = n = 2;<br>i = ++n;<br>j = m++;<br>```<br><br>i is assigned the value 3, as the increment occurs before the expression is evaluated and j is assigned the value 2, as the increment occurs after the expression is evaluated.<br><br>If the object of type variable does not have an integer value, a run-time error is generated by the ++ or -- operator.</td>
		</tr>
		<tr>
			<td>[Logical AND](#operator-definitions)</td>
			<td>Performs a logical conjunction on two expressions.</td>
			<td>result = expression1 &amp;&amp; expression2<br><br>The &amp;&amp; operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>Any numeric <a href="Operators#expressions">expression</a>.</td></tr><tr><td>expression2</td><td>Any numeric expression.</td></tr></tbody></table></td>
			<td>If, and only if, both expressions evaluate to True, result is True. If either expression evaluates to False, result is False.<br><br>If either of the expressions does not evaluate to a number, a run-time error is generated by the &amp;&amp; operator.</td>
		</tr>
		<tr>
			<td>[Logical Not](#operator-definitions)</td>
			<td>Performs logical negation on an expression.</td>
			<td>result = ! expression<br><br>The ! operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression</td><td>Any numeric or Boolean <a href="Operators#expressions">expression</a>.</td></tr></tbody></table></td>
			<td>The following table illustrates how the result is determined.<br><br><table><thead><tr><th>If expression is</th><th>Then result is</th></tr></thead><tbody><tr><td>non-zero</td><td>zero</td></tr><tr><td>zero</td><td>non-zero</td></tr></tbody></table><br><br>For the ! operator, if expression is non-zero, result is zero (0). If expression is zero, result is 1.<br><br>If the numeric expression does not evaluate to a number or Boolean expression, a run-time error is generated by the ! operator.</td>
		</tr>
		<tr>
			<td>[Logical OR](#operator-definitions)</td>
			<td>Performs a logical disjunction on two expressions.</td>
			<td>result = expression1 || expression2<br><br>The || operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>Any numeric <a href="Operators#expressions">expression</a>.</td></tr><tr><td>expression2</td><td>Any numeric expression.</td></tr></tbody></table></td>
			<td>If either or both expressions evaluate to True, result is True. The following table illustrates how result is determined:<br><br><table><thead><tr><th>If expression1 is</th><th>And expression2 is</th><th>The result is</th></tr></thead><tbody><tr><td>True</td><td>True</td><td>True</td></tr><tr><td>True</td><td>False</td><td>True</td></tr><tr><td>False</td><td>True</td><td>True</td></tr><tr><td>False</td><td>False</td><td>False</td></tr></tbody></table><br><br>If either of the expressions does not evaluate to a number, a run-time error is generated by the || operator.</td>
		</tr>
		<tr>
			<td>[Multiplication](#operator-definitions)</td>
			<td>Multiplies two numbers.</td>
			<td>result = expression1 * expression2<br><br>The * operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>Any numeric <a href="Operators#expressions">expression</a>.</td></tr><tr><td>expression2</td><td>Any numeric expression.</td></tr></tbody></table></td>
			<td>If either of the expressions does not evaluate to a number, a run-time error is generated by the * operator.</td>
		</tr>
		<tr>
			<td>[Power](#operator-definitions)</td>
			<td>Returns the value of a base expression taken to a specified power.</td>
			<td>result = expression1 ^ expression2<br><br>The ^ operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>The base value of the numeric expression.</td></tr><tr><td>expression2</td><td>The exponent value of the numeric expression.</td></tr></tbody></table></td>
			<td>In the following example, a numeric expression equal to expression1expression2 returns 1000.<br><br>result = 10 ^ 3;<br><br>If either of the expressions does not evaluate to a number, a run-time error is generated by the ^ operator.</td>
		</tr>
		<tr>
			<td>[Remainder](#operator-definitions)</td>
			<td>Divides two numbers and returns the remainder.</td>
			<td>result = expression1 % expression2<br><br>The % operator syntax has these parts:<br><br><table><thead><tr><th>Part</th><th>Description</th></tr></thead><tbody><tr><td>result</td><td>An object of type <a href="Data Types#type-descriptions">variable</a>.</td></tr><tr><td>expression1</td><td>Any numeric <a href="Operators#expressions">expression</a>.</td></tr><tr><td>expression2</td><td>Any numeric expression.</td></tr></tbody></table></td>
			<td>The modulus, or remainder, operator divides expression1 by expression2 (not rounding floating-point numbers to integers) and returns only the remainder as result. For example, in the following expression, A (which is result) equals 5.6.<br><br>A = 19 % 6.7<br><br>If either of the numeric expressions calculates to a floating-point number the operator % calculates the floating-point remainder f of x / y such that x = i * y + f, where i is an integer, f has the same sign as x, and the absolute value of f is less than the absolute value of y.<br><br>If either of the expressions does not evaluate to a number, a run-time error is generated by the % operator.</td>
		</tr>
		<tr>
			<td>[Subtraction](#operator-definitions)</td>
			<td>Use this option to find the difference between two numbers or to indicate the negative value of a numeric expression.</td>
			<td></td>
			<td>In Syntax 1, the - operator is the arithmetic subtraction operator used to find the difference between two numbers. In Syntax 2, the - operator is used as the unary negation operator to indicate the negative value of an expression.<br><br>If either of the expressions does not evaluate to a number, a run-time error is generated by the - operator.</td>
		</tr>
	</tbody>
</table>

---

## Expressions

An expression is a combination of operands (constants, identifiers, strings, function calls) connected with operators. Evaluation of an expression returns a value.

### Primary Expressions

Primary expressions are the building blocks of more complex expressions:

| Type | Description | Example |
|------|-------------|---------|
| Constants | Numeric or character literals | `123`, `3.14`, `'A'` |
| Identifiers | Variable or function names | `myVar`, `count` |
| String Literals | Quoted text | `"Hello"` |
| Parenthesized | Expression in parentheses | `(a + b)` |

### Postfix Expressions

#### Vector/Array Access

Access array elements using bracket notation:

```csharp
vector[index]
vector[index1][index2]    // multidimensional
```

#### Structure Member Access

Access structure members using dot notation:

```csharp
structure.member
structure.member1.member2  // nested
```

#### Function Calls

```csharp
function_name(arguments)
function_name()           // no arguments
```

**Parameter Passing:**

| Parameter Type | Classification | Passed By |
|----------------|----------------|-----------|
| Elementary types | Scalar | Value |
| Structures | Aggregate | Reference |
| Arrays | Aggregate | Reference |

### Unary Expressions

Unary operators work on a single operand.

**Unary Minus (`-`):**
```csharp
-expression    // negates the value
-v1
-f(v1)
```

**Logical NOT (`!`):**
```csharp
!expression    // returns 0 if non-zero, 1 if zero
!v1
```

**Increment/Decrement (`++`, `--`):**
```csharp
++identifier   // prefix: increment then use
identifier++   // postfix: use then increment
--identifier   // prefix: decrement then use
identifier--   // postfix: use then decrement
```

### Expression Grammar Reference

For reference, here is the formal grammar for common expression types:

**Arithmetic:**
```csharp
expression * expression    // multiplication
expression / expression    // division
expression ^ expression    // power
expression % expression    // remainder
expression + expression    // addition (also string concat)
expression - expression    // subtraction
```

**Comparison:**
```csharp
expression < expression    // less than
expression > expression    // greater than
expression <= expression   // less or equal
expression >= expression   // greater or equal
expression == expression   // equal
expression != expression   // not equal
```

**Bitwise:**
```csharp
expression & expression    // bitwise AND (integers only)
expression | expression    // bitwise OR (integers only)
```

**Logical:**
```csharp
expression && expression   // logical AND (short-circuit)
expression || expression   // logical OR (short-circuit)
```

> **Note:** Logical AND (`&&`) and OR (`||`) use short-circuit evaluation - the second operand is only evaluated if needed to determine the result.

# 5. Controlling Program Flow

## Why Control the Flow of Execution?

Often, a program is required to do different things under different conditions. There are several types of conditions that can be tested. All conditional tests in HSL are Boolean, so the result of any test is either true or false. Boolean or numeric type values can be freely tested.

HSL provides control structures for a range of possibilities. The simplest control structures are the conditional statements.

## Using Conditional Statements

HSL supports [if](2. Syntax#selection-ifelse) and [if...else](2. Syntax#selection-ifelse) conditional statements. if statements test a condition, and if the condition meets the test, some HSL code written by the programmer is executed. (In the if...else statement, different code is executed if the condition fails the test.) The simplest form of an if statement can be written entirely on one line, but multi-line if and if...else statements are much more common.

The following examples demonstrate the syntax that can be used with if and if...else statements. The first example shows the simplest kind of Boolean test. If (and only if) the item between the parentheses evaluates to true, the statement or block of statements after the if is executed.

```csharp
if (v2 != 0)
    v3 = v1 / v2;
else
    Trace("Division by zero !");
```

If only one of several conditions must be true (using || operators), testing stops as soon as any one condition passes the test. An example of the side effect of short-circuiting is that `second()` will not be executed in the following example if `first()` returns 0 or false.

```csharp
if ((first() == 0) || (second() == 0))
    // some code
```

## Using Repetition, or Loops

There are several ways to execute a statement or block of statements repeatedly. In general, repetitive execution is called looping. It is typically controlled by a test of some variable whose value is changed each time the loop is executed. HSL supports many types of loops: [for](2. Syntax#iteration) loops, [while](2. Syntax#iteration) loops, and the [loop](2. Syntax#iteration) statement.

### Using for Loops

The for loop specifies a counter variable, a test condition, and an action that updates the counter. Just before each time the loop is executed (this is called one pass or one iteration of the loop), the condition is tested. After the loop is executed, the counter variable is updated before the next iteration begins.

If the condition for looping is never met, the loop is never executed at all. (This may be preferred in certain cases.) If the test condition is always met, an infinite loop results. (This is rarely preferred.)

```csharp
// The update expression (currentPos = Ml_Star.SourceA++ in the following example)is executed at the end of the loop, after the
// block of statements that forms the body of the loop is executed, and before the condition is tested.

device Ml_Star("SystemLayout.lay", "ML_STAR", hslTrue);
variable vol, currentPos;
vol = 10;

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
```

### Using while Loops

The while loop is very similar to a for loop. The difference is that a while loop does not have a built-in counter variable or an update expression. If a changing condition is already reflected in a variable value, and that condition controls repeated execution of statements, use a while loop.

```csharp
device Ml_Star("SystemLayout.lay", "ML_STAR", hslTrue);
variable vol, currentPos;
vol = 10;

Initialize();
TipPickUp();
currentPos = Ml_Star.SourceA.SetCurrentPosition(1);
while (currentPos != 0)
{
    Aspirate();
    Dispense();
    currentPos = Ml_Star.SourceA++
}

TipEject();
Ml_Star.StandardTips++;
```

### Using break Statements

HSL provides a statement, [break](2. Syntax#jump-statements), which can be used to stop the execution of a loop if some condition (presumably special) is met.

```csharp
for (index = 0; index < length; index++)
    if (nullString.Compare(barcode.Mid(index, 1)) != 0)
    break;
```

---

## Parallelism

### Overview

HSL supports parallel execution through threading, allowing multiple operations to run concurrently. This is particularly useful for initializing multiple devices simultaneously or performing independent operations in parallel.

### Key Concepts

* The units of parallel execution are functions.
* Any data has to be passed into a function that a new thread is to execute by global variables.
* Threads are synchronized by events, or timers, or by calling the Join function.
* Events are the only objects that allow one thread to have mutually exclusive access to a resource (data).

### Example

Using functions as entry points to new threads:
```csharp
device swap("SystemDeckLayout.lay", "ML_SWAP", hslTrue);

device star("SystemDeckLayout.lay", "ML_STAR", hslTrue);

function SWAPInit()
{
    swap.Initialize("be5b5ed0_1bf7_11d4_b878002035848439");
    return;
}

function STARInit()
{
    star.Initialize("ce5b5ed0_1bf7_11d4_b878002035848439");
    return;
}

method Main()
{
    variable rc(0);
    variable timeout(2*60);
    variable handle;
    variable handles[ ];

    onerror goto ErrorHandler;

    // initialize STAR and SWAP in parallel using separate threads
    handle = Fork("SWAPInit");
    if (0 == handle)
        err.Raise(0, "Failed to fork SWAPInit");
    handles.AddAsLast(handle);

    handle = Fork("STARInit");
    if (0 == handle)
        err.Raise(0, "Failed to fork STARInit");
    handles.AddAsLast(handle);

    // do anything else in the main thread, before waiting until STAR and SWAP have been initialized
    rc = Join(handles, timeout);
    if (0 == rc)
        err.Raise(1, "Failed to join handles");

    return;

    ErrorHandler:
    {
        if (hslAbort == MessageBox( err.GetDescription(), "Error - Main", hslError|hslAbortRetryIgnore))
            abort;
        resume next;
    }
}
```

**Community Note — Fork/Join Limitations:** The `Fork()` function does **not** support passing parameters to the forked function. All data must be communicated via `global` variables. For the `Join()` timeout, use the predefined constant `hslInfinite` to wait indefinitely. Note that when using the VENUS Scheduler (workflows), the Scheduler manages parallelism automatically — `Fork`/`Join` is for standalone method-level parallelism only. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

**Community Note — Event-Based Parallelism:** For more complex parallel coordination, use `event` objects. Events allow one thread to signal another and provide mutually exclusive access to shared resources, which `Fork`/`Join` alone cannot do. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

# 6. Functions

Functions are reusable blocks of HSL code. They let you:

- Group repeated logic under one name
- Pass inputs (parameters) into that logic
- Optionally return a result

Using functions makes methods easier to read, test, and maintain.

## Built-in vs User-defined Functions

HSL provides two kinds of functions:

1. **Built-in functions** that are part of the language/runtime (for example `IStr()`, `FStr()`, `MessageBox()`, `Shell()`)
2. **User-defined functions** that you create in your own HSL source files

For element-specific operations, also see [Data Element Functions](7. Data Element Functions).

## Creating a Function

A function definition has:

- A **header** (name, parameters, optional modifiers, and return type)
- A **body** (local declarations and statements)

```csharp
[modifiers] function FunctionName(parameters) ReturnType
{
    // declarations
    // statements
}
```

### Example: User-defined Function

The `TrimLeadingZeros` function removes leading zero characters from a barcode string and returns its numeric value.

```csharp
function TrimLeadingZeros(string barcode)
{
    variable index, length;
    string zero;

    zero = "0";
    length = barcode.GetLength();

    for (index = 0; index < length; index++)
        if (zero.Compare(barcode.Mid(index, 1)) != 0)
            break;

    return(IVal(barcode.Mid(index, length)));
}
```

## Function Scope and Rules

- Objects declared in a function body are **local** to that function
- Local values are undefined until you initialize them
- Function definitions cannot be nested
- Global objects are still accessible from inside a function

## Modifiers and Declarators

When used at global scope, these keywords control visibility and behavior:

| Modifier | Effect |
|----------|--------|
| `synchronized` | Ensures only one caller executes the function at a time |
| `private` | Hidden from external files unless located in the main analyzed source file |
| `static` | File-local name (not exported by Analyzer) |
| `global` | Shared outside namespaces across processes/tasks/workflows |
| `const` | Value/object cannot be modified after initialization |

Use `global` when you intentionally need cross-process/task sharing, for example in [Scheduler](11. Scheduler#definition-and-acronyms) workflows.

## Parameters (Arguments)

Parameters are declared in the function header and bound to actual values at call time.

### Pass by Value vs Pass by Reference

- **By value**: function receives a copy
- **By reference** (`&`): function receives the original object/value and can modify it

| Type | By Value | By Reference |
|------|----------|--------------|
| `variable` | Yes | Yes |
| `sequence` | Yes | Yes |
| `string` | Yes | Yes |
| `device` | N/A | Always |
| `dialog` | N/A | Always |
| `object` | N/A | Always |
| `timer` | N/A | Always |
| `event` | N/A | Always |
| `file` | N/A | Always |
| `type id[]` (arrays) | N/A | Always |

### Parameter Syntax

```csharp
function Example(
    variable count,     // by value
    string& message,    // by reference
    sequence targetSeq) // by value
{
    // ...
}
```

Use `&` after the type to pass by reference.

**Community Note — No Variadic Functions:** HSL does **not** support variadic (arbitrary/variable number of) parameters. Every function must have a fixed parameter list. If you need to pass a variable number of values, use an array parameter instead — arrays can hold any number of elements and are always passed by reference. *(Source: [Venus Feature Requests](https://labautomation.io/t/venus-feature-requests/248))*

## Returning Values

Use `return` to stop execution and optionally return a value to the caller.

### Return Type Notes

| Type | Return by Value |
|------|------------------|
| `variable` | Yes |
| `sequence` | Yes |
| `string` | Yes |
| `device` | No |
| `dialog` | No |
| `object` | No |
| `timer` | No |
| `event` | No |
| `file` | No |
| `type id[]` (arrays) | Yes |

Common scalar return types are `variable`, `string`, and `sequence`. Arrays can be returned as `type[]`.

### Example: Return by Value

```csharp
function AddSequence(
    variable index,
    string seqBaseName,
    sequence targetSeq)
{
    string seqName;
    sequence sourceSeq;
    variable currentPos;

    seqName = seqBaseName + IStr(index);
    sourceSeq = ML_STAR.GetSequence(seqName);

    for (currentPos = sourceSeq.SetCurrentPosition(1);
         currentPos != 0;
         currentPos = sourceSeq.Increment(1))
    {
        targetSeq.Add(sourceSeq.GetLabwareId(), sourceSeq.GetPositionId());
    }

    return(targetSeq);
}
```

### Example: Pass by Reference (No Return Needed)

```csharp
function AddSequence(
    variable index,
    string seqBaseName,
    sequence& targetSeq)
{
    string seqName;
    sequence sourceSeq;
    variable currentPos;

    seqName = seqBaseName + IStr(index);
    sourceSeq = ML_STAR.GetSequence(seqName);

    for (currentPos = sourceSeq.SetCurrentPosition(1);
         currentPos != 0;
         currentPos = sourceSeq.Increment(1))
    {
        targetSeq.Add(sourceSeq.GetLabwareId(), sourceSeq.GetPositionId());
    }
}
```

In performance-sensitive code, pass large mutable objects by reference when appropriate.

## Built-In Library Functions

The following table lists the built-in library functions available in HSL. Each row shows the library name, a brief description, and its import path for use in your methods.

Library functions are predefined and their names are reserved.

This table is intended as a broad reference. For beginner-friendly usage, start with examples further below.

| Function | Description |
| --- | --- |
| Sin(x) | Sine of x  x in radian, integer or float |
| Cos(x) | Cosine of x  x in radian, integer or float |
| Tan(x) | Tangent of x  x in radian, integer or float |
| ASin(x) | Arcsine of x in [-1, 1]  x integer or float  Undefined, if x not in [-1, 1] |
| ACos(x) | Arccosine of x in [-1, 1]  x integer or float  Undefined, if x not in [-1, 1] |
| ATan(x) | Arctangent of x  x integer or float |
| Exp(x) | Exponential function ex  x integer or float |
| Log(x) | Natural logarithm ln( x), x > 0  x integer or float  Undefined, if x <= 0 |
| Log10(x) | Logarithm to the base 10 log10(x), x > 0  x integer or float  Undefined, if x <= 0 |
| Ceiling(x [,returnFloat]) | Returns the smallest integral value, not smaller than x.   Parameter x  [in] Floating-point or integer value.    returnFloat  [in] If not zero, the function return value has type float (integer, optional, defaults to 0). |
| Floor(x [,returnFloat]) | Returns the largest integral value, not larger than x.   Parameter x  [in] Floating-point or integer value.    returnFloat  [in] If not zero, the function return value has type float (integer, optional, defaults to 0). |
| IStr(inum) | Converts the integer inum into the corresponding character string.   Parameter inum  The integer to convert.   Return The string representation of the integer inum. |
| FStr(  fnum  [,languageSpecific]  [,precision]) | Converts the floating point number fnum into the corresponding character string.   Parameter fnum  The float to convert.    languageSpecific  Specifies whether to use the decimal symbol in the Regional Settings to write the string representation of the floating point number (integer, hslTrue or hslFalse).    precision  An integer that indicates the number of significant digits or significant decimal digits used for floating-point display. Default precision is set to seven (7). The precision indicates the total number of significant digits.   Return The string representation of the float fnum. |
| IVal(istr) | Converts the sequence of digits, contained in the character string istr, into the corresponding integer. The sequence of digits is interpreted decimal. If the sequence begins with 0x, it is interpreted hexadecimal.  Conversion aborts at the first character in istr, which is neither a digit nor one of the characters "+" or "-".   Parameter istr  The string to convert.   Return The numeric value of the sequence of digits contained in the character string istr (integer). Zero (0), if the character string can not be converted into a number.  LONG\_MAX (LONG\_MIN) if the conversion results in an overflow.    Note:  This function is obsolete. New applications should use [IVal2](6. Functions#built-in-library-functions) instead of [IVal](6. Functions#built-in-library-functions). |
| IVal2(istr) | This function has the same behavior as function [IVal](6. Functions#built-in-library-functions), except that it generates a run-time error if the character string cannot be converted into a number. |
| FVal(fstr) | Converts the sequence of digits, contained in the character string fstr, into the corresponding floating point number. Conversion aborts with the first character in fstr, which is neither a digit nor one of the characters "+", "-", "e", or "E".   Parameter fstr  The string to convert.   Return The numeric value of the sequence of digits contained in the character string fstr (float). Zero (0), if the character string cannot be converted into a number. DBL\_MAX (DBL\_MIN) if the conversion results in an overflow.    Note:  This function is obsolete. New applications should use [FVal2](6. Functions#built-in-library-functions) instead of [FVal](6. Functions#built-in-library-functions). |
| FVal2(fstr) | This function has the same behavior as function [FVal](6. Functions#built-in-library-functions), except that it generates a run-time error if the character string cannot be converted into a number. |
| Trace([...]) | Trace function with variable argument list.   Parameter The values to be traced (integers, floats and strings). |
| FormatTrace(  source,  action,  status  [, ... ]) | Function with variable argument list to trace formatted strings.   Parameter source  Source (string), e.g., System.    action  Action (string), e.g., Pipette.    status  Action status (integer). It can be one of the following predefined values:     | Value | Meaning | | 1 | start | | 2 | complete | | 3 | error | | 4 | progress | | 5 | completeWithError |     [...]  Variable argument list of the details to be traced (integers, floats and strings). |
| InputBox(  prompt,  title,  type  [,default]  [,timeout]) | Displays the input request prompt in a dialog box and returns the value of the specified type entered.   Parameter prompt  The input request prompt to display (string).    title  The title of the dialog box (string).    type  The parameter type specifies the type of the value to be entered by the user as follows:     | Name | Value | Meaning | | hslInteger | "i" | The input value is an integer | | hslFloat | "f" | The input value is a float | | hslString | "s" | The input value is a string |     default  The default value (optional; integer, float or string).    timeout  Specifies the amount of time to wait before the input dialog box is automatically dismissed without any user intervention, provided that each field has a value (in seconds, non-negative floating-point number, optional). The default timeout value is hslInfinite.   Return If the user selects OK, this returns the value of the appropriate type (e.g., the function [GetType](6. Functions#built-in-library-functions) returns hslInteger, hslFloat or hslString).  If the user selects Cancel, the value returned has no type (e.g., the function [GetType](6. Functions#built-in-library-functions) returns an empty string). |
| MessageBox(  message,  title  [, type]  [,timeout]) | Displays a message in a message box and returns with a value, which identifies the button selected by the user.   Parameter message  The message to display (string).    title  The title of the message box (string).    type  The optional type of the message box is a numeric expression that is the sum of the values specifying the number and type of the buttons to display and the icon style to use (integer).     | Name | Value | Meaning | | hslOKOnly | 0 | Display OK button only (default) | | hslOKCancel | 1 | Display OK and Cancel button | | hslAbortRetryIgnore | 2 | Display Abort, Retry and Ignore button | | hslYesNoCancel | 3 | Display Yes, No and Cancel button | | hslYesNo | 4 | Display Yes and No button | | hslRetryCancel | 5 | Display Retry and Cancel button | | hslError | 16 | Display Error Message icon | | hslQuestion | 32 | Display Warning Query icon | | hslExclamation | 48 | Display Warning Message icon | | hslInformation | 64 | Display Information Message icon |     To indicate the default button, specify one of the following values.     | Name | Value | Meaning | | hslDefButton1 | 0 | The first button is the default button.  hslDefButton1 is the default unless hslDefButton2, or hslDefButton3 is specified | | hslDefButton2 | 256 | The second button is the default button | | hslDefButton3 | 512 | The third button is the default button |     timeout  Specifies the amount of time to wait before the output dialog box is automatically dismissed without any user intervention (in seconds, optional; non-negative floating-point number). The default timeout value is hslInfinite.   Return If the function succeeds, one of the following values are returned:     | Name | Value | Meaning | | hslOK | 1 | OK button was selected | | hslCancel | 2 | Cancel button was selected | | hslAbort | 3 | Abort button was selected | | hslRetry | 4 | Retry button was selected | | hslIgnore | 5 | Ignore button was selected | | hslYes | 6 | Yes button was selected | | hslNo | 7 | No button was selected | |
| Shell(  pathname,  windowstyle,  concurrency  [,eventObj]  [,exitCode]) | Runs an executable (exe, com, bat) and returns a non-zero value if the function was successful; otherwise it returns zero (0). The Shell function runs other programs synchronously or asynchronously as specified by the parameter concurrency.   Parameter pathname  The name of the program to execute and any required arguments or command-line options; may include directory and drive (string).    windowstyle  The parameter windowstyle specifies for graphical user interface (GUI) processes the style of the window in which the program is to run as follows (integer):     | Name | Value | Meaning | | hslHide | 1 | Hides the window and activates another window. | | hslShow | 2 | Activates the window and displays it in its current size and position. | | hslShowMaximized | 3 | Activates the window and displays it as a maximized window. | | hslShowMinimized | 4 | Activates the window and displays it as a minimized window. |     concurrency  The parameter concurrency specifies the concurrency of the program to execute as follows (integer):     | Name | Value | Meaning | | hslSynchronous | 1 | The execution of the running HSL program is blocked until the program to execute terminates. | | hslAsynchronous | 2 | The execution of the running HSL program will not be blocked until the program to execute terminates. |     eventObj  The optional reference to an event object allows the method to block until completion of the asynchronous executable completes (event).    exitCode  A reference to a variable to retrieve the termination status of the executable (variable).   Return If the function succeeds, the return value is non-zero.  If the function fails, the return value is zero (0). |
| Fork(entryPoint) | The Fork function creates a new thread for an HSL program. The creating thread must specify the entry point to the new thread. Typically, the entry point is the name of a function defined in the HSL source code. This function takes no arguments and returns no value. If a function has not been specified as synchronized, a program cannot have multiple threads simultaneously executing the same function.   Parameter entryPoint  The name of the entry point to the new thread (string).   Return If the function succeeds, the return value is a handle (type variable) to the new thread.  If the function fails, the return value is zero (0). |
| Join(  handles,  timeout) | The Join function returns when one of the following occurs:   * All of the specified thread handles (or task identifiers)   are in the signaled state. * The time-out interval elapses.    Parameter handles  A reference to a single variable or to an array of variables containing thread handles (or task identifiers) returned by the [Fork](6. Functions#built-in-library-functions) (or [ActivateXxx](11. Scheduler#workflow-relevant-data)) function (single variable, or array of variables).    timeout  Specifies the amount of time to wait for all thread handles to be signaled (in seconds, non-negative floating-point number).   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout). |
| GetBarcodeJoker(  barcodeJokerKey) | Returns the value for the barcode joker mapped to the selected key (string).   Parameter barcodeJokerKey  Specifies the key that identifies the barcode joker value (string). |
| GetType(var) | The GetType function retrieves the type of the value of a variable.   Parameter var  A reference to a variable (integer, float or string).   Return One of the following string valued constants that indicates the type of the value of a variable:     | Name | Value | Meaning | | hslInteger | "i" | The value is an integer | | hslFloat | "f" | The value is a float | | hslString | "s" | The value is a string | |  | "" | The value has no type | |
| GetTime(format) | The GetTime function returns a string that contains the formatted time.   Parameter format  A formatting string (string).  The value and meaning of the formatting codes for GetTime are listed below. If the formatting string is empty or an invalid format, the ISO format "%H:%M:%S" is used.    %H  Hour in 24-hour format (00 - 23).  %I  Hour in 12-hour format (01 - 12).  %M  Minute as decimal number (00 - 59).  %p  Current locales A.M./P.M. indicator for 12-hour clock.  %S  Second as decimal number (00 - 59).  %X  Time representation for current locale.   Return A string that contains the formatted time. |
| GetDate(format) | The GetDate function returns a string that contains the formatted date.   Parameter format  A formatting string (string).  The value and meaning of the formatting codes for GetDate are listed below. If the formatting string is empty or an invalid format, the ISO format "%Y-%m-%d" is used.    %a  Abbreviated weekday name.  %A  Full weekday name.  %b  Abbreviated month name.  %B  Full month name.  %d  Day of month as decimal number (01 - 31).  %m  Month as decimal number (01 - 12).  %x  Date representation for current locale.  %y  Year without century, as decimal number (00 - 99).  %Y  Year with century, as decimal number.   Return A string that contains the formatted date. |
| GetMethodFileName( ) | The GetMethodFileName function retrieves the path and name of the topmost HSL source file that includes the current HSL source file. Usually, this is the name of the file containing the method.   Return The path and name of the topmost HSL source file that includes the current HSL source file. |
| GetFileName( ) | The GetFileName function retrieves the path and name of the current HSL source file.   Return The path and name of the current HSL source file. |
| GetFunctionName( ) | The GetFunctionName function retrieves the name of the current HSL function.   Return The name of the current HSL function. |
| GetLineNumber( ) | The GetLineNumber function retrieves the current line of the current HSL source file.   Return The current line of the current HSL source file (string). |
| GetRowNumber( ) | The GetRowNumber function retrieves the current row of the current HSL source file.   Return The current row of the current HSL source file (string; "0" if the current HSL source file contains no row information). |
| GetColumnNumber( ) | The GetColumnNumber function retrieves the current column of the current HSL source file.   Return The current column of the current HSL source file (string; "0" if the current HSL source file contains no column information). |
| GetBinPath( ) | The GetBinPath function retrieves the Vector binary path.   Return The Vector binary path (fully qualified e.g., C:\Program Files\HAMILTON\Bin). |
| GetConfigPath( ) | The GetConfigPath function retrieves the Vector configuration path.   Return The Vector configuration path (fully qualified e.g., C:\Program Files\HAMILTON\Config). |
| GetLabwarePath( ) | The GetLabwarePath function retrieves the Vector labware path.    Return:  The Vector labware path (fully qualified, e.g., C:\Program Files\HAMILTON\Labware). |
| GetLibraryPath( ) | The GetLibraryPath function retrieves the Vector library path.   Return The Vector library path (fully qualified e.g., C:\Program Files\HAMILTON\Library). |
| GetMethodsPath( ) | The GetMethodsPath function retrieves the Vector methods path (contains deck layout and method files).   Return The Vector methods path (fully qualified, e.g., C:\Program Files\HAMILTON\Methods). |
| GetLogFilesPath( ) | The GetLogFilesPath function retrieves the Vector log files path (contains runtime generated log files).   Return The Vector log files path (fully qualified, e.g., C:\Program Files \HAMILTON\LogFiles). |
| GetSystemPath( ) | The GetSystemPath function retrieves the Vector system path (contains system files).   Return The Vector system path (fully qualified, e.g., C:\Program Files \HAMILTON\System). |
| GetLanguage() | The GetLanguage function retrieves the Vector language (returns a three-letter symbol; refer to ISO standard 639 for a list of symbols).   Return The Vector language. |
| GetIVDSystem( ) | The GetIVDSystem function retrieves the IVD System installed flag from the System Registry (integer).   Return Return value = 0 or 1 (default = 0, if not present). |
| GetUniqueRunId( ) | The GetUniqueRunId function returns the unique ID of the current run (string), e.g., "42d75f353ff549ecb681121e81306741". |
| GetHWnd( ) | The GetHWnd function returns the application's main window handle (integer). |
| SearchPath(  fileName) | The SearchPath function searches for the specified file.   Parameter fileName  The name of the file to search for (string). Receives the path and file name of the file found.  The name of the file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory.  2) in the directory that is listed under the registry key Methods.  3) in the directory that is listed under the registry key Library.  4) in the directories that are listed in the PATH environment variable.   Return If the function succeeds, the return value is the path name of the first file found (can be an empty string if the file was not found). |
| AlignSequences(  maxOnly  [, ... ]) | Aligns the max. number of positions - allowed to process per step - of the specified sequences, and optionally aligns the current total number of positions of the sequences, too.   Parameter maxOnly  Specifies whether only the max. number of positions - allowed to process per step - of the sequences should be aligned (integer; hslTrue or hslFalse). If maxOnly evaluates to false, the current total number of positions of the sequences are also aligned and uses the smallest of the given sequences as the driving sequence.    [...]  Variable argument list of comma separated sequence-multiplicity-pairs (integer).   Example  ``` AlignSequences(hslTrue, tips, 1, samples, 1, plate, 2); ``` |
| GetUserName( ) | The GetUserName function retrieves the name of the current user. This is the name of the user currently logged onto the system.   Return If the function succeeds, the return value is the name of the user currently logged onto the system. |
| AddCheckSum(  fileName,  commentDelimiter) | The AddCheckSum function computes the checksum of the specified file and writes the checksum value to the end of the file.   Parameter fileName  The pathname of the file (string).    commentDelimiter  The single-line comment delimiter(string), e.g., "//".   Return Non-zero if the function succeeds; otherwise zero (0).   Requirements Access right: AllAccess or Programmer.   Remarks Use a checksum to test the validity of the data. |
| VerifyCheckSum(  fileName) | The VerifyCheckSum function verifies the checksum value of the specified file.   Parameter fileName  The pathname of the file (string).   Return Non-zero if the verification completed successfully; otherwise zero (0).   Remarks Use a checksum to test the validity of data. |
| RegisterAbortHandler(  abortHandler) | The RegisterAbortHandler function registers abortHandler as a custom HSL function called before a method is aborted. One or more abort handlers can be registered.  A custom HSL abort handler can take no arguments and should neither return a value nor raise an exception.   Parameter abortHandler  The name of the HSL function called before a method is aborted (string).   Example  ``` namespace MyLib {     function OnAbortMyLib()     {         // cleanup     } }  function OnAbortMain() {     // cleanup }  method Main() {     RegisterAbortHandler("MyLib::OnAbortMyLib");     RegisterAbortHandler("OnAbortMain"); } ``` |
| UnregisterAbortHandler(  abortHandler) | The UnregisterAbortHandler function unregisters abortHandler as a custom HSL function called before a method is aborted.   Parameter abortHandler  The name of the HSL function to be unregistered (string). |
| GetVectorDbTrackerObject( ) | Returns the Vector Database Tracker object (object == IHxVectorDbTracking\*). |
| GetRecordsetObject( ) | Returns the recordset object associated with the current data access context (object). |
| GetSequenceObject( ) | Returns the sequence object (object). |
| GetExecutorObject( ) | Returns the executor object associated with the current execution context (object == IHxExecute\*). |
| GetSimulationMode( ) | Returns the simulation mode (0 = simulation off, 1 = full simulation). |
| GetTimeScaleFactor( ) | Returns the current time scale factor (float; defaults to 1.0).  The time scale factor is used to scale:  - task dependencies  - activity durations Remark Timer durations can be scaled using the optional parameter 'scale' in the timer.SetTimer( ) function. |
| SetTimeScaleFactor(  timeScaleFactor ) | Sets the current time scale factor (float; defaults to 1.0).  If the simulation mode is switched on, the time scale factor is used to scale:  - task dependencies  - activity durations Parameter timeScaleFactor  [in] The new time scale factor (float; must be greater than zero). Remark Timer durations can be scaled using the optional parameter 'scale' in the timer.SetTimer( ) function. |
| IsDBNull(  value) | Returns an indication whether the specified variable is of type null (VT\_NULL). Parameter value  [in] A variable. Return Non-zero if the specified variable is of type null (VT\_NULL); otherwise zero (0). |
| SetDBNull(  value) | Sets the value of the specified variable to a null value (VT\_NULL). Parameter value  [in/out] A variable. |
| GetCommState(port) | The GetCommState function retrieves the configuration information for a specified communications resource. The structure that contains the configuration information looks as shown below. The entries of the structure that retrieve the configuration information must be accessible in the local scope.   Parameter port  The communications resource opened during the file-Open operation (file).   Return Non-zero if the function succeeds; otherwise zero (0). |
| SetCommState(  port,  cfgFile) | The SetCommState function configures a communications resource according to the specifications in a structure that contains the configuration information. The structure that contains the configuration information must look as shown below. Each entry in the structure is optional and overwrites the default value in parentheses.   Parameter port  The communications resource opened during the file-Open operation (file).    cfgFile  The name of the file that contains the configuration information (string; optional). If this parameter is omitted, the entries in the structure that contains the configuration information must be accessible in the local scope.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetCommTimeouts(  port) | The GetCommTimeouts function retrieves the time-out parameters for all read and write operations for a specified communications resource. The structure that contains the time-out information looks as shown below. The entries of the structure that retrieve the configuration information must be accessible in the local scope.   Parameter port  The communications resource opened during the file-Open operation (file).   Return Non-zero if the function succeeds; otherwise zero (0). |
| SetCommTimeouts(  port,  cfgFile) | The SetCommTimeouts function sets the time-out parameters for all read and write operations on a specified communications resource. The structure that contains the time-out information must look as shown below. Each entry in the structure is optional and overwrites the default value in parentheses.   Parameter port  The communications resource opened during the file-Open operation (file).    cfgFile  The name of the file that contains the time-out information (string; optional). If this parameter is omitted, the entries in the structure that contains the time-out information must be accessible in the local scope.   Return Non-zero if the function succeeds; otherwise zero (0). |
| Translate(  text) | This function handles translation of a text. If there exists a translation of the text given by the text parameter, the function returns the translated string, else the original text is returned.   Parameter text  The text to translate (string).   Return Returns the translated text if available, else returns the original text.   Example Assume that the method was written in English and the parameter `text` holds the English phrase "This is an English text".   ``` variable text; variable translatedText; text = "This is an English text";  translatedText = Translate(text); ```     If for example a German translation of the method's texts like "This is an English text" is available and the language is set to German, the function `Translate()` returns the translated phrase "Dies ist ein deutscher Text".  If no translation is found, `Translate()` returns the original phrase "This is an English text". |
| GetDeviceRef(  systemDeckLayoutName, instrumentDeckName)    GetDeviceRef(  instrumentKeyName) | Returns a reference to the global device with the specified system deck layout file name and contained instrument deck name. Parameter systemDeckLayoutName  The name of a system deck layout file (.lay) containing one or more single deck layouts (string; can be empty). The name of the system deck layout file can be relative or absolute.  The system deck layout file is searched in the following directories in the following sequence:   1. In the same directory of the file that contains    the declaration of the device object, and then in the directories of whatever    files that include that file. 2. In the directory that is listed under the registry    key Methods. 3. In the directory that is listed under the registry    key Library. 4. In the directories that are listed in the PATH    environment variable.   If the name of the system deck layout file is empty, the first device with a matching instrument deck name contained in its system deck layout file is returned.    instrumentDeckName  The name of a particular deck layout of in the system deck (string).    instrumentKeyName  The key name of an instrument registered in the registry (string). Return The reference to the global device with the specified system deck layout file name and contained instrument deck name if the function succeeds, otherwise the element function device.IsNullDevice( ) returns hslTrue. Example  ``` device ML_STAR("SystemLayout.lay", "ML_STAR", hslTrue); //... function MyFunc() void {     device ML_STAR_Ref("", "", hslTrue);     ML_STAR_Ref = GetDeviceRef("SystemLayout.lay", "ML_STAR");     if (!ML_STAR_Ref.IsNullDevice())     {         //...     }     //... } ``` |

---

## MessageBox Examples

The message box function displays a message to the user. By default, the message box displays an OK button and is modal. An optional third parameter enables the specification of any combination of predefined icons and buttons.

### Example: Confirmation Dialog

```csharp
variable type, answer;
string message, title;

message = "Abort the method ?";
title = "Method : CreateElisa.hsl";
type = hslYesNo | hslExclamation;

answer = MessageBox(message, title, type);
if (hslYes == answer)
    abort;
```

---

## InputBox Examples

The input box provides a text field to enter an answer in response to the prompt. The input box displays an OK button, and it is modal. Enter a value and select OK to close the box and continue.

### Example: User Name Input

```csharp
string user;
user = InputBox("Enter your name here:", "Input Box", "s");
```

---

## Shell Function Examples

The Shell function uses these arguments:

* The program to be started (including any command-line options)
* The style of the window the program runs in (for graphical user interface programs)
* The concurrency of the program to start (i.e., a program started with concurrency 'hslAsynchronous' might not finish executing before the statements following the Shell Function are executed)

### Example 1: Synchronous Execution Loop

```csharp
method Main()
{
    variable pgmIndex;    // program index
    variable retVal;      // return value
    variable windowStyle; // window style
    variable concurrency; // concurrency
    string pgmName;       // the name of the program to execute
    string cmdLine;       // command-line options
    string pathname;      // the name of the program to execute and
    // any command-line options

    windowStyle = hslShow;
    concurrency = hslSynchronous;
    pgmName = "C:\\PROGRAM FILES\\HAMILTON\\BIN\\HXRUN.EXE ";
    cmdLine = "/T C:\\PROGRAM FILES\\HAMILTON\\METHODS\\T092";
    pathname = pgmName + cmdLine;

    for (pgmIndex = 0; pgmIndex < 4; pgmIndex++)
    {
        Trace("Running program ", pathname + IStr(pgmIndex));
        retVal = Shell(pathname + IStr(pgmIndex), windowStyle, concurrency);
        if (retVal == 0)
        {
            string errorMessage;
            errorMessage = "Failed to start program ";
            errorMessage = errorMessage + pathname;
            errorMessage = errorMessage + IStr(pgmIndex);
            MessageBox(errorMessage, "ERROR", hslError);
            break;
        }
    }
}
```

### Example 2: Asynchronous Fork/Join Pattern

```csharp
function Fork(string programs[])
{
    variable i(0);                         // program index
    variable windowStyle(hslShow);         // window style
    variable concurrency(hslAsynchronous); // concurrency
    event events[];                        // synchronization events
    variable retVal(0);

    Trace("+Fork");

    events.SetSize(programs.GetSize());

    for (i = 0; i < programs.GetSize(); i++)
    {
        Trace("Starting program ", programs[i]);
        retVal = Shell(programs[i], windowStyle, concurrency, events[i]);
        if (0 == retVal)
        {
            Trace("Shelling out program ", programs[i], " failed");
            events[i].SetEvent();
        }
    }

    Trace("-Fork");

    return(events);
}

function Join(event events[])
{
    variable i(0);        // event index
    variable timeout(60); // timeout in seconds

    Trace("+Join");

    for (i = 0; i < events.GetSize(); i++)
    {
        Trace("Waiting for event ", events[i]);
        if (0 == events[i].WaitEvent(timeout))
        {
            Trace("Waiting for event ", events[i], " failed");
        }
        timeout = 10;
    }

    Trace("-Join");
}

method Main()
{
    variable i(0);          // program index
    variable numberOfPrograms(4); // number of programs to execute asynchronously
    string programs[](4);   // names of programs to execute asynchronously
    event events[](4);      // synchronization events
    string cmdLine;         // command-line options
    string pathname;        // name of program to execute and any
    // command-line options
    string pgmName;         // the name of the program to execute

    Trace("+Main");

    pgmName = "C:\\PROGRAM FILES\\HAMILTON\\BIN\\HXRUN.EXE ";
    cmdLine = "/t C:\\PROGRAM FILES\\HAMILTON\\METHODS\\T0387_";
    pathname = pgmName + cmdLine;

    for (i = 0; i < numberOfPrograms; i++)
        programs[i] = pathname + IStr(i+1);

    events = Fork(programs);

    // ...

    Join(events);

    // ...

    Trace("-Main");
}
```

---

Structure containing the configuration and time-out information, respectively:

```csharp
namespace SerialCommunicationsControlSettings
{
    variable BaudRate (9600); // current baud rate
    variable fBinary (1); // binary mode, no EOF check
    variable fParity (0); // enable parity checking
    variable fOutxCtsFlow (0); // CTS output flow control
    variable fOutxDsrFlow (0); // DSR output flow control
    variable fDtrControl (0); // DTR flow control type
    variable fDsrSensitivity (0); // DSR sensitivity
    variable fTXContinueOnXoff (1); // XOFF continues Tx
    variable fOutX (0); // XON/XOFF out flow control
    variable fInX (0); // XON/XOFF in flow control
    variable fErrorChar (0); // enable error replacement
    variable fNull (0); // enable null stripping
    variable fRtsControl (0); // RTS flow control
    variable fAbortOnError (0); // abort on error
    variable XonLim (2048); // transmit XON threshold
    variable XoffLim (512); // transmit XOFF threshold
    variable ByteSize (8); // number of bits/byte, 4-8
    variable Parity (0); // 0-4=no,odd,even,mark,space
    variable StopBits (0); // 0,1,2 = 1, 1.5, 2
    variable XonChar (17); // Tx and Rx XON character
    variable XoffChar (19); // Tx and Rx XOFF character
    variable ErrorChar (0); // error replacement character
    variable EofChar (0); // end of input character
    variable EvtChar (0); // received event character
}
```

```csharp
namespace SerialCommunicationsTimeoutSettings
{
    variable ReadIntervalTimeout  (hslInfinite); // maximum time between read chars
    variable ReadTotalTimeoutMultiplier (hslInfinite); // multiplier of characters
    variable ReadTotalTimeoutConstant (10.000); // constant in seconds
    variable WriteTotalTimeoutMultiplier (0.000); // multiplier of characters
    variable WriteTotalTimeoutConstant (10.000); // constant in seconds
}
```

#### Remarks

A value of hslInfinite for ReadIntervalTimeout, combined with zero values
for both the ReadTotalTimeoutConstant and ReadTotalTimeoutMultiplier members,
specifies that the read operation is to return immediately with the characters
that have already been received, even if no characters have been received.

If an application sets ReadIntervalTimeout and ReadTotalTimeoutMultiplier
to hslInfinite and sets ReadTotalTimeoutConstant to a value greater than
zero and less than hslInfinite, one of the following occurs when the ReadRecord
function is called:

If the input buffer contains any characters, ReadRecord returns immediately
with the characters in the buffer.

If the input buffer contains no characters, ReadRecord waits until a
character arrives and then returns immediately.

If no character arrives within the time specified by ReadTotalTimeoutConstant,
ReadRecord times out.

#### Examples

1)

```csharp
method Main()
{
    file port;
    variable io;
    port.SetDelimiter(hslAsciiText);
    port.AddField(1, io, hslString);
    port.Open("COM2 9600,S,7,2,N,LF", hslWrite);
    SetCommState(port, "DCB.hsl");                    // init from configuration file

    // ...
}
```

2)

```csharp
method Main()
{
    variable ReadIntervalTimeout(hslInfinite);
    variable ReadTotalTimeoutMultiplier(hslInfinite);
    variable ReadTotalTimeoutConstant(20.000);
    file port;
    variable io;

    port.SetDelimiter(hslAsciiText);
    port.AddField(1, io, hslString);
    port.Open("COM2 9600,S,7,2,N,LF ", hslWrite);
    SetCommTimeouts(port); // init from local scope

    // ...
}
```

3)

```csharp
method Main()
{
    variable BaudRate (-1);
    variable Parity (-1);
    variable StopBits (-1);

    variable ReadIntervalTimeout (-1);
    variable ReadTotalTimeoutMultiplier (-1);
    variable ReadTotalTimeoutConstant (-1);
    variable WriteTotalTimeoutMultiplier (-1);
    variable WriteTotalTimeoutConstant (-1);

    file port;
    variable io;
    port.SetDelimiter(hslAsciiText);
    port.AddField(1, io, hslString);
    port.Open("COM2 9600,S,7,2,N,LF ", hslWrite);

    GetCommState(port);
    GetCommTimeouts(port);

    Trace("BaudRate = ", BaudRate);
    Trace("Parity = ", Parity);
    Trace("StopBits = ", StopBits);

    Trace("ReadIntervalTimeout = ", ReadIntervalTimeout);
    Trace("ReadTotalTimeoutMultiplier = ", ReadTotalTimeoutMultiplier);
    Trace("ReadTotalTimeoutConstant = ", ReadTotalTimeoutConstant);
    Trace("WriteTotalTimeoutMultiplier = ", WriteTotalTimeoutMultiplier);
    Trace("WriteTotalTimeoutConstant = ", WriteTotalTimeoutConstant);

    // ...
}
```

# 7. Data Element Functions

In HSL, many values are **objects** (such as `string`, `file`, `device`, `sequence`, and `resource`).
Those objects expose two kinds of members:

- **Data elements**: named values you read from the object (for example, a sequence that belongs to a `device` layout)
- **Element functions**: operations you call on the object (for example, `GetLength()`, `Open()`, `ReadRecord()`)

If you are coming from C#/Java/Python, element functions are similar to object methods (`obj.Method()`), but in HSL they are strongly tied to built-in runtime object types.

## Why This Matters

- You use **data elements** when you need to reference object-owned data
- You use **element functions** when you need the object to perform an action or return computed information
- Both use dot notation, but they are not interchangeable

## Quick Comparison

| Concept | Looks like | Purpose | Example |
|---|---|---|---|
| Data element access | `object.member` | Read object-owned data | `Ml_Star.Plate1` |
| Element function call | `object.member(...)` | Execute behavior on object | `port.ReadRecord()` |

This page explains **what they are**, **why they differ from regular functions**, **when to use each**, and **how to write them correctly**.

---

## Data Elements

Data elements are object members that behave like values, not function calls.

In practice, the most common HSL case is `device` objects exposing layout-defined sequences as data elements.
These sequence names come from the loaded layout and are resolved at runtime.

| Type | Data Element | Description |
|------|--------------|-------------|
| `device` | Layout-specific sequences | The data elements supported by a `device` object are the sequences defined in its layout. They are queried from the component represented by the object and are not known until run-time. |

### Accessing Data Elements

To access a data element of a `device` object, use dot notation:

```csharp
sequence_expression :
    sequenceid
    
sequenceid :
    deviceid '.' id
```

The access consists of:
1. The object name (`deviceid`)
2. A period (`.`)
3. The data element name (`id`)

No parentheses are used, because you are reading a member value.

**Rules:**
- The second name must be a data element of the first object's type
- A data element can only be accessed if the object declaration is accessible within the current scope

**Example:**
```csharp
device Ml_Star("SystemDeckLayout.lay", "ML_STAR", hslTrue);
sequence s;
s = Ml_Star.Plate1;    // access Plate1 sequence from device
```

Use data elements when the object already contains the value you need (for example, a known layout sequence), rather than computing or requesting it through a function call.

---

## Element Function Calls

Element functions are callable operations that belong to an object type.

They are different from regular global/user-defined functions because:
- They are invoked **on an object instance** (`obj.Function(...)`)
- The available functions depend on the object type
- They can operate on object state directly

Use element functions when you need behavior: open a port, read data, transform text, query metadata, control resources, etc.

To call an element function on an object, use dot notation with the function name and arguments:

```csharp
function_reference :
    typeid '.' funcid '(' bindings ')'
```

Where `typeid` can be any of:
- `sequenceid`
- `stringid`
- `deviceid`
- `resourceid`
- `dialogid`
- `objectid`
- `arrayid`
- `timerid`
- `eventid`
- `fileid`
- `id`

**Rules:**
- The function name must be an element function of that object type
- An element function can only be called if the object declaration is accessible within the current scope
- Parentheses are required, even when no arguments are passed

**Example:**
```csharp
string s;
s = "Hello World";
variable len;
len = s.GetLength();   // call GetLength() element function on string
```

### When to use normal functions vs element functions

| Use this | When |
|---|---|
| User-defined/global function | Logic is not tied to a specific object type; reusable business/process logic |
| Element function | Operation belongs to an object type and needs that object context/state |

Example:
- `TrimLeadingZeros(barcode)` is a normal function (your reusable logic)
- `barcode.GetLength()` is an element function (built into `string` behavior)

---

## Serial Communications Code Example

This program demonstrates the serial communication with a RS-232 scanner. The program is for demonstration purposes only. It is only intended to prove that cabling is correct, the COM port and the scanner are working. If the bar code data is displayed on the screen while using this program, it only demonstrates that the hardware interface and scanner are working.

The program negotiates with the scanner to use ACK/NAK flow control and STX/ETX data formatting. When the ACK/NAK option is enabled, the executor will not transmit again unless an ACK (ASCII 006) is received after data transmission. If a NAK (ASCII 021) is received, the executor will retransmit the data. When STX/ETX option is enabled, the executor will transmit a STX (ASCII 002) character before transmitting the data and an ETX (ASCII 003) character immediately following a data transmission, and remove a STX immediately preceding data reception and remove an ETX immediately following a data reception.

```csharp
method Main()
{
    file port;              /* communications port */
    variable barcode("");    /* place to read barcodes from the scanner */

    /* Specify the timeout values */

    /*
    Remarks:
    A value of hslInfinite, combined with zero values for both the
    ReadTotalTimeoutConstant and ReadTotalTimeoutMultiplier members,
    specifies that the read operation is to return immediately
    with the characters that have already been received, even if no
    characters have been received.

    If an application sets ReadIntervalTimeout and ReadTotalTimeoutMultiplier
    to hslInfinite and  sets ReadTotalTimeoutConstant to a value greater
    than zero and less than hslInfinite, one of
    the following occurs when the ReadRecord function is called:
    If there are any characters in the input buffer, ReadRecord returns immediately with the characters in the buffer.
    If there are no characters in the input buffer, ReadRecord waits until a character arrives and then returns immediately.
    If no character arrives within the time specified by ReadTotalTimeoutConstant, ReadRecord times out.
    */

    variable ReadIntervalTimeout(hslInfinite);       /* maximum time between read chars */
    variable ReadTotalTimeoutMultiplier(hslInfinite); /* multiplier of characters */
    variable ReadTotalTimeoutConstant(10.000);       /* constant in seconds */
    variable WriteTotalTimeoutMultiplier(0.000);     /* multiplier of characters */
    variable WriteTotalTimeoutConstant(10.000);      /* constant in seconds */

    /* Open the port */

    port.SetDelimiter(hslAsciiText);
    port.AddField(1, barcode, hslString);
    port.Open("COM2 9600,S,7,2,ACK/NAK,STX/ETX", hslWrite);

    /* Set the timeouts */

    SetCommTimeouts(port);

    /* Configure the scanner */

    if (!port.WriteString("999999"))   /* enter configuration mode */
    {
        MessageBox("WriteString failed", "ERROR", hslError);
        abort;
    }
    if (!port.WriteString("118414"))   /* enable fast beep */
    {
        MessageBox("WriteString failed", "ERROR", hslError);
        abort;
    }
    if (!port.WriteString("318515"))   /* optional tone 6 */
    {
        MessageBox("WriteString failed", "ERROR", hslError);
        abort;
    }
    if (!port.WriteString("999999"))   /* exit configuration mode */
    {
        MessageBox("WriteString failed", "ERROR", hslError);
        abort;
    }

    /* Read barcodes */

    while (1)
    {
        barcode = "";
        if (!port.ReadRecord())
        {
            MessageBox("ReadRecord failed", "ERROR", hslError);
            abort;
        }
        Trace("barcode = ", barcode);
    }

    return;
}
```

When using Automation, components are integrated in an HSL method in a way that appears seamless. Working with objects through Automation is similar to working with objects in HSL itself: users set and retrieve object properties and call object functions.

To use Automation in HSL:

1. refer to the components object library.
2. Create an instance of a class that defines an object in the components object library by using its [CreateObject()](7. Data Element Functions#object) function and assign it to an object variable.

Example:

```csharp
   // declare objects
   object outlook;
   object mail;
   // create objects
   outlook.CreateObject("Outlook.Application");
   mail = outlook.CreateItem(outlook.olMailItem);
   ```
3. Work with the new object by setting its properties and applying
   its functions.

   Example:

```csharp
   // use objects
   mail.To = "bandenmatten@hamilton.ch";
   mail.Subject = "Subject of mail message";
   mail.Body = "Body of mail message";
   mail.Send();
   ```
4. Release the memory that was allocated to the object variable by
    using its [ReleaseObject()](7. Data Element Functions#object) function.  
   (only needed in special situations, see notes below)

   Example:

```csharp
   // release objects
   mail.ReleaseObject();
   outlook.ReleaseObject();
   ```

Notes:

* HSL supports the automation types listed in [Automation Types](#automation-types) below.
* To intercept the events launched by an Automation component in HSL (see [Working with Events](#working-with-events) below).
* The created objects are automatically released in HSL when the last object reference runs out of scope. Explicit release is only needed in special situations (see [ReleaseObject()](7. Data Element Functions#object) function).

---

## Working with Events

HSL can automatically handle asynchronous notifications from Automation objects through events if the Automation server uses the connection point method for event notification. HSL makes it easy to develop methods that can handle these notifications. HSL reads the component type library and automatically connects to the default outgoing dispatch interface.

To intercept the events launched by an Automation component in HSL, perform these steps:

1.) Consult the components object library.

2.) Create an instance of a class that defines an object in the components object library by using its [CreateObject()](7. Data Element Functions#object) function and assign it to an object variable. Set the value of the parameter `withEvents` to `hslTrue`.

```csharp
// declare objects
variable withEvents(hslTrue);
object outlook;
// create objects
outlook.CreateObject("Outlook.Application", withEvents);
```

3.) Create an event handler function. All the event handler functions must reside in the same namespace as the object sourcing events. All the event handler functions associated with an object sourcing events will have the object name followed by an underscore as a prefix. The signature of the event handler function must conform to the signature of the associated function which is defined in the components object library.

```csharp
function outlook_ItemSend(object item, variable cancel)
{
    // write code to handle event here
}
```

### Event Remarks

* HSL supports the automation types listed in [Automation Types](#automation-types) below.
* HSL does not support events having in/out or out parameters (event will be ignored).

---

## Automation Types

HSL supports the following subset of the automation types for COM interop:

### Basic Types

| HSL Data Type | Automation Type | Description |
|---------------|-----------------|-------------|
| `variable` | VT_UI1 | Unsigned char (Byte) |
| `variable` | VT_I2 | Signed 8-bit integer |
| `variable` | VT_I4 | Signed 32-bit integer |
| `variable` | VT_R4 | 4-byte floating point |
| `variable` | VT_R8 | 8-byte floating point |
| `variable` | VT_INT | Signed machine integer |
| `variable` | VT_DATE | Date and time (double-precision; midnight Jan 1, 1900 = 2.0) |
| `variable` | VT_BOOL | Boolean (True=-1, False=0) |
| `variable`, `string` | VT_BSTR | Binary string |
| `variable` | VT_DECIMAL | 16-byte fixed point (converts to VT_R8) |
| `object` | VT_DISPATCH | IDispatch*, pointer to an object |
| `object` | VT_UNKNOWN | IUnknown*, pointer to IUnknown interface |
| `variable` | VT_USERDEFINED | User-defined type (enums only) |

### By-Reference Types (VT_BYREF)

| HSL Data Type | Automation Type | Description |
|---------------|-----------------|-------------|
| `variable` | VT_BYREF \| VT_UI1 | Pointer to unsigned char |
| `variable` | VT_BYREF \| VT_I2 | Pointer to signed 8-bit integer |
| `variable` | VT_BYREF \| VT_I4 | Pointer to signed 32-bit integer |
| `variable` | VT_BYREF \| VT_R4 | Pointer to 4-byte float |
| `variable` | VT_BYREF \| VT_R8 | Pointer to 8-byte float |
| `variable` | VT_BYREF \| VT_INT | Pointer to signed machine integer |
| `variable` | VT_BYREF \| VT_DATE | Pointer to date/time value |
| `variable` | VT_BYREF \| VT_BOOL | Pointer to boolean |
| `variable`, `string` | VT_BYREF \| VT_BSTR | Pointer to binary string |
| `variable` | VT_BYREF \| VT_DECIMAL | Pointer to 16-byte fixed point |
| `object` | VT_BYREF \| VT_DISPATCH | IDispatch**, pointer to object pointer |
| `object` | VT_BYREF \| VT_UNKNOWN | IUnknown**, pointer to IUnknown pointer |
| `variable` | VT_BYREF \| VT_VARIANT | VARIANT*, pointer to another VARIANT |

### Array Types (VT_ARRAY)

| HSL Data Type | Automation Type | Description |
|---------------|-----------------|-------------|
| `variable[]` | VT_ARRAY \| VT_UI1 | SAFEARRAY* of VT_UI1 |
| `variable[]` | VT_ARRAY \| VT_I2 | SAFEARRAY* of VT_I2 |
| `variable[]` | VT_ARRAY \| VT_I4 | SAFEARRAY* of VT_I4 |
| `variable[]` | VT_ARRAY \| VT_R4 | SAFEARRAY* of VT_R4 |
| `variable[]` | VT_ARRAY \| VT_R8 | SAFEARRAY* of VT_R8 |
| `variable[]` | VT_ARRAY \| VT_INT | SAFEARRAY* of VT_INT |
| `variable[]` | VT_ARRAY \| VT_DATE | SAFEARRAY* of VT_DATE |
| `variable[]` | VT_ARRAY \| VT_BOOL | SAFEARRAY* of VT_BOOL |
| `variable[]`, `string[]` | VT_ARRAY \| VT_BSTR | SAFEARRAY* of VT_BSTR |
| `variable[]` | VT_ARRAY \| VT_DECIMAL | SAFEARRAY* of VT_DECIMAL |
| `object[]` | VT_ARRAY \| VT_DISPATCH | SAFEARRAY* of VT_DISPATCH |
| `variable[]`, `object[]` | VT_ARRAY \| VT_VARIANT | SAFEARRAY* of VT_VARIANT |
| `variable[]`, `object[]` | VT_ARRAY \| VT_BYREF | SAFEARRAY**, pointer to array |

---

## GUIs and Visual Libraries

VENUS editors can be hard for routine users to navigate directly. For production-facing workflows, consider a GUI layer to simplify operation and standardize launch behavior.

### GUI Options

- **Hamilton Dashboard**: Desktop GUI for organizing/launching methods, managing logs, and tracking runtime and maintenance.
- **Application Launcher**: Shortcut-style launcher for STAR/NIMBUS/VANTAGE methods with configurable icons and command-line options.
- **Method Manager**: Touch-friendly method selection/organization with icon and color mapping.

### Selection Guidance

- For formal products, use formally released and version-controlled GUI software.
- Prefer solutions that minimize operator navigation complexity.
- Ensure installers and deployment prerequisites are documented with the method package.

### Visual Libraries

When workflows use NTRs, plate stacking, or specialized plate/tip mapping, visual libraries can improve both runtime visibility and advanced sequence/labware control.


## Built-In Element Functions

Objects of the types `variable`,
`sequence`, `string`,
`device`, `resource`,
`dialog`, `object`,
`timer`, `event`,
`file`, and `error`
as well as dynamic arrays containing objects of the preceding types have
pre-defined element functions. Their names are reserved.

Terms used to describe element functions of objects of type `sequence`:

current : The current
position in this sequence

next : The next position
in this sequence

used : The
number of positions in this sequence processed by the last single step

count : The current
total number of positions in this sequence

total : The total
number of positions in this sequence

All positions are represented by 1-based indices. The current position
will only be updated by the explicit call to one of the functions sequence.SetCurrentPosition(),
sequence.GetNext(), sequence.Increment(), sequence.Operator++() or sequence.Operator--().
The used positions is always updated automatically after a step using
this sequence completed.

Element functions are:

### variable

| Element function | Description |
| --- | --- |
| Operators defined for string types are:  =, +, <, <=, ==, >=, >    Operators defined for integer and floating point types are:  =, +, -, \*, /, %, ^, <, <=, ==, >=, > | Refer to operators. |

### sequence

| Element function | Description |
| --- | --- |
| GetTotal( ) | Returns the total number of positions in this sequence. |
| GetCount( ) | Returns the current total number of positions. |
| SetCount(newCount) | 1. case: 0 < newCount <= total  Sets the current total number of positions in this sequence to the value newCount.    2. case: newCount <= 0  Sets the current total number of positions in this sequence to the value zero (0).    3. case: total < newCount  Sets the current total number of positions in this sequence to the value total.   Parameter newCount  The new current total number of positions in this sequence (unsigned integer). An integer value that is greater than 0 and less than or equal to the value returned by sequence.GetTotal().   Return The new current total number of positions in this sequence.   Remark By setting the current total number of positions of a sequence, the sequence almost always shrinks, but never grows.  Manipulations to a sequence from HSL are not written to the deck layout definition file. |
| GetCurrentPosition( ) | Returns the current position (1-based index). The value zero defines the invalid position. |
| SetCurrentPosition(pos) | First case: 0 < pos <= count  Sets pos as the current position.    Second case: pos <= 0 || count < pos  Sets 0 as the current position.   Parameter pos  The current position (unsigned integer).   Return The current position. |
| GetNext( ) | First case: 0  Sets the current position on the next position in iteration order.    Second case: current = count  Sets the current position to zero (0).    Third case: current = 0  The current position stays at zero (0).   Return The current position. |
| GetMax( ) | Returns the maximum number of positions that are permitted to process per step. |
| SetMax(max) | First case: 0 < max <= count  Sets the max. number of positions that are permitted to process per step to the value max.    Second case: max <= 0  Sets the max. number of positions that are permitted to process per step to the value zero (0).    Third case: count < max  Sets the max. number of positions that are permitted to process per step to the value count.   Parameter max  The max. number of positions that are permitted to process per step (unsigned integer).   Return The max. number of positions that are permitted to process per step. |
| Increment(inc) | Increments the current position by inc positions in iteration order.  First case: 0 < current + inc <= count  Sets the current position to current + inc.    Second case: current + inc <= 0 || count < current + inc  Sets the current position to zero (0).   Parameter inc  The increment (signed integer).   Return The current position. |
| CopySequence(seq) | Overwrites the state of this sequence object with the state of another sequence.   Parameter seq  The sequence whose state should overwrite the state of this sequence object. |
| OperatorAssignSeq(seq) | The assignment (=) assigns another sequence to this sequence object.   Parameter seq  The sequence that should be assigned to this sequence object.   Example  ``` sequence s;  s = ML_STAR.Samples; ``` |
| Operator++( ) | The ++ operator increments the current position of the calling object to  current + used    The call of the ++ operator is equivalent to the call of the function Increment(used). |
| Operator--( ) | The -- operator decrements the current position of the calling object to    current - used    The call of the -- operator is equivalent to the call of the function Increment(- used). |
| RemoveAt(pos) | Removes the labware item at the position pos.   Parameter pos  The position at which the item is to be removed (unsigned integer).   Remark Manipulations to sequences from HSL are not written to the deck layout definition file. |
| DeleteLabware(labId) | Deletes all items for the specified labware id in the sequence. Parameter labId  The name of the labware to delete (string). |
| InsertAt(pos, labId, posId) | Inserts specified labware item at position pos.   Parameter pos  The position at which the item is to be inserted (unsigned integer). 0 = at beginning of sequence.    labId  The name of the item to be inserted (string).    posId  The position of the item to be inserted (string).   Remark Manipulations to sequences from HSL are not written to the deck layout definition file. |
| Add(  labId,  posId  [,deviceContext]) | Adds the labware item with the name labId and the position posId at the end of the sequence.   Parameter labId  The name of the item to be added (string).    posId  The position of the item to be added (string).    deviceContext  An optional device context of the sequence (device). If supplying this optional parameter, the function raises an error if the labware item being added doesn't exist in the device's deck layout.   Remark Manipulations to sequences from HSL are not written to the deck layout definition file.    Max and Count are maintained if Max and Count was equal to Total. |
| LookupPosition(  labId,  posId,  start,  forward) | Looks up a specified labware position.   Parameter labId  The name of the labware to be looked up (string).    posId  The name of the position to be looked up (string). If this parameter is empty, only the name of the labware is taken as the searching criteria.    start  The starting position for the lookup (integer; 1-based).    forward  Indicates whether to search forward or backward (integer; 0 = backward, 1 = forward).   Return The sequence position if the specified labware position has been found (integer; 1-based); otherwise 0. |
| GetLabwareId( ) | Returns the labware identifier of the item at the current position.   Return The labware identifier of the item at the current position (string). An empty string, if the current position is invalid (0). |
| GetPositionId( ) | Returns the position identifier of the item at the current position.   Return The position identifier of the item at the current position (string). An empty string, if the current position is invalid (0). |
| GetUsedPositions( ) | Returns the number of positions in this sequence that were processed by the previous step. |
| SetUsedPositions(usedPositions | Sets the number of positions in this sequence that was processed by the previous step. |
| Edit(  deviceContext,  title,  prompt,  timeout,  initFromCfg,  first,  last,  editable,  cfgFile) | The Edit function provides a way to edit a sequence graphically.   Parameter deviceContext  The device context of the sequence (device).    title  The title of the edit sequence dialog box (string).    prompt  The prompt of the edit sequence dialog box (string).    timeout  Specifies the amount of time to wait before the edit sequence dialog box is automatically dismissed without any user intervention (in seconds, non-negative floating-point number).    initFromCfg  Specifies whether the sequence should be initialized from a configuration file (integer; hslTrue or hslFalse).    first  The first position in the sequence (integer). An integer number, that is greater than or equal to 1 and less than or equal to sequence.GetCount().    last  The last position in the sequence (integer). An integer number, that is greater than or equal to 0 and less than or equal to sequence.GetCount().    editable  Specifies whether sequence editing by the user is enabled (integer).    cfgFile  The name of the file that contains the persisted configuration information of the sequence (string).  The name of the configuration file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.  If initFromCfg is enabled and the configuration file name is empty the name returned by the function GetMethodFileName - the extension hsl replaced by mdb - is used as default configuration file name.   Remark Manipulations to a sequence from HSL are not written to the deck layout definition file. |
| Edit2(  deviceContext,  title,  prompt,  timeout,  sound,  initFromCfg,  editedSeqence,  editable,  cfgFile) | The Edit2 function displays the Edit Sequence Dialog, which shows the deck layout with all the sequence positions of the original sequence (the sequence on which this element function is called). The sequence positions can be enabled/disabled on the deck layout in a graphical manner using the mouse.   Parameter deviceContext  The device context of the sequence (device).    title  The title of the edit sequence dialog box (string).    prompt  The prompt of the edit sequence dialog box (string).    timeout  Specifies the amount of time to wait before the edit sequence dialog box is automatically dismissed without any user intervention (in seconds, non-negative floating-point number).    sound  Specifies the name of the sound file (\*.wav) to play (string).  If the sound name is an empty string, no sound is played.    initFromCfg  Specifies whether the original sequence should be initialized from a configuration file (integer; hslTrue or hslFalse).    editedSeqence  The sequence object that contains the edited sequence positions (sequence).  All the sequence positions that are pre-filled in this sequence are initially enable and displayed as highlighted positions on the deck layout in the Edit Sequence Dialog.  After closing the Edit Sequence Dialog, this sequence object contains all the sequence positions that were enabled and highlighted immediately before closing the dialog.    editable  Specifies whether sequence editing by the user is enabled (integer).    cfgFile  The name of the file that contains the persisted configuration information of the sequence (string).  The name of the configuration file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.  If initFromCfg is enabled and the configuration file name is empty the name returned by the function GetMethodFileName - the extension hsl replaced by mdb - is used as default configuration file name.   Remarks  * Manipulations to a sequence from HSL are not written to the deck layout definition file. * Only sequence positions between 1 and Count (refer to [sequence.SetCount()](#sequence)) of the original sequence are available for editing . |
| ReadFromFile(  deviceContext,  indexesOnly,  cfgFile) | Initializes the sequence instance data from a configuration. file.   Parameter deviceContext  The device context of the sequence (device).    indexesOnly  Specifies whether only the indexes of the sequence should be read from the configuration file (integer; hslTrue or hslFalse).    cfgFile  The name of the file that contains the configuration information of the sequence (string), e.g., an ASCII text file, a Microsoft Excel file, or a Microsoft Jet database. Because the table names are selected by the software (Indexes and Positions), the name of the file must not include a table name for a Microsoft Excel file or a Microsoft Jet database.  The name of the configuration file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.  If the configuration file name is empty, the name returned by the function GetMethodFileName (the extension hsl replaced by mdb) is used as the default configuration file name.   Return Greater than 0 if the function succeeds.  -1 if the sequence could not be found in the database table.  -2 if the file configuration file could not be found. |
| WriteToFile(  deviceContext,  indexesOnly,  cfgFile) | Writes the sequence instance data to a configuration file.   Parameter deviceContext  The device context of the sequence (device).    indexesOnly  Specifies whether only the indexes of the sequence should be written to the configuration file (integer; hslTrue or hslFalse).    cfgFile  The name of the file that contains the configuration information of the sequence (string), e.g., an ASCII text file, a Microsoft Excel file, or a Microsoft Jet database. Because the table names are selected by the software (Indexes and Positions), the name of the file must not include a table name for a Microsoft Excel file or a Microsoft Jet database.  The name of the configuration file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.  If the configuration file name is empty, the name returned by the function GetMethodFileName (the extension hsl replaced by mdb) is used as the default configuration file name. |
| GetName( ) | The GetName function retrieves the name of the sequence.  If the sequence is defined in the deck layout the function returns the unqualified name of the sequence. |
| GetLabwareIds(labIds) | Retrieves the unique labware names of the sequence.   Parameter labIds  A reference to an array of variables to retrieve the unique labware names.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetPositionCountForCurrLabware( ) | Returns the position count remaining for the current labware.   Example -----------------------------------------  nun\_96\_fl\_I\_0001 A1  nun\_96\_fl\_I\_0001 C3 current sequence element  nun\_96\_fl\_I\_0001 F4  nun\_96\_fl\_I\_0001 H4  nun\_96\_fl\_I\_0002 C2 next element on different labware  nun\_96\_fl\_I\_0002 C7  nun\_96\_fl\_I\_0002 G8  nun\_96\_fl\_I\_0001 F10  nun\_96\_fl\_I\_0001 E12    GetPositionCountForCurrLabware() returns 3 (nun\_96\_fl\_I\_0001: C3, F4, H4) |
| EqualsToSequence(seq) | Determines whether the specified sequence is equal to the current sequence.  Two sequences are considered as being equal, if they have the same count (= [sequence.GetCount()](#sequence)) and if all positions between 1 and count are identical (labwareId and positionId). Parameters [in] seq  The sequence to compare with the current sequence. Return Non-zero if the specified sequence is equal to the current sequence; otherwise zero (0). |
| SetSequenceProperty(  position,  propertyName,  propertyValue) | Sets at the specified sequence position the specified property to the specified value. Parameters [in] position  The one-based sequence position whose property to set (integer).    [in] propertyName  The name of the property whose value to set (string).    [in] propertyValue  The value associated with the specified property (integer, float or string). If the specified property is not found, attempting to set it creates a new property using the specified name. Return None. |
| SetSequencePropertyRange(  startPosition,  endPosition,  propertyName,  propertyValue) | Sets at the specified sequence positions the specified property to the specified value. Parameters [in] startPosition  The one-based sequence start position whose property to set (integer).    [in] endPosition  The one-based sequence end position whose property to set (integer).    [in] propertyName  The name of the property whose value to set (string).    [in] propertyValue  The value associated with the specified property (integer, float or string). If the specified property is not found, attempting to set it creates a new property using the specified name. Return None. |
| GetSequenceProperty(  position,  propertyName) | Gets at the specified sequence position the value associated with the specified property. Parameters [in] position  The one-based sequence position whose property to get (integer).    [in] propertyName  The name of the property whose value to get (string).  If the specified property is not found, attempting to get it throws a 'property not found' exception. Return The value associated with the specified property. If the specified property is not found, attempting to get it throws a 'property not found' exception. |
| RemoveSequenceProperty(  position,  propertyName) | Removes at the specified sequence position the specified property. Parameters [in] position  The one-based sequence position whose property to remove (integer).    [in] propertyName  The name of the property to remove (string).  If the specified property is not found, attempting to remove it throws a 'property not found' exception. Return None. |
| RemoveAllSequenceProperties(position) | Removes at the specified sequence position all properties. Parameters [in] position  The one-based sequence position whose properties to remove (integer). Return None. |

### device

| Element function | Description |
| --- | --- |
| Command-specific    Signature:  StepName(guid) | The element functions supported by a `device` object are the executable steps. They are queried at the component represented by the object and therefore are not known until runtime.   Parameter guid  The unique identification of the step data in the configuration file (string).   Return Step-specific (integer, float or string). |
| GetSequence(seqId) | Returns a copy of the deck sequence with the name seqId.   Parameter seqId  The name of the desired deck sequence (string).   Return A `sequence` object, which contains a copy of the desired deck sequence. This property can be empty if the calling `device` object does not contain the desired deck sequence). |
| GetSequenceRef(  seqId,  seqObj) | Gets a reference to the deck sequence with the name seqId.   Parameter seqId  The name of the desired deck sequence (string).    seqObj  A sequence to retrieve a reference to the specified deck sequence (sequence).   Return Non-zero if the desired deck sequence was found; otherwise zero (0). |
| ResetSequence(seqId) | Reloads the original deck sequence with the name seqId from the deck layout file; all indexes, limits and positions are re-initialized. The sequence must exist.   Parameter seqId  The name of the deck sequence to reset (string).    Return  Non-zero if the desired deck sequence was found; otherwise zero (0). |
| CopyResetSequence(  seqId,  seqObj) | Reloads a copy of the original deck sequence with the name seqId from the deck layout file into the sequence object seqObj. All indexes, limits and positions are re-initialized. The sequence must exist. The original deck sequence remains unchanged. Parameter seqId  The name of the desired deck sequence (string).    seqObj  A sequence to retrieve a copy of the specified deck sequence (sequence). Return Non-zero if the desired deck sequence was found; otherwise zero (0). |
| AddLabware(  labId,  cfgFile,  position  [,preloadedLabIdBase]) | Adds the specified labware to the deck layout using deck coordinates.   Parameter labId  The name of the labware item to add (string).    cfgFile  The configuration file name for the labware item to add (string).    position  The position vector (x, y, z, angle) of the labware origin relative to the deck coordinate system (array of floating point numbers). The optional angle defines the rotation of the labware coordinate system about the z-axis (in degrees).  Position[0] = float : x-coord for position  Position[1] = float : y-coord for position  Position[2] = float : z-coord for position  Position[3] = float: angle    preloadedLabIdBase  An optional string that specifies the base name of the preloaded labware on a named template (string). If this parameter is not supplied or the empty string, preloaded labware will not be added to a template. If the labware specified in labId is not a template, this parameter is ignored and the name of the preloaded labware is generated as  preloadedLabIdBase + siteId  where siteId is the name of the site on the template.   Return Non-zero if the function succeeds; otherwise zero (0).   Remark Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| RemoveLabware(labId) | Removes the specified labware from the deck.   Parameter labId  The name of the labware item to remove (string).   Return Non-zero if the function succeeds; otherwise zero (0).   Remark Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| AddContainerToRack(  rackId,  posId  cfgFile,  offset) | Replaces a container on a rectangular pre-loaded rack. Parameter rackId  The name of the rack (labware id) where to replace the container (string, e.g., "SMP\_CAR\_24\_0001").    posId  The name of the position (position id) on the rack where to replace the container (string, e.g., "1").    cfgFile  The configuration file name for the container to replace (string, e.g., "ml\_star\\cup\_15x75.ctr").    offset  The offsets (x, y, z) of the container relative to the container position posId (array of floating point numbers).  offset[0] = float : x-offset for container  offset[1] = float : y- offset for container  offset[2] = float : z- offset for container   Return Non-zero if the function succeeds; otherwise zero (0).   Note Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| AddLabwareToTemplate(  labwareId,  configFile,  templateId,  siteId) | Adds the specified labware to the deck site on the named template.   Parameter labwareId  The name of the labware item to add (string).    configFile  The configuration file name for the labware item to add (string).    templateId  The name of the template where to add the labware item (string).    siteId  The name of the site on the template where to add the labware item (string).   Return Non-zero if the function succeeds; otherwise zero (0).   Note Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| RemoveLabwareFromTemplate(  labwareId,  templateId) | Removes the specified labware from the named template.   Parameter labwareId  The name of the labware item to remove (string).    templateId  The name of the template where to remove the labware item (string).   Return Non-zero if the function succeeds; otherwise zero (0).   Note Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| IsValidLabwareForCurrentDeckLayout(  labId) | Checks whether the specified labware is valid for the current deck layout.   Parameter labId  The name of the labware item (string).   Return Non-zero if the given labware item is valid for the current deck layout; otherwise zero (0). |
| GetLabwarePosition(  labId,  position  [,posId]) | Obtains the position of the specified labware item from the deck layout using deck coordinates.   Parameter labId  The name of the labware item (string).    position  A reference to an array of variables to retrieve the position (x, y, z, angle) of the specified labware item. The angle defines the rotation of the labware coordinate system about the z-axis (in degrees).  Position[0] = float : x-coord for position  Position[1] =  float : y-coord for position  Position[2] =  float : z-coord for position  Position[3] =  float: angle    posId  An optional name of that position of the specified labware item that should be converted to deck coordinates (string). If this parameter is omitted, it defaults to the name of the first position in the default sequence of the specified labware item.   Return Non-zero if the function succeeds; otherwise zero (0).  An exception if the specified labware is invalid for the current deck layout. |
| GetLabwarePositionEx(  labId,  position  [,posId]) | Obtains the position information of the specified labware item from the deck layout using deck coordinates.   Parameter labId  The name of the labware item (string).    position  A reference to an array of variables to retrieve the position information of the specified labware item.  Position[0] = float : x-coord for position  Position[1] =  float : y-coord for position  Position[2] =  float : z-coord for position  Position[3] =  float: angle  Position[4] =  float: dx, labware extent  Position[5] =  float: dy, labware extent  Position[6] =  float : boundary 1 x-coord  Position[7] =  float : boundary 1 y-coord  Position[8] =  float : boundary 2 x-coord  Position[9] =  float : boundary 2 y-coord  Position[10] =  float : boundary 3 x-coord  Position[11] =  float : boundary 3 y-coord  Position[12] =  float : boundary 4 x-coord  Position[13] =  float : boundary 4 y-coord  Position[14] =  float: x-offset from rack position to container center (if container exists at position)  Position[15] =  float: y-offset from rack position to container center (if container exists at position)  Position[16] =  float: z-base  Position[17] =  float: z-clearance  Position[18] =  float: z-liquid seek (if container exists at position)    posId  An optional name of that position of the specified labware item that should be converted to deck coordinates (string). If this parameter is omitted, it defaults to the name of the first position in the default sequence of the specified labware item.   Return Non-zero if the function succeeds; otherwise zero (0).  An exception if the specified labware is invalid for the current deck layout. |
| GetTemplateLabwareNames(  templateNames,  labwareNames) | The GetTemplateLabwareNames function returns labware names with associated template name.   Parameter templateNames  A reference to an array of variables to retrieve the associated template names.    labwareNames  A reference to an array of variables to retrieve the labware names.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetPositionsLabwareNames(  sequenceObj,  labwareName,  templateSites,  labwareNames,  positionNames) | The GetPositionsLabwareNames function returns template sites with associated labware names or labware names with the associated position names of all positions on the specified labware referenced by the specified sequence.   Parameter sequenceObj  The sequence object (sequence).    labwareName  The labware name (string).    templateSites  A reference to an array of variables to retrieve the associated template sites (strings). If the specified labware doesn't represent a template, the associated template site is empty.    labwareNames  A reference to an array of variables to retrieve the associated labware names (strings).    positionNames  A reference to an array of variables to retrieve the associated position names (strings). If the specified labware represents a template, the associated position name is empty.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetLabwareData(  labId,  propertyKeys,  propertyValues) | The GetLabwareData function returns the property values for the property keys specified via propertyKeys.   Parameter labId  The name of the labware (string).    propertyKeys  A reference to an array of variables containing the property keys.    propertyValues  A reference to an array of variables to retrieve the property values. If the specified labware doesn't support a property key an empty string is returned as the associated property value.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetBarcodeData(  labwareId,  positionId) | Gets the barcode mask for the specified instance of labware (at the optional position). Parameter labwareId  The name of the labware to get barcode mask (string, e.g., "SMP\_CAR\_24\_0001").    positionId  The name of the position to get barcode mask (string, optional, e.g., "1").  If the value is provided (i.e., not empty), the barcode mask for that position is set. Return The barcode mask for the specified instance of labware (at the optional position) (string, e.g., "E001207326353"). If no barcode mask has been set, the empty string is returned. |
| SetBarcodeData(  labwareId,  positionId,  barcodeData) | Sets barcode mask for the specified instance of labware (at the optional position). Parameter labwareId  The name of the labware to set barcode mask (string, e.g., "SMP\_CAR\_24\_0001").    positionId  The name of the position to set barcode mask (string, optional, e.g., "1").  If the value is provided (i.e., not empty), the barcode mask for that position is set.    barcodeData  The barcode mask to set (string, e.g., " E001207326353"). |
| GetUniqueBarcode(  labwareId,  positionId) | Gets the unique barcode flag for the specified instance of labware (at the optional position). Parameter labwareId  The name of the labware to get the unique barcode flag (string, e.g., "SMP\_CAR\_24\_0001").    positionId  The name of the position to get the unique barcode flag (string, optional, e.g., "1").  If a value is provided (i.e., not empty), the unique barcode flag for that position is set. Return The unique barcode flag for the specified instance of labware (at the optional position) (integer, 0 = not unique or 1 = unique). If the unique barcode flag has not been set, 0 = not unique is returned. |
| SetUniqueBarcode(  labwareId,  positionId,  uniqueBarcode) | Sets the unique barcode flag for the specified instance of labware (at the optional position). Parameter labwareId  The name of the labware to set the unique barcode flag (string, e.g., "SMP\_CAR\_24\_0001").    positionId  The name of the position to set the unique barcode flag (string, optional, e.g., "1").  If a value is provided (i.e., not empty), the unique barcode flag for that position is set.    uniqueBarcode  The unique barcode flag to set (integer, 0 = not unique or 1 = unique). |
| ComputeContainerVolume(  labId,  posId,  height,  deckCoordinates  [,connectedContainers]) | Calculates the volume (in mL) for the container at the specified position and the specified internal height.   Parameter labId  The name of the container (string).    posId  The position of the container (string). If this parameter is the empty string, the first position in the default sequence of the specified labware is taken as the position of the container.    height  The internal height in mm in the container (float).    deckCoordinates  Specifies whether the internal height is measured in deck coordinates or container coordinates (integer, hslTrue or hslFalse).    connectedContainers  An optional flag, that indicates whether to calculate the volume for the connected containers contained in the specified labware (integer, hslTrue or hslFalse, defaults to hslFalse for backward compatibility). If true and the property 'Containers are connected' of the specified labware has been checked, the volume returned is calculated as    volume = positionCount \* volume\_0    where     | volume | = | volume contained in connected containers | | volume\_0 | = | volume contained in the specified container | | positionCount | = | number of positions in the default sequence of the specified labware |    Return The volume (in mL) of the specified container at the specified internal height. |
| AddSequence(  sequenceObj,  initFromCfg,  first,  last,  editable,  cfgFile) | Adds a sequence to the collection holding the editable sequences of the device.   Parameter sequenceObj  The sequence object to add (sequence).    initFromCfg  Reserved for future use (integer; hslTrue or hslFalse, use hslFalse).    first  The first position in the sequence (integer). An integer number, that is greater than or equal to 1 and less than or equal to sequence.GetCount().    last  The last position in the sequence (integer). An integer number, that is greater than or equal to 0 and less than or equal to sequence.GetCount().    editable  Specifies whether sequence editing by the user is enabled (integer; hslTrue or hslFalse).    cfgFile  Reserved for future use (string; use an empty string).   Note: Use `device.RemoveSequences()` to remove sequences previously added by `device.AddSequence()`.   See also `device.AddSequence2()`, `device.EditSequences()`, `sequence.Edit()`, `sequence.Edit2()` |
| AddSequence2(  editedSeqence,  baseSeqence,  editable) | Adds a sequence to the collection holding the editable sequences of the device. After adding all editable sequences, the device element function `device.EditSequences()` can be called to display the Edit Sequence Dialog.   Parameter editedSeqence  The sequence object which contains the edited sequence positions (sequence).  All the sequence positions that are pre-filled in this sequence are initially enable and displayed as highlighted positions on the deck layout in the Edit Sequence Dialog.  After closing the Edit Sequence Dialog, this sequence object contains all the sequence positions that were enabled and highlighted immediately before closing the dialog.    baseSeqence  The sequence object that contains the base sequence positions (sequence).  All the sequence positions of this sequence are available to edit on the deck layout in the Edit Sequence Dialog. Sequence positions that are only part of this sequence (not contained in editedSeqence) are initially disabled and displayed as non-highlighted.  This sequence is never changed by the Edit Sequence Dialog.    editable  Specifies whether sequence editing by the user is enabled (integer; hslTrue or hslFalse).   Remarks Use `device.RemoveSequences()` to remove sequences previously added by `device.AddSequence2()`.   See also `device.AddSequence()`, `device.EditSequences()`, `sequence.Edit()`, `sequence.Edit2()` |
| EditSequences(  title,  prompt,  timeout  [,sound]) | The EditSequences function displays the Edit Sequence Dialog, which shows the deck layout with all the sequence positions of the sequences set by the `device.AddSequence()` or the `device.AddSequence2()` functions.  The Edit Sequence Dialog allows it to enabled/disabled sequence positions on the deck layout in a graphical manner by using the mouse.   Parameter title  The title of the edit sequences dialog box (string).    prompt  The prompt of the edit sequences dialog box (string).    timeout  Specifies the amount of time to wait before the edit sequences dialog box is automatically dismissed without any user intervention (in seconds, non-negative floating-point number).    sound  Specifies the name of the sound file (\*.wav) to play (string; optional).   Remark Manipulations to a sequence from HSL are not written to the deck layout definition file. |
| RemoveSequences( ) | Removes all sequences from the collection holding the editable sequences of the device. |
| GetInstrumentName( ) | Returns the instrument (key) name (string), e.g., 'ML\_STAR'. |
| GetInstrumentViewName( ) | Returns the instrument view name (string), e.g., 'Microlab STAR'. |
| GetDeckLayoutFileName( ) | Returns the absolute deck layout file name (string; can be empty for a device without deck layout). |
| GetCfgValueWithKey(key) | Returns the configuration value for the instrument mapped to a specified key (integer, float, or string).   Parameter key  Specifies the key identifying the configuration value to look up. |
| GetReleaseVersion( ) | Returns the release version for the instrument, e.g., 3.0.0.630 (string). |
| OperatorAssignDev(dev) | The assignment (=) operator sets the device object on the left hand side to a reference of the device on the right hand side of the assignment operator.   Parameter dev  The device on the right hand side of the assignment operator.   Example  ``` device ML_STARRef("", "", hslTrue); device ML_STAR("MyDeckLayout.lay", "ML_STAR", hslTrue); //... ML_STARRef = ML_STAR; ``` |
| IsNullDevice( ) | Returns true if the device is null (i.e., the device is not bound to an instrument); otherwise false. |
| GetDeckLayoutObject([iid]) | Returns the deck layout object associated with this device (object == IDeckLayoutX\*, where X = highest interface index).   Parameter iid  An optional identifier of the requested interface (string, e.g., "{FC399424-0445-45FA-BB89-0F43205BB602}"). |
| GetCommandObject( ) | Returns the command object associated with this device (object == IHxGruCommandRunX\*, where X = highest interface index). |
| GetChildCommandObjects(  instrumentNames,  childCommands) | Gets the child command objects associated with this device.   Parameter instrumentNames  A reference to an array of variables to retrieve the instrument (key) names of the child commands.    childCommands  A reference to an array of objects to retrieve the child commands (object == IHxGruCommandRunX\*, where X = highest interface index). |
| GetChildInstrumentInfo(  instrumentNames,  instrumentViewNames,  instrumentReleaseVersions) | Gets the information about the child instruments associated with this device. Parameter instrumentNames  A reference to an array of variables to retrieve the instrument (key) names of the child commands.    instrumentViewNames  A reference to an array of variables to retrieve the instrument view names of the child commands.    instrumentReleaseVersions  A reference to an array of variables to retrieve the instrument release versions of the child commands. |

### resource

| Element function | Description |
| --- | --- |
| Go to [Resource Relevant Data](11. Scheduler#resource-relevant-data) for more information. | Go to [Resource Relevant Data](11. Scheduler#resource-relevant-data) for more information. |

### dialog

| Element function | Description |
| --- | --- |
| GetInputSize( ) | Returns the input size of the dialog (integer). Since indexes are zero-based, the input size is 1 greater than the largest index. |
| SetInputSize(newSize) | Establishes the input size of an empty or existing dialog; allocates memory if necessary.   Parameter newSize  The new input size (number of input fields, integer). Must be greater than or equal to 0. |
| SetInputField(  index,  prompt,  type  [,default]  [,minimum]  [,maximum]) | Sets the input field at the specified index.   Parameter index  An integer field index that is greater than or equal to 0 and less than the value returned by GetInputSize().    prompt  The input request prompt to display (string).    type  The parameter type specifies the type of the input as follows:     | Name | Value | Meaning | | hslInteger | "i" | The input value is an integer | | hslFloat | "f" | The input value is a float | | hslString | "s" | The input value is a string |     default  The default value (optional; integer, float or string).    minimum  The minimum value (optional; integer or float). Ignored, if type is hslString.    maximum  The maximum value (optional; integer or float). Ignored, if type is hslString. |
| GetInputField(index) | Gets the value of the input field at the specified index.   Parameter index  An integer field index that is greater than or equal to 0 and less than the value returned by GetInputSize().   Return The value of the input field currently at this index. |
| ShowInput(  [title]  [,timeout]  [,type]) | Invokes the modeless input dialog box and returns the dialog box result when done.   Parameter title  The title of the input dialog box (string, optional).  Omit the optional parameter or supply an empty string to use the title currently set in the input dialog box.    timeout  Specifies the amount of time to wait before the input dialog box is automatically dismissed without any user intervention, provided that each field has a value (in seconds, non-negative floating-point number, optional). The default timeout value is hslInfinite.    type  The optional type of the input dialog box is a numeric expression that is the sum (|) of the values specifying the number and type of the buttons to display (integer, optional).    To indicate the buttons displayed in the message box, specify one of the following values.     | Name | Value | Meaning | | hslOKOnly | 0 | Display OK button only | | hslOKCancel | 1 | Display OK and Cancel button (default) |     To indicate the default button, specify one of the following values.     | Name | Value | Meaning | | hslDefButton1 | 0 | The first button is the default button. hslDefButton1 is the default unless hslDefButton2 is specified | | hslDefButton2 | 256 | The second button is the default button |    Return If the function succeeds, one of the following values are returned:     | Name | Value | Meaning | | hslOK | 1 | OK button was selected | | hslCancel | 2 | Cancel button was selected | |
| SetOutput(...) | Sets a variable number of output fields. Overwrites any existing output fields. This element function is similar to the library function Trace(...), except that the output target is not the trace, but the dialog.   Parameter The values to display (integers, floats and strings). |
| ShowOutput(  [title]  [,type]  [,timeout]) | Invokes the modeless output dialog box and returns the dialog box result when done.   Parameter title  The title of the output dialog box (string, optional).  Supply an empty string to use the title currently set in the output dialog box.    type  The optional type of the output dialog box is a numeric expression that is the sum (|) of the values specifying the number and type of the buttons to display and the icon style to use (integer, optional).    To indicate the buttons displayed in the message box, specify one of the following values.     | Name | Value | Meaning | | hslOKOnly | 0 | Display OK button only (default) | | hslOKCancel | 1 | Display OK and Cancel button | | hslAbortRetryIgnore | 2 | Display Abort, Retry and Ignore button | | hslYesNoCancel | 3 | Display Yes, No and Cancel button | | hslYesNo | 4 | Display Yes and No button | | hslRetryCancel | 5 | Display Retry and Cancel button |     To display an icon in the message box, specify one of the following values.     | Name | Value | Meaning | | hslError | 16 | Display Error Message icon | | hslQuestion | 32 | Display Warning Query icon | | hslExclamation | 48 | Display Warning Message icon | | hslInformation | 64 | Display Information Message icon |     To indicate the default button, specify one of the following values.     | Name | Value | Meaning | | hslDefButton1 | 0 | The first button is the default button. hslDefButton1 is the default unless hslDefButton2, or hslDefButton3 is specified | | hslDefButton2 | 256 | The second button is the default button | | hslDefButton3 | 512 | The third button is the default button |     timeout  Specifies the amount of time to wait before the output dialog box is automatically dismissed without any user intervention (in seconds, non-negative floating-point number, optional). The default timeout value is hslInfinite.   Return If the function succeeds, one of the following values are returned:     | Name | Value | Meaning | | hslOK | 1 | OK button was selected | | hslCancel | 2 | Cancel button was selected | | hslAbort | 3 | Abort button was selected | | hslRetry | 4 | Retry button was selected | | hslIgnore | 5 | Ignore button was selected | | hslYes | 6 | Yes button was selected | | hslNo | 7 | No button was selected | |
| PlaySound(sound) | Plays a sound specified by the file name provided or a system event. A system event can be associated with a sound in the registry or in the WIN.INI file.   Parameter sound  A string that specifies the sound to play. If this parameter is empty, any currently playing waveform sound is stopped.  If the sound specifies a file name, it can be relative or absolute. In this case, the file specified is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.   Return If the function succeeds, the return value is non-zero.  If the function fails, the return value is zero (0). || InitCustomDialog(dialogName) | Initializes a custom dialog by its name.   Parameter dialogName  The name of the custom dialog to initialize (string).   Return Non-zero if the function succeeds; otherwise zero (0). |
| ShowCustomDialog([timeout]) | Displays the custom dialog and returns the dialog result when done.   Parameter timeout  (optional) Specifies the amount of time to wait before the dialog is automatically dismissed (in seconds, non-negative floating-point number). Default is hslInfinite.   Return The dialog result code. |
| GetCustomDialogProperty(propertyName) | Gets the value of a property from the custom dialog.   Parameter propertyName  The name of the property to retrieve (string).   Return The property value (integer, float, or string). |
| SetCustomDialogProperty(propertyName, propertyValue) | Sets the value of a property in the custom dialog.   Parameters propertyName  The name of the property to set (string).    propertyValue  The value to set (integer, float, or string). |
| GetCustomDialogArrayProperty(propertyName, arrayRef) | Gets the value of an array property from the custom dialog.   Parameters propertyName  The name of the array property to retrieve (string).    arrayRef  A reference to an array to receive the property values.   Return Non-zero if the function succeeds; otherwise zero (0). |
| SetCustomDialogArrayProperty(propertyName, arrayRef) | Sets the value of an array property in the custom dialog.   Parameters propertyName  The name of the array property to set (string).    arrayRef  A reference to an array containing the property values. |
### timer

| Element function | Description |
| --- | --- |
| SetTimer(  dueTime  [,scale]) | Activates the calling timer to be signaled after the specified time interval. Because the timer is automatic, the timer remains signaled until a single thread is released. The system then sets the state of the timer to non-signaled. If no threads are waiting, the state remains signaled until one thread is released. Parameter dueTime  The time at which the timer is signaled (in seconds; non-negative floating-point number).  If dueTime is hslInfinite, the timer will never be signaled.     | Name | Meaning | | hslInfinite | Infinite timeout value |     scale  Indicates whether dueTime should be scaled using the time scale factor, provided the simulation mode is switched on (integer; 0 = don't scale, 1 = scale; defaults to 0 = don't scale). Go to [GetTimeScaleFactor( )](6. Functions#built-in-library-functions) and [SetTimeScaleFactor( )](6. Functions#built-in-library-functions) for more information. Return Non-zero if the function succeeds; otherwise zero (0). |
| SetAbsTimer(  YYYY,  MM,  DD,  hh,  mm,  ss) | Activates the calling timer to be signaled at the specified absolute time.   Parameter YYYY  The year the timer should be signaled (integer, range: 1970-2038).    MM  The month the timer should be signaled; January is 1 (integer, range: 1-12).    DD  The day of the month the timer should be signaled (integer, range: 1-31).    hh  The hour the timer should be signaled (integer, no constraint).    mm  The minutes into the hour the timer should be signaled (integer, no constraint).    ss  The seconds into the minute the timer should be signaled (integer, no constraint).   Return Non-zero if the function succeeds; otherwise zero (0). |
| WaitTimer(  [show]  [,isStoppable]) | Waits until the time interval of the calling timer expires (i.e., until the timer is signaled). If the timer has already been signaled, the function returns immediately.   Parameter show  Specifies how the timer is to display (integer; optional). It can be one of the following predefined values:     | Name | Meaning | | hslTrue | Shows the timer (default). | | hslFalse | Hids the timer. |     isStoppable  Specifies whether the timer is stoppable (integer; optional). Use the Stop Timer button on the timer display to stop stoppable timers. If a stoppable timer is stopped, the timer is signaled, releasing all threads waiting for this timer. The parameter can be one of the following predefined values:     | Name | Meaning | | hslTrue | Timer is stoppable. | | hslFalse | Timer is not stoppable (default). |    Remark If a stoppable timer is stopped the timer.[GetElapsedTime()](7. Data Element Functions#timer) function still returns the elapsed time relative to the timer start event.   Return Non-zero if the function succeeds; otherwise zero (0).  hslAbort if the Stop Timer button on the timer display is selected. |
| GetElapsedTime( ) | Returns the elapsed time relative to the timer start event in seconds as a floating point number with millisecond resolution. |
| RestartTimer( ) | Reactivates the calling timer to be signaled after the time interval supplied in the previous call to SetTimer(dueTime).    Return:  Non-zero if the function succeeds; otherwise zero (0). |
| StopTimer( ) | Stops the timer.    Return:  Nonzero if the function succeeds, otherwise zero. |
| SetTimerViewName(  viewName) | Sets the view name of the timer (used in the timer display).   Parameters viewName  [in] The view name of the timer (string). |
| GetTimerViewName( ) | Returns the view name of the timer (string). |

### event

| Element function | Description |
| --- | --- |
| SetEvent( ) | Sets the state of the event to signaled, releasing anyone of the waiting threads. Because the event is automatic, the event will remain signaled until a single thread is released. The system will then set the state of the event to nonsignaled. If no threads are waiting, the state remains signaled until one thread is released.   Return Non-zero if the function succeeds; otherwise zero (0). |
| WaitEvent(timeout) | Waits until the event is signaled. If the event has already been signaled, the function returns immediately.   Parameter timeout  Specifies the amount of time to wait for the event to be signaled (in seconds; non-negative floating-point number).   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout). |

### file

| Element function | Description |
| --- | --- |
| Open(  dataSource,  mode  [,commandStr]  [,connectionStr]) | Opens the file data source specified in dataSource (e.g., an ASCII text file, a Microsoft Excel file, a Microsoft Jet database, or a communications resource).    A file object supports the concept of a record set. An instance of a file object holds one command (e.g., a SELECT statement) that is intended to be executed against a data source. The instance sends the command to the database server in the file-Open function and lets the operator retrieve the records in the resulting record set from the database server one at a time.    Note: The Microsoft Jet database engine is inherently case-insensitive. When joining tables, it matches lowercase (abc) to uppercase (ABC), which is preferred in most cases.  However, if the delimiter has been set to the value hslAsciiText before opening the file, the file object supports the concept of a document-based ASCII text file or a communications resource, such as the serial port COM1.    Remark  If not stated anything else, any description of a file function refers to a record set.   Parameter dataSource  The name of the file data source, including a table name for a Microsoft Excel file or a Microsoft Jet database (string).  The name of the file data source can be relative or absolute. The file data source is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.    When creating a new file, and the directory has not been specified explicitly, the file is created in the directory that is listed under the registry key LogFiles.    Use the file-Open function with an empty dataSource to refresh the entire contents of a file object from the file data source by reissuing a command and retrieving the data a second time. Calling the function this way is equivalent to calling the Close and Open functions in succession.    For communications resources, the dataSource parameter must specify the communications port includig an optional string of settings (e.g., "COM1 9600,N,8,1,N,LF").  The optional string is composed of six settings and has the following format: "BBBB,P,D,S,H,F"  Where BBBB is the baud rate, P is the parity, D is the number of data bits, S is the number of stop bits, H is the handshaking (flow control), and F is the data formating. The default value of settings is: "9600,N,8,1,N,N"    The following table lists the valid baud rates:     | Setting | | 110 | | 300 | | 600 | | 1200 | | 2400 | | 4800 | | 9600 (Default) | | 14400 | | 19200 | | 38400 | | 56000 | | 57600 | | 115200 | | 128000 | | 256000 |     Remark  Although 128000 and 256000 are defined, they are not used in the communications driver COMM.DRV.    The following table describes the valid parity values:     | Setting | Description | | E | Even | | M | Mark | | N | None (Default) | | O | Odd | | S | Space |     The following table lists the valid data bit values:     | Setting | | 4 | | 5 | | 6 | | 7 | | 8 (Default) |     The following table lists the valid stop bit values:     | Setting | Description | | 1 | 1 (Default) | | 15 | 1.5 (decimal point omitted) | | 2 | 2 |     Remark  When the structure that contains the configuration information is used to configure the serial chip (Intel 8250), the following restrictions apply to the values specified for the ByteSize and StopBits members: The use of 5 data bits with 2 stop bits is an invalid combination, as is 6, 7, or 8 data bits with 1.5 stop bits.    The following table lists the valid handshaking values:     | Setting | Description | | N | No handshaking (Default). | | ACK/NAK | ACK/NAK handshaking. When this option is enabled, The executor will not transmit again unless an ACK (ASCII 006) is received after transmission of data. If a NAK (ASCII 021) is received, The executor will retransmit the data.  Also, when this option is enabled in combination with a data formating option, The executor will transmit an ACK (ASCII 006) immediately following a data reception. | | RTS/CTS | RTS/CTS (Request To Send/Clear To Send) handshaking. When this option is enabled, The executor will output an RTS (Ready To Send) signal and wait for a CTS (Clear To Send) signal before any data is transmitted. | | XON/XOFF | XON/XOFF handshaking. When this option is enabled, The executor will stop transmission whenever an XOFF (ASCII 019) is received. Transmission will resume after an XON (ASCII 017) is received. | | ACK/RTS | ACK/NAK and RTS/CTS handshaking. | | ACK/XON | ACK/NAK and XON/XOFF handshaking. | | RTS/XON | RTS/CTS and XON/XOFF handshaking. |     The following table lists the valid data formating values:     | Setting | Description | | N | No data formating (Default). | | CR | When this option is enabled, The executor will transmit a carriage return (ASCII 013) immediately following a data transmission and remove a carriage return immediately following a data reception. | | LF | When this option is enabled, The executor will transmit a line feed (ASCII 010) immediately following a data transmission and remove a line feed immediately following a data reception. | | CR/LF | When this option is enabled, The executor will transmit a carriage return line feed pair (ASCII 013 010) immediately following a data transmission and remove a carriage return line feed pair immediately following a data reception. | | STX | When this option is enabled, The executor will transmit a STX (ASCII 002) character before transmitting the data and remove a STX immediately preceding a data reception. | | ETX | When this option is enabled, The executor will transmit an ETX (ASCII 003) character immediately following a data transmission and remove an ETX immediately following a data reception. | | STX/ ETX | When this option is enabled, The executor will transmit a STX (ASCII 002) character before transmitting the data and an ETX (ASCII 003) character immediately following a data transmission, and remove a STX immediately preceding a data reception and remove an ETX immediately following a data reception. | | (\ppp)\*:(\sss)\* | When this option is enabled, The executor will transmit the characters ASCII ppp\* before transmitting the data and the characters ASCII sss\* immediately following a data transmission, and remove the characters ASCII ppp\* immediately preceding a data reception and remove the characters ASCII sss\* immediately following a data reception. The asterik operator \*, following a regular expression, forms a new regular expression that matches an arbitrary number (zero or more) of adjacent occurences of the first regular expression. The parentheses set the priority of the asterik operator. Because no characters are used to delimit this data formating option, remove any whitespace that should not be included into the data formating value.    Examples:     | \065\065:\066\066 | prefix AA, suffix BB | | \065\065:\066 | prefix AA, suffix B | | :\066\066 | no prefix, suffix BB | | \065\065: | prefix AA, no suffix | |     mode  The parameter mode specifies the access mode to the data source as follows (string):     | Name | Value | Meaning | | hslRead | "r" | Opens the file data source for reading.The file data source must exist. | | hslWrite | "w" | Opens the file data source for writing. If the file data source does not exist, a new file data source is created. If the file data source already exists, and the provider supports DELETE, its contents is deleted. | | hslAppend | "a" | Opens the file data source for writing. If the file data source does not exist, a new file data source is created. |     Remark  A data source can only be open in one mode at a time. The first user to open the data source determines the access mode used while the data source is open.    commandStr  Defines a specific command intend to execute against the file data source (string, optional).  The default command string used by HSL for the OLE DB Provider for Microsoft Jet has the form:     ``` "SELECT * FROM [tableName]" ```     where    `tableName =` the table name of the file data source    connectionStr  Defines the connection string used to establish a connection to a data source (string, optional).  The default connection string used by HSL for the OLE DB Provider for Microsoft Jet has the form:    `"Provider=Microsoft.Jet.OLEDB.4.0;Data Source= databaseName;`properties`;"`    where    `databaseName =` the path to the file data source supplied in the file.Open function, and properties =  Extended Properties=Excel 8.0 for Microsoft Excel files (.xls),  Extended Properties=Text for Text files (.txt,.csv,.tab,.asc), and  empty for Microsoft Jet databases (.mdb).    Remark  The parameters commandStr and connectionStr are ignored if the file represents a document-based ASCII text file or a communications resource (e.g., if the delimiter has been set to the value hslAsciiText before opening the file).   Return Non-zero if the function succeeds; otherwise zero (0). |
| SetDelimiter(delimiter) | Sets the delimiter to read fields from the file data source.   Parameter delimiter  One delimiter character (string).  Can be set to one of the following values:     | Name | Value | Meaning | | hslCSVDelimited | "," | Fields in the file data source are delimited by commas (default). | | hslTabDelimited | "\t" | Fields in the file data source are delimited by tabs. | | hslFixedLength | "" | Fields in the text file are of a fixed width. | |  | "\*" | Fields in the file data source are delimited by asterisks. The asterisk can be substituted by any character except the double quotation mark ("). | | hslAsciiText | "\n" | Fields in the file data source are delimited by newline characters. |    Remarks Schema manipulation, as setting the delimiter, can only be done if the data source is opened in write or append mode.    Use the delimiter value hslAsciiText to specify that the file represents a document-based ASCII text file or a communications resource. |
| SetExtendedProperties(  extendedProperties) | Sets the specified additional extended properties in the default connection string. The additional extended properties are in a delimited text format that uses the semicolon (;) as delimiter, e.g "HDR=NO" or "HDR=NO;IMEX=1". The additional extended properties are ignored if a user-defined connection string is supplied in the Open function. |
| ReadString( ) | Reads the next record from the file data source as string-valued data. Row data, but no schema data, is saved to the string. After calling ReadString, the next unread record becomes the current record. If there are no more records, the Eof property is set to hslTrue.   Return The contents of the next field in the file data source as string-valued data (string). A run time error in case of an error. |
| WriteString(string) | Writes a string to the end of the file data source. After calling the WriteString function, the new record becomes the current record.   Parameter string  The string to be written.   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout for a communications resource). |
| Seek( numRows  [,start]  [,criteria]) | Repositions the cursor in a file object. The function permits random access to a row of a file object by moving the current cursor by a specified number of rows. No data is read. If a file object is opened, the cursor is positioned on the first row. Calling Seek(0, hslFirst) has the same effect.   Parameter numRows  Number of rows to move the current cursor (signed integer).    Remark  The parameter numRows must be unsigned if the file represents a document-based ASCII text file, e.g., if the delimiter has been set to the value hslAsciiText before opening the file (forward-only cursor).    start  The optional parameter start specifies the starting row as follows (integer):     | Name | Value | Meaning | | hslCurrent | 0 | Starts at the current row (default) | | hslFirst | 1 | Starts at the first row | | hslLast | 2 | Starts at the last row |     criteria  The optional parameter criteria is a string value that contains a statement specifying the column name, comparison operator, and value to use in the search.   Return - If the file represents a record set :  The row number of the new cursor position if the requested position is allowed; otherwise 0.  If Seek does not find the desired row, the row is not positioned at BOF or EOF respectively.  - If the file represents a document-based ASCII text file:  Non-zero if the desired position is allowed; otherwise zero (0).  - If the file represents a communications resource:  Always zero (0).   Remarks Only a single-column name can be specified in criteria.  The comparison operator in criteria can be ">" (greater than), "<" (less than), "=" (equal), ">=" (greater than or equal), "<=" (less than or equal), "<>" (not equal), or "like" (pattern matching).  The value in criteria can be a string or a number. String values are delimited with single quotes or "#" (number sign) marks (for example, "state = 'WA'" or "state = #WA#").  If the comparison operator is "like", the string value may contain an asterisk (\*) to find one or more occurrences of any character or substring. For example, "state like 'M\*'" matches Maine and Massachusetts. Use leading and trailing asterisks to find a substring contained within the values. For example, "state like '\*as\*'" matches Alaska, Arkansas, and Massachusetts.  Use asterisks only at the end of a criteria string, or together at both the beginning and end of a criteria string, as shown above. The asterisk cannot be used as a leading wildcard ('\*str'), or embedded wildcard ('s\*r'). This will cause an error.    The parameter criteria is ignored if the file represents a document-based ASCII text file (e.g., if the delimiter has been set to the value hslAsciiText before opening the file).    A file that represents a communications resource cannot be seeked. |
| Eof( ) | Indicates that the current record position is after the last record.   Return Non-zero if the current record position is after the last record; otherwise zero (0). |
| Close( ) | Closes the file data source.   Return Zero (0) if the function succeeds; otherwise non-zero. |
| AddField(  field,  variableObj,  type  [,width]) | Adds a new field to a record definition and binds the field to a variable object.   Parameter field  A variable that represents a single field name or a (one-based) ordinal position number (variable).    variableObj  A reference to the variable object whose value is bound in a call to the file-ReadRecord function (variable).    type  The parameter type specifies the type of field as follows:     | Name | Value | Meaning | | hslInteger | "i" | The input value is an integer | | hslFloat | "f" | The input value is a float | | hslString | "s" | The input value is a string |     width  An optional integer value that specifies the width of the field.   Return Non-zero if the function succeeds; otherwise zero (0).   Remarks Schema manipulation, as adding new columns to a table, can only be done if the data source is opened in write or append mode.    The only one field definition for a file that represents a document-based ASCII text file or a communications resource must have the following format:     | field | variableObj | type | width | | 1 | name | hslString | ignored | |
| RemoveFields( ) | Removes all fields from a record definition. |
| ReadRecord() | Reads the next record from the file object and binds the values to the variable objects specified in the record definition. After calling ReadRecord, the next unread record becomes the current record, or the Eof property is set to hslTrue if there are no more records.   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout for a communications resource).   Remark The only one field definition for a file that represents a document-based ASCII text file or a communications resource must have the following format:     | field | variableObj | type | width | | 1 | name | hslString | ignored | |
| WriteRecord( ) | Adds a new record to the file object. The record is initialized with the values of the variable objects specified in the record definition. After calling the WriteRecord function, the new record becomes the current record.   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout for a communications resource).   Remark The only one field definition for a file that represents a document-based ASCII text file or a communications resource must have the following format:     | field | variableObj | type | width | | 1 | name | hslString | ignored | |
| UpdateRecord( ) | Updates the current record of the file object with the values of the variable objects specified in the record definition. The current record remains current after calling the UpdateRecord function. The provider must support UPDATE.   Return Non-zero if the function succeeds; otherwise zero (0).   Remark A file that represents a document-based ASCII text file or a communications resource is not updatable. |

### string

| Element function | Description |
| --- | --- |
| SpanExcluding(str) | Use this function to search the string for the first occurrence of any character in the specified set str. SpanExcluding extracts and returns all characters preceding the first occurrence of a character from str (in other words, the character from str and all characters following it in the string, are not returned). If no character from str is found in the string, then SpanExcluding returns the entire string.   Parameter str  A string interpreted as a set of characters.   Return A substring that contains characters in the string that are not in str, beginning with the first character in the string and ending with the first character found in the string that is also in str (that is, starting with the first character in the string and up to but excluding the first character in the string that is found str). It returns the entire string if no character in str is found in the string. |
| Find(str) | Searches this string for the first match of a substring.   Parameter str  A substring to search for.   Return The zero-based index of the first character in this string object that matches the requested substring or characters; -1 if the substring is not found. |
| Left(count) | Extracts the first (that is, leftmost) count characters from this string object and returns a copy of the extracted substring. If count exceeds the string length, then the entire string is extracted.   Parameter count  The number of characters to extract from this string object (unsigned integer).   Return A string object containing a copy of the specified range of characters. The returned string object can be empty. |
| Mid(first, count) | Extracts a substring of length count characters from this string object, starting at position first (zero-based). The function returns a copy of the extracted substring.   Parameter first  The zero-based index of the first character in this string object to include in the extracted substring (unsigned integer).    count  The number of characters to extract from this string object (unsigned integer).   Return A string object that contains a copy of the specified range of characters. The returned string object can be empty. |
| Right(count) | Extracts the last (that is, rightmost) count characters from this string object and returns a copy of the extracted substring. If count exceeds the string length, then the entire string is extracted.   Parameter count  The number of characters to extract from this string object. (unsigned integer).   Return A string object that contains a copy of the specified range of characters. The returned string object can be empty. |
| GetLength( ) | Returns the number of characters in a string object (without `'\0'`). |
| MakeUpper( ) | Converts this string object to an uppercase string.   Return This string object converted to an uppercase string. |
| MakeLower( ) | Converts this string object to a lowercase string.   Return This string object converted to a lowercase string. |
| Compare(str) | Compares this string object with another string str.   Parameter str  The other string used for comparison.   Return   0, if the calling string object is equal to str  < 0, if the calling string object is less than str  > 0, if the calling string object is greater than str |
| Operator+(str) | The concatenation operator + joins two strings and returns a string object.   Parameter str  String object to concatenate.   Return The calling string object. |
| OperatorAssignStr(str) | The assignment (=) operator reinitializes an existing `string` object with new data.   Parameter str  The string to copy into this `string` object.   Example  ``` string s1, s2; //... s1 = s2; ``` |

### array

| Element function | Description |
| --- | --- |
| GetSize( ) | Returns the size of the array (integer). Since indexes are zero-based, the size is 1 greater than the largest index. |
| SetSize(newSize) | Establishes the size of an empty or existing array; allocates memory if necessary.   Parameter newSize  The new array size (number of elements, integer). Must be greater than or equal to 0. |
| SetAt(index, newElement) | Sets the value for a specified index; array not allowed to grow.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().    newElement  The new element value to store at the specified position (`type`). |
| InsertElementAt(  index,  newElement) | Inserts an element at a specified index.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().    newElement  The new element to insert at the specified index (type). |
| RemoveElementAt(index) | Removes an element at a specified index. All elements above the removed element are shifted down.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize(). |
| GetAt(index) | Returns the value at a specified index.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().   Return The array element currently at this index (`type`). |
| ElementAt(index) | Returns a temporary reference to the element pointer within the array.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().   Return A reference to the array element currently at this index (`type&`). |
| AddAsLast(newElement) | Adds a new element to the end of an array, growing the array by 1.   Parameter newElement  The element to add to this array (`type`).   Return The index of the added element (integer). |
| OperatorAssignArr(arr) | Copies another array to the array; grows the array if necessary.   Parameter arr  The other array.   Example  ``` variable arr1[], arr2[]; //... arr1 = arr2; ``` |
| Operator[](index) | Sets or gets the element at the specified index.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().   Return The array element currently at this index (`type`). |

### error

| Element function | Description |
| --- | --- |
| GetId( ) | Returns a numeric value that specifies an error. |
| SetId(num) | Sets a numeric value that specifies an error.   Parameter num  A numeric value that specifies an error (integer). |
| GetDescription( ) | Returns a descriptive string associated with an error. |
| SetDescription(desc) | Sets a descriptive string associated with an error.   Parameter desc  A descriptive string associated with an error (string). |
| GetData( ) | Retrieves the data stored in the error object.   Return The data stored in the error object (array of variables). |
| SetData(data) | Sets the data to store in the error object.   Parameter data  The data to store in the error object (array of variables). |
| Raise(  [num]  [,desc]  [,helpFileName]) | Generates a run-time error that is traced automatically.   Parameter num  A numeric value that specifies the error (integer, must not be zero).    desc  A descriptive string associated with the error (string).    helpFileName  The name of the help file that describes the error (string).   Remark Use the Raise function without parameters to re-throw the current error. |
| Clear( ) | Clears all property settings of the err object. |

### object

| Element function | Description |
| --- | --- |
| CreateObject(  progId  [, withEvents]) | Creates and returns a reference to an Automation object.   Parameter progId  The program identifier of the application providing the object (string).    withEvents  Specifies that the object is an object variable used to respond to events triggered by an Automation object (integer, hslTrue or hslFalse).   Return Non-zero if the function succeeds; otherwise zero (0).   Remarks  1. Two basic sets of registry entries for each automation    object fall under the CLSID key, the TypeLib key, and the ProgID key.    These entries are necessary for each separate object CLSID. 2. Before calling this function, release any reference    to an already created Automation object by a call to the [ReleaseObject](7. Data Element Functions#object)    function. 3. HSL does not support events having in/out    or out parameters (i.e., event    is ignored).    Example  ``` // declare objects object outlook; object mail; variable withEvents(hslTrue);  // create object outlook.CreateObject("Outlook.Application", withEvents);  // use objects mail = outlook.CreateItem(outlook.olMailItem); mail.To = "bandenmatten@hamilton.ch"; mail.Subject = "Subject of mail message"; mail.Body = "Body of mail message"; mail.Send();  // release objects (only needed in special situations -> see ReleaseObject function) mail.ReleaseObject(); outlook.ReleaseObject();  // define event handler function outlook_ItemSend(object item, variable cancel) {     // write code to handle event here } ``` |
| ReleaseObject( ) | Releases the reference to this Automation object.   Return Non-zero if the function succeeds; otherwise zero (0).   Remarks  * Objects in HSL are automatically released when   there is no longer any reference to them (e.g. when leaving a local scope). * Explicit calling of the ReleaseObject is needed   in special cases:    - Before a new instance is created on the same object by using the   [CreateObject](#object), [GetObject](#object)   or [GetObject2](#object) function.    - In case the object is declared at global scope, ReleaseObject should   be called during cleanup or dispose. |
| IsNull( ) | Returns true if the object is null (i.e., the object is not bound to an Automation object); otherwise false. |
| GetObject(  interfaceName,  obj)    GetObject2(  interfaceId,  obj) | Returns a reference to the specified interface on this object.   Parameter interfaceName  Name of the requested interface (string, e.g., "IEditDeckLayout6").    interfaceId  Identifier of the requested interface (string, e.g., "{FC399424-0445-45FA-BB89-0F43205BB602}").    obj  A reference to an object to retrieve the specified interface on this object.   Return Non-zero if the function succeeds; otherwise zero (0).   Remarks  1. Two basic sets of registry entries for each automation    object fall under the CLSID key, the TypeLib key, and the ProgID key.    These entries are necessary for each separate object CLSID. 2. Before calling this function, release any reference    to an already created Automation object by a call to the [ReleaseObject](7. Data Element Functions#object)    function.    Example  ``` // declare objects object pars; object parsPersist;  // create object pars.CreateObject("HXPARAMSLib.HxPars");  // get reference to IHxParsPersist interface pars.GetObject("IHxParsPersist", parsPersist);  // use object through IHxParsPersist interface // ...  // release objects (only needed in special situations -> see ReleaseObject function) pars.ReleaseObject(); parsPersist.ReleaseObject(); ``` |
| EnumNext(nextItem) | Retrieves the next item in the enumeration sequence.   Parameter nextItem  A reference to a variable or object to retrieve the next item in the enumeration sequence (variable or object).   Return 1 if a subsequent item exists in the enumeration sequence; otherwise 0.   Remarks To allow to enumerate the number of items of a specified type that an object maintains, HSL provides a set of enumeration functions.  To use these enumeration functions, the client asks an object that maintains a collection of items to create an enumerator object. By repeatedly calling the function EnumNext, the client gets successive references to each item in the collection.   Example  ``` object fso; object folder; object files; object enumerator; object item;  // create file system object fso.CreateObject("Scripting.FileSystemObject");  // get folder C:\Temp folder = fso.GetFolder("C:\\Temp");  // get files collection from folder C:\Temp files = folder.Files;  // get enumerator from files collection enumerator = files._NewEnum;  // iterate through files collection while (enumerator.EnumNext(item)) {     Trace(item.Name);     item.ReleaseObject(); } ``` |
| EnumReset() | Resets the enumeration sequence to the beginning. |
| OperatorAssignObj(obj) | The assignment (=) assigns another object to this object.   Parameter obj  The object that should be assigned to this object. |

# 8. Writing Methods

## HSL Program Structure

The Hamilton Standard Language is written in text format, and is organized into [statements](2. Syntax#statements), [blocks](2. Syntax#translation-units) consisting of related sets of statements, [functions](6. Functions), one [method](#method), and [comments](2. Syntax#comments). Within a statement, use [variables](3. Data Types#declaring-variables), immediate data such as strings and numbers, and expressions.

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

A function is a collection of HSL statements. Functions can take any number of arguments and return a scalar value of type [variable](3. Data Types#type-descriptions), [string](3. Data Types#type-descriptions) or [sequence](3. Data Types#type-descriptions) or an aggregate value of type [variable](3. Data Types#type-descriptions), [string](3. Data Types#type-descriptions), [sequence](3. Data Types#type-descriptions), [dialog](3. Data Types#type-descriptions), [object](3. Data Types#type-descriptions), [timer](3. Data Types#type-descriptions), [event](3. Data Types#type-descriptions) or [file](3. Data Types#type-descriptions) (go to [Returning a value](6. Functions#returning-a-value) for more information).

The following example shows the [definition of a function](6. Functions#creating-own-functions), which consists of a block of six statements.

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

Use inner braces to limit scope, reduce name collisions, and keep the surrounding function namespace clean. See [Declaring Variables](3. Data Types#declaring-variables) for the full rule.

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

A [statement](2. Syntax#statements) consists of one or more items and symbols on a line. A semicolon terminates a statement.

```csharp
count = 5;
barcodeStr = "12345";
```

A group of statements that is surrounded by braces { } is called a block. Blocks of statements are used, for example, in functions and conditionals.

### Comments

An HSL [comment](2. Syntax#comments) is written in one of the following ways:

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

The equals sign (=) is used to indicate the action of assigning a value. For example, a statement could read `count = 5;`, meaning that "Assign the value 5 to the variable `count`," or "`count` takes the value 5." If two values are compared to determine whether they are equal, use a pair of equals signs (==). This is discussed in detail in [controlling program flow](5. Controlling Program Flow).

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
- For custom sequences and variables, follow [Data Types - Naming Conventions](3. Data Types#naming-conventions).
- If a system deck belongs to one method, use the method name plus `_layout`.
- If a system deck supports multiple methods, name it after the process plus `_layout`.

### Sub-Methods and Libraries

Break long workflows into sub-methods to improve readability and maintenance.

- Keep top-level workflow readable by extracting repeated or complex blocks.
- Use libraries for reusable capabilities across methods.
- Follow detailed limits and conventions in [Writing Libraries - Design Guidelines](9. Writing Libraries#design-guidelines).

### User Dialogs

User dialogs strongly influence runtime usability.

- Start from standard templates and keep text/icons clear.
- Size dialogs and fonts for readability at the operating station.
- Group related inputs/outputs visually.
- When dialogs are chained, provide a back-navigation option where feasible.
- Consider ASW standard dialogs when required functionality is unavailable in custom dialogs, or when high standardization is required.
- For long methods, use status-style dialogs to expose progress to operators.

### Embedded HSL in VENUS Methods

It is possible to add HSL code blocks directly into a VENUS method. This is helpful for more complicated calculations or logic that would require multiple steps to express using standard VENUS drag-and-drop commands.

For example, a multi-step calculation that previously required several VENUS assignment steps can be condensed into a single HSL block:

> **INSET DIAGRAM OF VENUS STEP-BY-STEP LOGIC VS SINGLE EMBEDDED HSL BLOCK FLOW HERE**

> **INSET DIAGRAM OF EMBEDDED HSL EXECUTION RESULT FLOW HERE**

To insert an HSL code block, right-click in the VENUS Method Editor:

> **INSET UI FLOW DIAGRAM FOR INSERTING AN HSL CODE BLOCK FROM METHOD EDITOR HERE**

The HSL Code window opens where you can write HSL statements directly:

> **INSET DIAGRAM OF EMBEDDED HSL EDITOR FLOW (OPEN → EDIT → VALIDATE → SAVE) HERE**

Key rules for embedded HSL blocks:

- All **new variables** created inside the HSL code block are **local to that block only** - they are not accessible outside of it.
- You can perform calculations, conditional decisions, loop constructs, and function calls within the block.
- Existing method-level variables declared in VENUS are accessible inside the HSL block.
- This is a convenient way to leverage HSL power without writing an entire standalone HSL library.

> **INSET VARIABLE SCOPE DIAGRAM FOR EMBEDDED HSL BLOCKS (LOCAL VS METHOD-LEVEL) HERE**

**Community Note — Firmware Commands in Embedded HSL:** You can send firmware commands directly using the `SendFirmwareCommand` step. Useful firmware tricks include:
- **Slowing iSWAP movement:** Send `R0AA` with parameter `wv10000` to reduce wrist velocity, `wr500` to reduce wrist ramp. Reset to defaults after transport.
- **Piercing foil-sealed plates:** Use a zero-volume aspiration at high speed to pierce the foil. Slow the Z-axis descent with firmware command `PXAA` parameter `zv06000`, then reset with `zv12000`. Add the reset command to the `OnAbort` tab to ensure cleanup on errors.
- **Firmware parameter persistence:** Most firmware parameters (iSWAP speeds, channel speeds, 96-head speeds) reset to defaults on a full power cycle. However, some parameters (like MAD/TADM settings) persist. **Best practice:** Always reset firmware parameters back to defaults in your method after use, and add a startup check to verify default values.
- **Firmware trace overhead:** Firmware commands always generate trace output that cannot be disabled. If sending many firmware commands in quick succession (e.g. 160+ data queries), performance will be affected by tracing. Minimizing or closing the trace view, or disabling Method View in Run Control, can help. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

**Community Note — Method Compilation and Caching:** Hamilton Run Control compiles the method and **all** its dependencies (libraries, sub-methods) at launch. Changes to `.hsl` files are **not** recognized without relaunching Run Control. Use `#ifdef HSL_RUNTIME` preprocessor directives to include code that only runs at runtime. The "List Used Files" function in the System Configuration Editor traces all compiled files. *(Source: [Method Caching at Runtime](https://labautomation.io/t/method-caching-at-runtime/3198))*

### File Handling

Use defensive file handling to prevent runtime interruptions and data loss.

- Copy input files and process the copy rather than the original.
- Write outputs first to a local reliable path (for example Hamilton LogFiles path), then copy to network/final destinations.
- Ensure output directories have confirmed read/write permissions.
- For file command failures, implement user-facing recovery paths with clear retry/cancel messaging.
- Integrate explicit runtime handling patterns from [Understanding User-Defined Error Handling](10. Runtime Errors#user-defined-runtime-error-handling).

# 9. Writing Libraries

An HSL library can include the following file groups:

## Library File Components

### HSL source files

- [HSL source file(s)](#hsl-source-files) (mandatory; primary extensions: `.hsl`, `.hs_`, `.hsi`, `.sub`)

- Step template files (optional depending on library type; `.smt` with companion `.stp` for step UI bindings/parameters)

- [Help files](#help-files) (optional; commonly cnt + hlp, and in some deployments chm)

- [Bitmap files](#bitmap-files) (optional; file extension bmp)

Read-only behavior for HSL files is controlled by footer metadata (`$$valid$$`), not by the source file extension.

The structure of an HSL source file, for example MyLibrary.hsl, should look like this:
```csharp
//--------------------------------------------------------------------------------------------------------------------------------------

// Place a unique and predictable (internal) include guard around the contents of each HSL

// source file.

//--------------------------------------------------------------------------------------------------------------------------------------


#ifndef __MyLibrary_hsl__
#define __MyLibrary_hsl__ 1


//--------------------------------------------------------------------------------------------------------------------------------------

// To have full support of the HSL Method Editor for programming low level instrument steps,

// we declare a device in the develop version of the library. The name of the device must

// be the key name of an instrument registered in the System Registry (e.g. ML\_STAR,

// ML\_SWAP420).

// The declaration of the device must be deactivated in the release version of the library.

//--------------------------------------------------------------------------------------------------------------------------------------

//device ML_STAR;

//--------------------------------------------------------------------------------------------------------------------------------------

// The Parser constant HSL\_RUNTIME will always be defined at run-time, but not at edit-time.

// So parsing at edit-time can be sped up by using the predefined constant HSL\_RUNTIME

// as follows.

//

// Split the HSL library into two sections. The first section defines the public library functions

// with an empty implementation. The second section provides the implementation of all

// functions defined in the first section. The implementation being used at edit- and at

// run-time respectively is controlled by the predefined constant HSL\_RUNTIME.

//

// To have full support of the HSL Method Editor for syntax checking, we define

// the Parser constant HSL\_RUNTIME in the develop version of the library. The definition

// of the Parser constant HSL\_RUNTIME must be deactivated in the release version

// of the library.

//--------------------------------------------------------------------------------------------------------------------------------------

//#define HSL_RUNTIME 1

//--------------------------------------------------------------------------------------------------------------------------------------

// Section 1 : Interface of MyLibrary

//--------------------------------------------------------------------------------------------------------------------------------------

#ifndef HSL_RUNTIME // Parser constant, always defined at run-time, but not at edit-time.


//--------------------------------------------------------------------------------------------------------------------------------------

// The HSL language provides a single global namespace. This can cause problems with global name

// clashes. A namespace is a declarative region that attaches an additional identifier to any names

// declared inside it. The additional identifier makes it less likely that a name will conflict with names

// declared elsewhere in the program.

// Therefore, place a unique namespace around the contents of each HSL source file.

//--------------------------------------------------------------------------------------------------------------------------------------

namespace MyNamespace            // This will prevent clashing of variable and function names across libraries.
{
    function MyFunction( // Interface function definition with an empty implementation.
        device& ML_STAR,
        sequence& aSequence,
        variable& aVariable)
    {}
}
#endif // HSL_RUNTIME


//--------------------------------------------------------------------------------------------------------------------------------------

// Section 2 : Implementation of MyLibrary

//--------------------------------------------------------------------------------------------------------------------------------------


#ifdef HSL_RUNTIME               // Parser constant, always defined at run-time, but not at edit-time.
namespace MyNamespace            // This will prevent clashing of variable and function names across libraries.
{
    function MyFunction( // Interface function definition and implementation.
    device& ML_STAR,
    sequence& aSequence,
    variable& aVariable)
    {
        //...

        ML_STAR.Aspirate(); // Low level step reference.

        //...
    }
    
    static function HelperFunc1( // Static helper Function, not exported to the Method Editor.
        device& ML_STAR,
        sequence& aSequence,
        variable& aVariable)
    {
        //...

        ML_STAR.Aspirate(); // Low level step reference.

        //...
    }
}
#endif // HSL_RUNTIME
#endif // __MyLibrary_hsl__
```

### Help Files

To provide help for an HSL Library, create the following files:

 - a [topic file](#topic-file) using Microsoft Word for example (file extension rtf)

 - a [project file](#project-file) using Microsoft Help Workshop (file extension hpj)

 - a [contents file](#contents-file) using Microsoft Help Workshop (file extension cnt)
with a three-letter language string:

 - Deu  German

 - Enu  English

 - Esn  Spanish

 - Fra  French

 - Ita  Italian

Help file naming and discovery conventions:

- Suffix language-dependent help assets with `Deu`, `Enu`, `Esn`, `Fra`, or `Ita`.
- Keep the base help-file name equal to the library name so Venus can resolve it from the yellow `?` help button.
- A suffix-less fallback with the same library base name may also be resolved if present.
- This page documents the legacy `hlp/cnt` flow; if your Venus environment is configured for compiled HTML Help, `chm` can also be used.

**Alternative: CHM Help Files**

Instead of the legacy `hlp/cnt` flow, you can create a compiled HTML Help file (`.chm`). To create a CHM file you need a CHM editor (many free editors are available on the web). You can author content directly in the CHM editor or write it in Word and then use the CHM editor to convert it. Save the CHM file with the same name as the library in the library folder, and VENUS will automatically discover and load it. It is highly recommended that you create help files for your libraries so that other users can understand and use them without your direct support.

### Topic File

The topic file (MyLibraryEnu.rtf in the example), written in a word processor or text editor that can handle rich text format, should resemble the template below. Each function exported from the HSL source file should have a topic ID (# footnote) and an index (K footnote) in the topic file. The topic ID and the index must be the (unqualified) name of the function exported from the HSL source file.

Topic file template:
```
# $ K
```
![](../image/HSLArrLib.bmp)
```
MyLibrary
```
MyLibrary, in the namespace MyNamespace, provides the following functions:

`[MyFunction](9. Writing Libraries#myfunction)`

| Function | Description |
| MyFunction(   device& ML\_STAR,   sequence& aSequence,   variable& aVariable) | MyFunction does ...      Parameter:  ML\_STAR  The pipetting device (a Microlab STAR).    aSequence  A sequence.    aSequence  A variable (integer, string, or float).    Return:  MyFunction returns ... |
```
# MyLibrary

$ MyLibrary

K MyLibrary

# MyFunction

K MyFunction
```
### Project File

The project file (MyLibraryEnu.hpj in the example), written in the Microsoft Help Workshop or a text editor, should resemble the template below.

Project file template:
```
[OPTIONS]

LCID=0x409 0x0 0x0 ; English (United States)

REPORT=Yes

CONTENTS=MyLibrary

TITLE=MyLibrary

HLP=MyLibraryEnu.hlp

[FILES]

MyLibraryEnu.rtf

[MAP]

[WINDOWS]

Main="",,28676,,,f2

[CONFIG]

BrowseButtons()
```
### Contents File

The contents file (MyLibraryEnu.cnt in the example), written in the Microsoft Help Workshop or a text editor, should resemble the template below.

Contents file template:
```
:Base MyLibraryEnu.hlp

1 My Library

2 Functions

3 MyFunction= MyFunction
```
Compiling the Help File

To get the help file MyLibraryEnu.hlp, the project file must be compiled in the Microsoft Help Workshop (refer to the Appendix).

### Bitmap files

Each library can have its own bitmap. The bitmap dimensions must be either **16 × 16** or **32 × 32** pixels. The name of the library's bitmap file (MyLibrary.bmp in the example) must be the name of the library.

Each individual function inside a library can also have its own bitmap (16 × 16 or 32 × 32 pixels). The name of the function's bitmap file must be the name of the library followed by a period (.) and the name of the function (MyLibrary.MyFunction.bmp in the example).

Simply save the bitmap with the correct name in the library directory and VENUS will automatically load the icon when the library is included.

Placement rule: library and function bitmap files should be in the same folder as the corresponding library `.hsl` file.

Bitmap file template:

![](../image/HSLArrLib.bmp)

Release files

To use the library in the Method Editor, the following release files should be located in the HAMILTON Library directory:

 - MyLibrary.hsl

 - MyLibraryEnu.cnt

 - MyLibraryEnu.hlp

 - MyLibrary.bmp

 - MyLibrary.MyFunction.bmp

### Appendix

To create library help files, go to the  [Microsoft Technical Support web site](http://support.microsoft.com/download/support/mslfiles/hcwsetup.exe) and download and install Microsoft Help Workshop.

---

## Design Guidelines

### Function and Parameter Limits

- Limit sub-methods to a **maximum of 8 input/output parameters**
- Limit sub-method libraries to **20 functions maximum**
- Annotate sub-methods with descriptions including acceptable input ranges and expected output values

### Return Values

Sub-method libraries should include a return value to indicate success/failure:
- Use a **Boolean** value for simple success/fail indication
- Use an **error code** value for device command functions

### Naming Sub-Methods

- Use **Pascal case** (no spaces, capitalize each word)
- Use no more than **four words** to keep names concise
- Avoid underscores unless needed to control sort order in editors

```csharp
// Good examples
TransferSamples
InitializeDevice
ValidateBarcode

// Controlling sort order with underscore prefix
_01_Initialize
_02_LoadSamples
_03_Process
```

### Tracing Function Execution

All sub-methods should trace their start and end. Include this pattern in every sub-method:

**At the start of the sub-method:**
```csharp
Trace("========================================");
Trace("Starting: MyFunctionName");
Trace("========================================");
```

**At the end of the sub-method:**
```csharp
Trace("========================================");
Trace("Completed: MyFunctionName");
Trace("========================================");
```

### Library Usage Guidelines

- Use default libraries included with the software first
- Use Application Software (ASW) and Hamilton Standard Language (HSL) Extension libraries when additional functionality is needed
- Avoid personal or custom libraries; consult colleagues to add missing features to official libraries
- Avoid libraries that require separate installers when possible (complicates method sharing)
- Avoid libraries that deviate from Vector development environment (batch files, Python scripts, Excel VBA) unless absolutely necessary; document thoroughly if used

**Community Note — Library Installer Requirements:** Many Hamilton libraries (e.g., HSLJson, HSLLabwrAccess) rely on COM components that must be registered via an installer. Simply copying the `.hsl` files is not enough \u2014 you will get `"Invalid class string"` errors if the COM DLLs are not registered. The HSLExtensions library is preferred for new development because it does **not** require DLL registration and can be distributed as pure HSL source files. Library installers are typically built using [Inno Setup Compiler](https://jrsoftware.org/isinfo.php). *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314), [Accessing C Standard Library in HSL](https://labautomation.io/t/accessing-c-standard-library-in-hsl/5300))*

**Community Note — Hamilton Help Maker:** Hamilton provides a tool called **Hamilton Help Maker** that automatically generates `.chm` help files from any given HSL or Sub-method library. Features include creating help from `.hsl` or `.smt` files, an editable navigation tree, a content/HTML editor, and copy/paste support for images and formatted data. No installation is needed — just extract the ZIP and run `Hamilton_Help_Maker.exe`. *(Source: [Accessing C Standard Library in HSL](https://labautomation.io/t/accessing-c-standard-library-in-hsl/5300))*

**Community Note — Common Built-In COM Objects:** Windows includes many COM objects usable from HSL without any additional installation:
- `Scripting.FileSystemObject` — file system access (read/write files, folder management)
- `WScript.Shell` — Windows Shell interaction (registry, environment variables, running commands)
- `Shell.Application` — launching applications, opening files/folders
- `Excel.Application` — automate Microsoft Excel (if installed)
- `SAPI.SpVoice` — text-to-speech
- `MSScriptControl.ScriptControl` — execute VBScript or JScript at runtime (useful for date math and other calculations HSL lacks)

**Example — Reading Environment Variables from HSL:**
```csharp
object objShell;
variable strValue;
objShell.CreateObject("WScript.Shell");
strValue = objShell.ExpandEnvironmentStrings("%PATH%");
objShell.ReleaseObject();
```

**Example — VBScript Date Math via MSScriptControl:**
```csharp
object scriptControl;
variable strDate;
strDate = FStr(dateValue);
scriptControl.CreateObject("MSScriptControl.ScriptControl");
scriptControl.Language = "VBScript";
variable seconds;
seconds = scriptControl.Eval("Second(" + strDate + ")") +
          60 * scriptControl.Eval("Minute(" + strDate + ")") +
          3600 * scriptControl.Eval("Hour(" + strDate + ")");
```

**Community Note — Reading Registry Values:** The HSLExtensions Windows library can read Windows registry values. Use the `GetRegistryValue` function with the appropriate root key parameter (e.g., `3` for `HKEY_LOCAL_MACHINE`). This is useful for reading the computer name, environment variables, or other system settings. **Do not write to the registry from VENUS** — improper code can corrupt Windows. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

**Community Note — Modifying Liquid Classes at Runtime:** The Liquid Class library allows programmatic modification of aspiration and dispense parameters at runtime. This enables dynamic liquid handling where parameters are adjusted based on runtime conditions (e.g., varying viscosities). *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

**Community Note — Retrieving Labware Images:** A helper SMT function exists that retrieves the image file path from rack and template (carrier) labware definitions. Supply the labware ID, and the function outputs the full path of the image file. This can be used to dynamically populate custom dialog images for deck loading prompts. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*


## Guide to Setting Up COM Libraries in Visual Studio

This topic is somewhat multilayered, as there are a few options, but I’ll guide you through the basic setup in Visual Studio:
---

### Step 1: Install .NET Components

In Visual Studio, ensure you have the .NET components installed and are running .NET Framework 4.8 or above. If you’re unsure what packages are installed, follow these steps:

1. Open Visual Studio and select **Continue without code**:
    
<img width="1035" height="702" alt="image" src="image/60856d54-229d-4d09-a4dd-344dfa5fd725.png" />


2. Go to **Tools → Get Tools and Features…**:
    
<img width="1035" height="634" alt="image" src="image/eddd20ec-956f-4039-8260-2d2e972d2e24.png" />

3. Ensure that **.NET desktop development** is installed, and install it if not:
    
<img width="1035" height="579" alt="image" src="image/dff7d005-28a6-4d1d-beed-a30ccc3f6369.png" />


---

### Step 2: Create a New Project

1. Open Visual Studio and create a new project:
    
<img width="1035" height="697" alt="image" src="image/d0be0170-17db-44b4-addf-05fe95940f90.png" />

2. Select the **.NET Class Library** template. Ensure you select **C#** if you intend to use it, rather than Visual Basic:
   
<img width="1035" height="688" alt="image" src="image/76e540f7-a3a0-486c-a870-66a6baa2ad38.png" />


3. Use a framework version of 4.8 or above to access features such as threading and efficiency improvements. Choose a **unique project name** to avoid conflicts. For instance, instead of "PlottingLibrary," use something like "HSLPlotLib":
   
<img width="1035" height="697" alt="image" src="image/3b2b0f75-d3d7-4a47-a72c-1bbc9f3666d3.png" />


**WARNING:** Ensure your project name is unique, and no copies with the same name exist on your local system. Subsequent steps may overwrite anything with the same name.

---

### Step 3: Add Example C# Code

Here’s an example of C# code that explicitly defines a GUID and ProgID. These identifiers must be unique to your system and will be used later in Venus.

```csharp
using System;
using System.Runtime.InteropServices;

namespace ExampleCOMLibrary
{
    // Explicitly assign a GUID and ProgID
    [Guid("12345678-ABCD-1234-EFAB-1234567890AB")]
    [ProgId("ExampleCOMLibrary.AlphabetConverter")]
    [ComVisible(true)]
    public class AlphabetConverter
    {
        // Public method exposed via COM to return a letter's position in the alphabet
        public int GetLetterPosition(string letter)
        {
            if (string.IsNullOrEmpty(letter) || letter.Length != 1 || !char.IsLetter(letter[0]))
            {
                throw new ArgumentException("Input must be a single letter.");
            }

            char uppercaseLetter = char.ToUpper(letter[0]);
            return uppercaseLetter - 'A' + 1;
        }
    }
}
 ```
Use an online GUID generator, like [https://www.guidgenerator.com](https://www.guidgenerator.com) to generate a unique GUID.

---

### Step 4: Build the Solution

1. Build the solution. By default, your `.dll` will be located in the `bin → Debug → net48` folder of your project.

2. If you use dependencies from NuGet, they’ll be listed here. Consider using the `ILMerge` and `ILMerge.MSBuild.Task` NuGet packages to create a single `.dll` with all dependencies included.

---

### Step 5: Register the DLL

We need to register the DLL in Windows so it can be used by multiple processes.

**WARNING:** Ensure your GUID and ProgID are unique and no duplicates exist on your local system. This will overwrite anything with the same name.

1. Use the **Global Assembly Cache (GAC)** for registration. This allows your object to be shared across processes.

2. Run `RegAsm.exe` (for 32-bit applications) from the following path:
    ```
    C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe
    ```

3. Register your DLL using the following command (run Command Prompt as Administrator):
    ```
    "C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe" /codebase "C:\Path\To\Your\DLL\PlotLibrary.dll"
    ```

Once registered, the code can be used immediately. If you update the `.dll`, you don’t need to re-register it as long as the file path remains unchanged.

**To Unregister:**
If needed, you can unregister the DLL using:

    
    "C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe" /codebase /unregister "C:\Path\To\Your\DLL\PlotLibrary.dll"
    

---

### Step 6: Call the COM Object from Venus

Define the COM object from the DLL in Venus. Below is an example HSL code snippet:

```hsl
namespace hslAlphabet
{
    // Object in Venus to define the COM object
    object comObject;

    // Function declaration
    function convertNumberToLetter(variable xyz) variable
    {
        variable strReturn;
        // Create an instance of the COM object
        comObject.CreateObject("ExampleCOMLibrary.AlphabetConverter");

        // Call the method and store the result
        strReturn = comObject.NumberToLetter(xyz);

        return(strReturn);
    }
}

namespace _Method
{ 
    method main() void
    {
        // Initialize xyz to 3
        variable xyz (3);

        // Trace outputs the result as a string
        Trace("The value of ", xyz, " is: ", hslAlphabet::convertNumberToLetter(xyz));  
    } 
}
```

**WARNING:** Venus will use system resources for any compiled code run from COM libraries. If your program is resource-intensive, consider using an intermediary COM object or alternatives such as data piping, shared memory, or REST APIs.

---

Let me know if you’d like further details about intermediary COM objects. Happy building, and as always, sandbox your code!

# 10. Runtime Errors

## User-Defined Runtime Error Handling
Ideally, users should define error handling to prevent runtime errors from causing method failure or unsafe execution flow.

The error handling mechanism is based on the `onerror goto` statement and a global object `err` of type `error`. The `onerror goto` statement enables or disables a user-defined error handler. If an error handler is enabled, execution continues in that handler when an error occurs. However, if no error handler is enabled, program execution is aborted when an error occurs. There are three types of the `onerror goto` statement: `onerror goto` `id`, `onerror goto` `0` and `onerror resume next`.

The `onerror` statement syntax can have any of the following forms:

| Statement | Description |
| --- | --- |
| ``` onerror goto id ``` | Enables the error handler that starts at the label specified. If a runtime error occurs, control branches to the label, activating the error handler. The specified label must be in the same function or method as the `onerror` statement; otherwise, a syntax error occurs. The statement has no effect within an error handler. |
| ``` onerror resume next ``` | Specifies that, when a runtime error occurs, the control goes to the statement immediately following the statement where the error occurred where the execution continues. The `err` objects properties are reset to zero or zero-length strings () after an `onerror resume next` statement. The `err.Clear()` function can be used to explicitly reset `err`. |
| ``` onerror goto 0 ``` | Disables any enabled error handler in the current function or method. The statement has no effect within an error handler. |
| ``` resume next ``` | Resumes execution after an error handler is finished.  If the error occurred in the same function as the error handler, the execution resumes with the statement immediately following the statement that caused the error. If the error occurred in a called function, the execution resumes with the statement immediately following the statement that last called from the function containing the error-handler (or `onerror resume next` statement). The statement has no effect outside of an error handler. |

Use the global object `err` of type `error` to transfer error information from a location in the program execution to an error handler. Objects of type `error` represent run time errors and cannot be instantiated. For each valid program exists exactly one global error object with the name `err`. Objects of type `error` have pre-defined element functions. Their names are reserved. Functions to manipulate the global object `err` of type `error` are listed in [element functions](7. Data Element Functions#error).

### Example

```csharp
function f()
{
    //...
    onerror goto ErrorHandler;
    //...
    return;

    ErrorHandler :
    {
        onerror resume next;
        //...
        resume next;
    }
}

method Main()
{
    variable v;
    onerror goto UnhandledError;
    //...
    f();
    //...
    return;

    UnhandledError :
    {
        //...
        err.Clear();
        abort;
    }
}
```

## Runtime Error List

The following table lists all predefined runtime errors in HSL. Each entry includes the error ID, name, severity level, and a description. Errors marked with severity 'Error' will halt execution unless handled, while 'Warning' severity errors allow execution to continue.

| Error Name | Description | Example |
| --- | --- | --- |
| Array reference out of bound | The executor detected at the specified line an invalid index value to refer to an element of an array. | ```csharp<br>method main()<br>{<br>    variable i;<br>    long a[2];<br>    for (i = 0; i <= 2; i++)<br>        a[i] = i;    /* error 0xa1230019: array reference out of bound */<br>}<br>``` |
| Array size is not an integer | The executor detected at the specified line an error in the size of an array. | ```csharp<br>struct<br>{<br>    long a[1.5]; /* error 0xa2230026: array size not an integer */<br>} s;<br>``` |
| Automation type not supported | The executor detected at the specified line a reference of an automation function having a parameter whose automation type is not supported (go to [Automation types](7. Data Element Functions#automation-types) for more information). |  |
| Bad argument | The executor detected at the specified line an error in the function argument. | ```csharp<br>s.SetCurrentPosition(1.5); /* error 0xa1230034: bad argument */<br>``` |
| Bad argument parameter | The executor detected at the specified line an error in the specified function argument. | ```csharp<br>ActivateDelay(-5, hslSchedulingStart, methodHandle, "Plate 1", taskHandle, hslFlase);<br>/* error 0xa1230046: bad argument parameter 1 */<br>``` |
| Bad array identifier type | The executor detected at the specified line an unrecognized storage type for an array identifier. |  |
| Bad l-value | The executor detected at the specified line a bad left value for an operation. | ```csharp<br>method main()<br>{<br>variable v1, v2, v3;<br><br>v1 = 1.5;<br><br>v2 = 1;<br><br>v3 = v1 & v2;  /* error 0xa2230015: bad l-value */<br>}<br>``` |
| Bad memory type | The executor detected at the specified line a bad memory type for an array. |  |
| Bad number (2) | # Bad number<br><br>The executor detected at the specified line an error in a number.<br><br>The following example illustrates this error:<br><br>```csharp<br>method main()<br>{<br>    loop (2.0)  /* error 0xa2230009: bad number */<br>    {<br>        variable v;<br>        v = 1;<br>    }<br>}<br>``` |  |
| Bad r-value | The executor detected at the specified line a bad right value for an operation. | ```csharp<br>method main()<br>{<br>    variable v1, v2, v3;<br>    v1 = 1;<br>    v2 = 1.5;<br>    v3 = v1 \| v2;   /* error 0xa2230016: bad r-value */<br>}<br>``` |
| Bad tag identifier type | The executor detected at the specified line an invalid data type. |  |
| Bad tree | The executor detected an error in the structure of the syntax tree. |  |
| Bindings not found | The executor failed at the specified line to lookup the value bound to a formal parameter in the symbol table. |  |
| Copy out of bound | The executor detected at the specified line a structure copy that is out of bound. |  |
| Dynamic memory identifier not bound | The executor detected at the specified line an identifier of a dynamic memory object that was not bound to a valid value. |  |
| Failed to copy tag table | The executor failed at the specified line to copy the tag table. |  |
| Failed to create event | The parser or executor failed at the specified line to create the event. |  |
| Failed to create timer | The parser or executor failed at the specified line to create the timer. |  |
| Failed to lookup tag identifier in tag table | The executor detected at the specified line a tag identifier that isn't a member of the structure. |  |
| Failed to read file | The executor failed at the specified line to read the file. | ```csharp<br>file f;<br>string s;<br>f.ReadString(s); /* error 0xa123002d: failed to read file */<br>``` |
| Failed to set event | The executor failed at the specified line to set the event. |  |
| Failed to set timer | The executor failed at the specified line to set the timer. |  |
| Failed to wait event | The executor failed at the specified line to wait for the event to be signaled. |  |
| Failed to wait for thread(s) | The executor failed at the specified line to wait for one or more threads to be signaled. | ```csharp<br>function f()<br>{<br>}<br><br>method main()<br>{<br>    variable handles[];<br><br>    handles.AddAsLast( - Fork("f") );<br>    Join(handles, hslInfinite);  /* error 0xa223003d: failed to wait for thread(s) */<br>}<br>``` |
| Failed to wait timer | The executor failed at the specified line to wait for the timer to be signaled. |  |
| File not updatable | The executor detected at the specified line a request to update a non-updatable file. | ```csharp<br>method Main()<br>{<br>    file f;<br>    variable s;<br>    f.SetDelimiter(hslAsciiText);<br>    f.AddField(1, s, hslString);<br>    f.Open("c:\\temp\\ascii.txt", hslAppend);<br>    s = "hello\n";<br>    f.UpdateRecord(); /* error 0xa223003b: file not updatable */<br>    /* ... */<br>}<br>``` |
| Function has not been defined | The executor detected at the specified line a function that has not been defined. |  |
| Function identifier is protected | The parser or executor detected at the specified line a protected function identifier in the symbol table. This happens for example if a device is declared in a local scope. |  |
| Function identifier not found | The executor failed at the specified line to lookup a function identifier in the symbol table. |  |
| Identifier not found | The parser or executor could not find the specified identifier in the symbol table.<br><br>The following example illustrates this error as a run-time error of The executor:<br><br>```csharp<br>/* there is no sequence with the name 'nonExistingSequence' defined in the deck named ML_STAR of the system deck layout SystemLayoutTest.lay */<br><br>function f(device d)<br>{<br>    d.nonExistingSequence;  /* error 0xa1230003: failed to lookup identifier 'd.nonExistingSequence' in the symbol table */<br>}<br><br>method Main()<br>{<br>    device d("SystemLayoutTest.lay", "ML_STAR", hslTrue);<br>    f(d);<br>}<br>``` |  |
| Inserting identifier failed | The parser or executor could not insert the specified identifier into the symbol table. |  |
| Int64 not supported | 64 bit integers are not supported on a Windows 2000 platform. |  |
| Integer divide by zero (2) | # Integer divide by zero<br><br>The executor detected at the specified line an integer divided by zero (0). | ```csharp<br>method main()<br>{<br>    variable v1, v2;<br>    v1 = 0;<br>    v2 = 1 / v1; /* error 0xa2230036: integer divide by zero */<br>}<br>``` |
| Invalid entry | The executor detected an invalid symbol table entry. |  |
| L-value is not a structure identifier (2) | # L-value is not a structure identifier<br><br>The executor detected at the specified line a data reference that isn't a structure. |  |
| L-value is not an array identifier (2) | # L-value is not an array identifier<br><br>The executor detected at the specified line a data reference that isn't an array. |  |
| L-value not a number | The executor detected that the left hand side of the expression at the specified line is not a number. | ```csharp<br>variable v, s("a");<br>v = s + 1; /* error 0xa2230004: left hand side of expression is not a number */<br>``` |
| No context | The executor failed at the specified line to create a new symbol table (context). |  |
| No memory | The system could not allocate or access enough memory or disk space for the specified operation. | ```csharp<br>method m()<br>{<br>    variable v;<br>    long a[1000000000]; /* error 0xa0220001: No memory */<br>    return;<br>}<br>``` |
| Not an identifier | The executor detected that the symbol table entry of the identifier at the specified line is not an identifier. |  |
| Out of units | No schedulable resource units are currently available for the requested activity. |  |
| Overspecified | The executor detected at the specified line overspecified formal parameters of a function. | ```csharp<br>Sin(1,1); /* error 0xa2230037: overspecified actual parameters */<br>``` |
| R-value not a number | The executor detected that the right hand side of the expression at the specified line is not a number. | ```csharp<br>variable v, s("a");<br>v = 1 + s; /* error 0xa2230005: right hand side of expression is not a number */<br>``` |
| R-value not bound | The executor detected an r-value that was not bound to a valid value. |  |
| Recursive call | The executor detected at the specified line a (direct or indirect) recursive or concurrent function call. | ```csharp<br>function f();<br>function f()   /* error 0xa223003c: recursive or concurrent function call */<br>{<br>    f();<br>}<br>method main()<br>{<br>    f();<br>}<br>``` |
| Returning address | # Returning address of local variable or temporary<br><br>The executor detected at the specified line a function returning the address of a local variable or a temporary. Local variables and temporaries are destroyed when a function returns; consequently the address returned will almost certainly be invalid.<br><br>When returning the address of a variable, the address of a formal or global variable should be returned, which will continue to exist after the function ends. | ```csharp<br>function f()<br>{<br>    event e;<br>    return(e); /* error 0xa2230038: returning address of local variable or temporary */<br>}<br>``` |
| Sequence property not found | The specified sequence property was not found. |  |
| Setting value failed | The executor failed at the specified line to set the value of a symbol table entry. |  |
| Signal break | The executor detected at the specified line an invalid break-statement. |  |
| Signal return | The executor detected at the specified line an invalid return-statement. |  |
| Structure reference out of bound | The executor detected at the specified line an invalid reference to an element of a structure. | ```csharp<br>method main()<br>{<br>    variable i;<br>    struct<br>    {<br>        long a[2];<br>    } s;<br>    for (i = 0; i <= 2; i++)<br>        s.a[i] = i; /* error 0xa123001e: structure reference out bound*/<br>}<br>``` |
| Syntax error (2) | # Syntax error<br><br>The parser detected syntax error(s) in the method. |  |
| Tag identifier not bound | The executor detected at the specified line an identifier of a structure tag object that was not bound to a valid value. |  |
| Tag insert failed | The parser or executor failed at the specified line to insert an identifier into the tag table of a structure definition. |  |
| Temporary variable not found | The executor failed at the specified line to delete the identifier of a temporary variable in the symbol table. |  |
| Time-out interval elapsed | The time-out interval elapsed at the specified line. |  |
| Type mismatch (2) | # Type mismatch<br><br>The executor detected at the specified line a mismatch between the types of an actual and the corresponding formal parameter of a function. | ```csharp<br>string s;<br>s = IStr("1"); /* error 0xa1230014: type mismatch */<br>``` |
| Unable to enter nesting level | The executor failed at the specified line to enter the nesting level. |  |
| Unable to exit nesting level | The executor failed at the specified line to exit the nesting level. |  |
| Unable to find file | The executor could not find the file specified. | ```csharp<br>method main()<br>{<br>    << "c:\\nonexist.hsl";  /* error 0xa2230013: unable to find file */<br>}<br>``` |
| Underspecified | The executor detected at the specified line underspecified formal parameters of a function. | ```csharp<br>variable i;<br>i = IVal(); /* error 0xa223000d: underspecified actual parameters */<br>``` |
| Unknown function type | The executor detected at the specified line an unrecognized function type, i.e. the function referenced at the specified line has not been defined. | ```csharp<br>function f();<br>method main()<br>{<br>    f();    /* error 0xa1230012: unknown function type */<br>    return;<br>}<br>``` |
| Unrecognized token | The executor detected an unrecognized token. |  |
| Unrecognized type | The executor detected at the specified line an unrecognized storage type. |  |

**Community Note — Error Handling Patterns:**

**Returning Error Status with `StepReturn`:** When writing library functions that wrap instrument commands, use `err.GetId()` to capture the error code in an error handler, then use `StepReturn()` to control the return value based on whether an error occurred. This lets the caller check the return value instead of handling the error directly.

**Overriding "Not Executed Error":** Some VENUS steps generate a "Not Executed Error" when they don't execute (e.g., aspirate steps where some channels fail). You can use `onerror resume next` before such steps and check `err.GetId()` after to handle or suppress these errors programmatically.

**Checksum Verification Errors:** If a checksum verification error appears on a `.hsl` file, you can fix it by opening the file in the HSL Method Editor and re-saving it (with checksum verification disabled in System Configuration Editor). The `AddCheckSum` function in the Utility library can also regenerate checksums. There is no standalone command-line tool for checksum generation. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314), [Hamilton Checksum Generation](https://labautomation.io/t/hamilton-checksum-generation/1290))*

# 11. Scheduler

The HSL Scheduler is a powerful component for managing complex laboratory workflows involving multiple instruments and resources. It enables automated scheduling and execution of laboratory methods while handling resource allocation, timing constraints, and dynamic rescheduling.

This documentation covers all aspects of the Scheduler including:

- **Core Concepts**: Definitions, terminology, and fundamental scheduling principles
- **Workflow Management**: How to define, plan, and control workflows
- **Resources and Activities**: Modeling instruments and defining schedulable units of work
- **Task Control**: Managing task states, cancellation, and error handling
- **Configuration**: Scheduler settings and control directives
- **Library Functions**: Built-in functions for scheduling operations

The Scheduler operates in three distinct phases: Planning (building the activity graph), Scheduling (arranging activities to fulfill optimality criteria), and Controlling (executing and managing the workflow at runtime).

<!-- Legacy anchors for compatibility with older wiki links -->
<a id="workflow"></a>
<a id="method"></a>
<a id="task"></a>
<a id="activity"></a>
<a id="resource"></a>
<a id="unit"></a>
<a id="block"></a>
<a id="processing-specification"></a>
<a id="task-graph"></a>
<a id="activity-graph"></a>
<a id="gantt-chart"></a>
<a id="rgb"></a>
<a id="registermethod"></a>
<a id="activateat"></a>
<a id="activatedelay"></a>
<a id="activateafter"></a>
<a id="activatebefore"></a>
<a id="getmaxcount"></a>
<a id="getschedulersettings"></a>
<a id="setschedulersettings"></a>
<a id="getschedulersettings2"></a>
<a id="setschedulersettings2"></a>
<a id="getcurrenttaskid"></a>
<a id="taskiscancelable"></a>
<a id="taskisunschedulable"></a>
<a id="unscheduletask"></a>

---

## Definition and Acronyms

| Name | Description |
| --- | --- |
| Workflow,  Workflow-Process,  Process | A list of HSL methods and their precedence relations to be scheduled and executed by the Scheduler and by the Executor. |
| Method | A set of Activities to be scheduled and executed by the Scheduler and by the Executor. Associated with each [Activity](#activity) is a [Processing Specification](#processing-specification). |
| Task | An instance of a [Method](#method) compiled by the Scheduler. A Task consists of a sequence of [Activities](#activity) that must be processed in the order specified (i.e., there are precedence constraints). There is a [Resource](#resource) and a processing time associated with each Activity. A Task is represented as a single line in a task-oriented Gantt chart (see figure below). In some cases, [Method](#method) is used synonymously with Task. |
| Activity | An HSL [Block](#block) with an associated [Processing Specification](#processing-specification) represents an [Activity](#activity) to be scheduled and executed by the Scheduler and by the Executor (e.g., Pipetting Reagent). |
| Pre-Activity | A preprocessing [Activity](#activity) for another activity. Pre-activities are executed in parallel to the main-activities of a [Task](#task). |
| Post-Activity | A postprocessing [Activity](#activity) for another activity. Post-activities are executed in parallel to the main-activities of a [Task](#task). |
| Resource | Something that can perform some [Activity](#activity) or is needed for those Activities to occur, e.g., a Microlab STAR. |
| Unit | A resource is characterized by its type and the number of units it contains. Usually, each resource contains one set of units. In this case, the unit is called dedicated (dedicated instruments). If a resource contains more than one identical unit, the units are called parallel (parallel instruments). An activity that requires a resource with parallel units can be processed on any available unit. |
| Scheduling | Scheduling is the arrangement of the HSL methods to execute on a number of resources according to capacity, time, and precedence relations, and in a way that satisfies the [Optimality Criteria](#optimality-criteria). |
| Rescheduling | Dynamic scheduling of both, currently running workflows and newly requested workflows at any time. Rescheduling is the process of updating an existing schedule in response to disruptions. Disruptions (rescheduling factors) comprise:    - machine failure  - urgent task arrival  - task cancellation  - change in task priority  - delay in task arrival  - over or under estimation of processing times |
| Optimality Criteria | An aggregation of elementary objective criteria, e.g., minimization of the maximum execution time. |
| Block | A group of HSL statements enclosed in curly braces ({ }). |
| Processing Specification | A specification of the estimated duration and the resources required to perform an [Activity](#activity). |
| Gantt Chart | Schedules can be represented by Gantt charts (resource-oriented or task-oriented), as shown below. |
| RGB | The Red, Green, and Blue color space. |
| Syntax Error | An error, that occurs, when an HSL program is translated. Syntax errors are collected during the translation and reported in a summary. An HSL program, that contains syntax errors can not be executed. Examples: falsely written keywords, missing right parenthesis. |
| Scheduling Error | An error, that occurs, when an HSL program is scheduled. Scheduling errors are collected during the scheduling and reported in a summary. An HSL program, that contains scheduling errors can not be executed. Examples: Single steps outside of an [Activity](#activity), an Activity in a workflow definition, a cycle in the [Task Graph](#task-graph). |
| Execution Error,  Runtime Error | An error, that occurs, when an HSL program is executed. In the case of a runtime error the control of the program goes to an exception Handler. Examples: failed step execution, wrong type for an operation. |
| Task Graph | A set of nodes and directed arcs. The nodes represent the [Tasks](#task) and the directed arcs the precedence relations between the tasks. A weight is associated with each arc representing the time span between the two consecutive tasks. |
| Activity Graph | A set of nodes and directed arcs. The nodes represent the [Activities](#activity) and the directed arcs the precedence relations between the activities. A weight is associated with each arc representing the time span between the two consecutive activities. |

Task-oriented Gantt chart:

![](../image/TaskOrientedGanttChart.bmp)

Resource-oriented Gantt chart:

![](../image/ResourceOrientedGanttChart.bmp)

---

## Scheduling Concept

A scheduler must be able to schedule a [workflow](#workflow) of a system based on the current conditions and requests of the system and its [resources](#resource). A workflow is a single instance of one or more [methods](#method) that have been requested to run. The resources of a system include both the samples being processed and the instruments available to handle the workflow. A dynamic scheduler must also be able to reschedule both currently running workflows and newly requested workflows at any time.

The HxStandardLanguage component provides a Scheduler for workflows defined in HSL. The objective of the Scheduler is to minimize the maximum execution time of a set of methods to be executed on a number of resources and submitted to capacity, time, and precedence relations. HSL allows the application programs to define and manipulate the following scheduling objects:

- [Workflows](#workflow-relevant-data)
- [Resources](#resource-relevant-data)
- [Activities](#activity-relevant-data)

HSL provides scheduling objects and functions that method programmers can embed in their application program. The application program can define a scheduling problem (resource and workflow definition) and execute it by using the scheduling objects and functions provided by HSL.

The method programmer is responsible to define the resources, the workflow, and the [processing specification](#processing-specification) of the [activities](#activity) to be scheduled. The activities, an HSL block with an associated processing specification, build the basic scheduling units. An activity may reference zero or more low single steps of the commands involved in the workflow.

### Best Practices

> Tips for effective scheduling:
>
> - Keep the resource model as simple as possible
> - Proceed from a simple resource model to a more refined resource model
> - Avoid scheduling high capacity resources that never reach their maximum occupation (e.g., a Cytomat Incubator)
> - Always compare the schedule results after a modification
> - Define as few activities as possible - remove succeeding activities requiring identical resources
> - Whenever possible, insert start-start-dependencies between the tasks
> - Try to get a stair of tasks as regular as possible by increasing the delay between succeeding tasks and/or by increasing the duration of some specific activities
> - For a cyclic reschedule at runtime, keep the number of tasks that are scheduled but not yet started as minimal as possible
> - Write tasks (methods) that perform a complete process for one single entity like one probe, one plate, one batch, etc.

---

## Scheduling Phases

Three phases are distinguished during the scheduling of an HSL [workflow](#workflow). In a first phase, the Scheduler walks over the syntax trees built by the Parser. During the syntax tree walking the Scheduler constructs an [activity graph](#activity-graph). The activity graph built during this phase is a non-editable simple graph of plannable nodes. The graph contains only time and precedence constraints specified by the methods in the workflow. The graph contains no resource constraints. In a second phase, the Scheduler arranges the activities of the methods by inserting [resource](#resource) constraints into the graph in a way that fulfils the [optimality criteria](#optimality-criteria). In the third phase the Scheduler controls the workflow as described in [Workflow Control](#workflow-control).

![](../image/SchedulingPhases.bmp)

---

## Workflow Planning

During the planning phase the Scheduler walks over the syntax trees built by the Parser and breaks down the methods in the workflow into tasks and activities. The time estimates for these activities are then determined, and an activity graph is constructed with each of its nodes representing an activity. The graph gives a representation of the interdependencies between the tasks and activities of the execution of the workflow.

![](../image/WorkflowPlanning.bmp)

---

## Workflow Scheduling

The objective of the scheduling phase is to arrange the tasks and activities of the workflow in a way that fulfills the [optimality criteria](#optimality-criteria), and to construct a time schedule showing the start and finish time for each activity. The basic scheduling decision is to order the [activities](#activity-relevant-data) on each [resource](#resource-relevant-data), i.e., to fix the precedence relations between the activities.

![](../image/WorkflowScheduling.bmp)

---

## Workflow Relevant Data

The [workflow](#workflow) definition represents a workflow in HSL in a form that allows scheduling by the Scheduler. The workflow definition consists of a set of [methods](#method) and their precedence relations, criteria to indicate the earliest start of the methods, and information about the [resources](#resource-relevant-data), such as available and requested resources etc.

An HSL program can have, at most, one workflow (i.e., one function specified with the keyword workflow). If defined, the workflow represents the start and the end of the HSL program. It doesn't accept arguments and can't be called from the program. A return statement in the workflow terminates the program and waits until all runnable tasks have completed. The definition of a workflow in an HSL program causes the Scheduler to be invoked automatically at runtime. Workflows support error handlers and abort handlers in the same way as methods and functions do.

### Workflow definition syntax

HSL has three callable unit types, each with a specific purpose:

| Keyword | Purpose | Can be entry point? |
|---------|---------|---------------------|
| `workflow` | Orchestrates multiple methods with scheduling | Yes (automatic) |
| `method` | Standalone executable unit | Yes (`Main`) |
| `function` | Reusable code block | No |

**Basic workflow syntax:**
```csharp
workflow MyWorkflow()
{
    // Register and activate methods here
}
```

### Workflow Functions

- [RegisterMethod( )](#registermethod)
- [ActivateAt( )](#activateat)
- [ActivateDelay( )](#activatedelay)
- [ActivateAfter( )](#activateafter)
- [ActivateBefore( )](#activatebefore)

Before activating methods in a workflow, the methods must be registered together with their actual parameter values. This operation is a call to the built-in registration function:

| ``` RegisterMethod( ``` | ``` someMethod, ``` | ``` // [in]: file name of method to be registered ``` |
| --- | --- | --- |
|  | ``` someMethodViewName, ``` | ``` // [in]: view name of method to be registered ``` |
|  | ``` someMethodId, ``` | ``` // [out] resp. [in]: ID of registered method ``` |
|  | ``` [,...]); ``` | ``` // [in], [out] or [in/out]: params of the method to be registered ``` |

#### RegisterMethod Parameters

| Name | [Direction] Type | Description |
| --- | --- | --- |
| someMethod | [in] string | The file name of the method to be registered. The file name can be relative or absolute. The file specified is searched in the following directories in the following sequence:  1) in the same directory of the file that contains the call to the built-in registration function  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable. Remark If the parameter someMethodId specifies an already registered method, this parameter is ignored in [Scheduling Phase III](#scheduling-phases) (controlling). |
| someMethodViewName | [in] string | The view name of the method to be registered. Used in views. Remark If the parameter someMethodId specifies an already registered method, this parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |
| someMethodId | [out] integer      [in] integer  [out] integer | The direction and meaning of this parameter depends on the [scheduling phases](#scheduling-phases) as follows: Phase I: Planning If the function succeeds, a unique identifier (integer; > 0) of the registered method is returned via this parameter. Phase III: Controlling [in] The unique identifier of the registered method returned via this parameter during the [Scheduling Phase I](#scheduling-phases) (Planning). This is especially useful to bind a new parameter set to an already registered method at runtime. The parameters someMethod and someMethodViewName are ignored in this case (--> pass empty strings).  [out] If the function succeeds, a unique identifier (integer; > 0) of the registered method is returned via this parameter. Remark Because scheduling is divided into three phases -- Planning, Scheduling, and Controlling ([scheduling phases](#scheduling-phases)), the Scheduler requires this parameter to be declared at global scope if a task is scheduled in the Controlling phase, which uses a method registered in the Planning phase. |
| [,...] | [in, optional] \*,  [out, optional] \*,  [in/out, optional] \* | Zero or more arguments to be passed from the workflow to the method to be activated (\* = any built-in type). Remarks 1) If an argument must be passed by a variable, the variable must be declared in the global scope.  2) Each of the arguments are passed twice to the method, the first time in the [Scheduling Phase I](#scheduling-phases) (Planning) and the second time in  [Scheduling Phase III](#scheduling-phases) (Controlling). |

#### RegisterMethod Return

Non-zero if the function succeeds; otherwise zero (0).

#### RegisterMethod Description

The built-in registration function registers a method together with its actual parameter values for subsequent use in calls to one of the built-in activation functions (see below). The same method can be registered more than once. This is especially useful to bind multiple parameter sets to the same method.

#### RegisterMethod Example

```csharp
scheduleronly
{
    // Register HCV methods parametrized by a reagent volume (20 or 50)
    RegisterMethod("HCVMethod.hsl", "HCV Method, vol = 20 ul",hcv20MethodId, 20);
    RegisterMethod("HCVMethod.hsl", "HCV Method, vol = 50 ul", hcv50MethodId, 50);
}
//...
executoronly
{
    // Re-Register HCV methods parametrized by a new reagent volume (40 or 100)
    RegisterMethod("", "", hcv20MethodId, 40);  // param 1 and 2 ignored
    RegisterMethod("", "", hcv50MethodId, 100); // param 1 and 2 ignored
}
```

The basic operation on the registered methods in a workflow is activation, which schedules a method to become active at a certain time. This operation is a call to one of the built-in activation functions:

| ``` ActivateAt( ``` | ``` YYYY, ``` | ``` // [in]: year (integer) ``` |
| --- | --- | --- |
|  | ``` MM, ``` | ``` // [in]: month (integer) ``` |
|  | ``` DD, ``` | ``` // [in]: day of the month (integer) ``` |
|  | ``` hh, ``` | ``` // [in]: hour (integer) ``` |
|  | ``` mm, ``` | ``` // [in]: minute (integer) ``` |
|  | ``` ss, ``` | ``` // [in]: second (integer) ``` |
|  | ``` someMethodId, ``` | ``` // [in]: ID of registered method to be activated ``` |
|  | ``` someTaskViewName, ``` | ``` // [in]: view name of task to be activated ``` |
|  | ``` someTaskId, ``` | ``` // [out] resp. [in/out]: ID of activated method (task) ``` |
|  | ``` [,inheritCancel]); ``` | ``` // [in, optional]: cancel inheritance option ``` |
|  |  |  |
| ``` ActivateDelay( ``` | ``` somePeriod, ``` | ``` // [in]: relative time span (integer) ``` |
|  | ``` anotherTaskId, ``` | ``` // [in]: ID of already activated method (task) ``` |
|  | ``` someMethodId, ``` | ``` // [in]: ID of registered method to be activated ``` |
|  | ``` someTaskViewName, ``` | ``` // [in]: view name of task to be activated ``` |
|  | ``` someTaskId, ``` | ``` // [out] resp. [in/out]: ID of activated method (task) ``` |
|  | ``` [,inheritCancel]); ``` | ``` // [in, optional]: cancel inheritance option ``` |
|  |  |  |
| ``` ActivateAfter( ``` | ``` somePeriod, ``` | ``` // [in]: relative time span (integer) ``` |
|  | ``` anotherTaskId, ``` | ``` // [in]: ID of already activated method (task) ``` |
|  | ``` someMethodId, ``` | ``` // [in]: ID of registered method to be activated ``` |
|  | ``` someTaskViewName, ``` | ``` // [in]: view name of task to be activated ``` |
|  | ``` someTaskId, ``` | ``` // [out] resp. [in/out]: ID of activated method (task) ``` |
|  | ``` [,inheritCancel]); ``` | ``` // [in, optional]: cancel inheritance option ``` |
|  |  |  |
| ``` ActivateBefore( ``` | ``` somePeriod, ``` | ``` // [in]: relative time span (integer) ``` |
|  | ``` anotherTaskId, ``` | ``` // [in]: ID of already activated method (task) ``` |
|  | ``` someMethodId, ``` | ``` // [in]: ID of registered method to be activated ``` |
|  | ``` someTaskViewName, ``` | ``` // [in]: view name of task to be activated ``` |
|  | ``` someTaskId, ``` | ``` // [out] resp. [in/out]: ID of activated method (task) ``` |
|  | ``` [,inheritCancel]); ``` | ``` // [in, optional]: cancel inheritance option ``` |

#### Activation Parameters

| Name | [Direction] Type | Description |
| --- | --- | --- |
| YYYY,MM,DD,hh,mm,ss | [in] integer | Absolute earliest start time of the method to be activated. Remark These parameters are ignored in [Scheduling Phase III](#scheduling-phases) (controlling). |
| somePeriod | [in] integer | Earliest start time of the specified method to be activated relative to another already activated method (task) [s]. Remark This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |
| someMethodId | [in] integer | Either the ID of a registered method to be activated, or the ID of an already activated method (task). The second case is especially useful to introduce an additional precedence relation between two already activated methods (tasks). Remark This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |
| someTaskViewName | [in] string | The view name of the task to be activated. Used in views. Remark This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |
| someTaskId | [out] integer        [in/out] integer | The direction and meaning of this parameter depends on the [scheduling phases](#scheduling-phases) as follows: Phase I: Planning If the function succeeds, a unique identifier (integer; > 0) of the task associated to the activated method (see built-in library functions Fork and Join) is returned via this parameter. Phase III: Controlling [in/out] This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (controlling). Remark Because scheduling is divided into three phases - Planning, Scheduling and Controlling ([Scheduling phases](#scheduling-phases)) the Scheduler requires this parameter to be declared at global scope if it is used in an executoronly statement. |
| anotherTaskId | [in] integer | The ID of an already activated method (task) that is related to the method to be activated. Remarks 1) Each of the built-in activation functions returns via the parameter someTaskId a unique identifier (integer; > 0) of the task associated to the activated method.    2) Specifying the predefined HSL constant `hslSchedulingStart` as the ID of the related task in the After, Before or Delay form of the activation functions relates the method to be activated to the start time of the scheduling.        3) Specifying the predefined HSL constant hslLatestTaskStart as the ID of the related task in the Delay form of the activation functions relates the method to be activated to the start time of the latest task. If the workflow contains no tasks, `hslLatestTaskStart` defaults to `hslSchedulingStart`.        4) Specifying the predefined HSL constant `hslLatestTaskEnd` as the ID of the related task in the After form of the activation functions relates the method to be activated to the completion time of the latest task. If the workflow contains no tasks, `hslLatestTaskEnd` defaults to hslSchedulingStart.        5) This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (controlling). |
| inheritCancel | [in, optional] integer | Indicates whether the new task inherits the cancel from the predecessor task. If the value of this parameter is not equal to zero (0) and if the predecessor task is canceled, the new task is canceled. If omitted, this parameter defaults to zero (0; false). Remarks 1) This parameter is a per task property, not a per precedence property.  2) This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |

#### Activation Return

Non-zero if the function succeeds; otherwise zero (0).

#### Activation Description

The At form of the built-in activation functions specifies the earliest start of the method someMethodId by its absolute activation time. The earliest activation time is max(currentTime, someTime), where someTime = { YYYY, MM, DD, hh, mm, ss }. The scheduler configuration setting [ControlPolicy](#scheduler-configuration) has no influence on tasks activated using the At form of the built-in activation functions.

![](../image/ActivateAt.bmp)

The Delay form of the built-in activation functions specifies the earliest start of the method someMethodId by its activation time relative to the start of anotherTaskId (start-start precedence). The earliest activation time is max(currentTime, someTime + somePeriod), where someTime is the absolute activation time of anotherTaskId. Specifying `hslSchedulingStart` as the ID of the related task in the Delay form of the activation functions relates the method to be activated to the start time of the scheduling.

![](../image/ActivateDelay.bmp)

The last two forms specify the earliest start of the method someMethodId by its activation time relative to the end of anotherTaskId (end-start precedence).

The After form of the built-in activation functions specifies that someMethodId must start after anotherTaskId completed. The earliest activation time of someMethodId is max(currentTime, completionTime + somePeriod), where completionTime is the completion time of anotherTaskId.

![](../image/ActivateAfter.bmp)

The Before form of the built-in activation functions specifies that someMethodId must complete before anotherTaskId starts. The latest completion time of someMethodId is max(currentTime, someTime + somePeriod), where someTime is the activation time of anotherTaskId.

![](../image/ActivateBefore.bmp)

Scheduling always maintains the precedence relations of the methods as they are defined in the workflow. These precedence relations can be represented by an arbitrary acyclic directed graph ([task graph](#task-graph)). If the graph is not acyclic, the Scheduler reports a scheduling error.

Pre-empting a method isn't allowed, so a method can't be interrupted
while processing and resumed at a later time. Each method is executed in a
separate thread of control, and the methods in a workflow are processed in
parallel.

Because the activation functions [ActivateAt](#activateat), [ActivateDelay](#activatedelay), [ActivateAfter](#activateafter), and [ActivateBefore](#activatebefore) do not change scheduling decisions during execution time (they return non-zero for success), it is best practice to place these activation calls in a `scheduleronly` block (go to [Scheduling Flow Control](#scheduling-flow-control) for more information).

The definition files of the methods activated in a workflow must automatically be included by the Scheduler into the workflow definition file. Multiple activation of the same method requires the associated definition file to be included once per activation. To avoid name clashes in this case, the definition files must be included into different namespaces.

#### Workflow Example

```csharp
// Workflow definition
variable firstMethodId(0);
variable secondMethodId(0);
variable firstTaskId(0);
variable secondTaskId(0);
variable thirdTaskId(0);
workflow Workflow1()
{
    scheduleronly
    {
        variable year(2002), month(08), day(06), hour(10), minute(00), second(00);
        variable somePeriod(10*60);

        // Register methods
        RegisterMethod("FirstMethod.hsl", "First Method", firstMethodId);
        RegisterMethod("SecondMethod.hsl", "Second Method", secondMethodId);

        // Activate methods
        ActivateAt(year, month, day, hour, minute, second,
                firstMethodId,
                "001",
                firstTaskId);
                ActivateDelay(somePeriod,
                firstTaskId,
                secondMethodId,
                "002",
                secondTaskId);
        ActivateDelay(somePeriod,
                secondTaskId,
                secondMethodId,
                "003",
                thirdTaskId);
    }

    executoronly
    {
        // Synchronize methods
        Join(firstTaskId, hslInfinite);
        Join(secondTaskId, hslInfinite);
        Join(thirdTaskId, hslInfinite);
    }
}
```

---

## Writing Workflows

A generic HSL [workflow](#workflow) consists of three blocks of code:

 - a [scheduleronly](#scheduling-flow-control) block

 - an intermediate block

 - an [executoronly](#scheduling-flow-control) block

---

## Resource Relevant Data

A [resource](#resource) represents something that can perform some [activity](#activity) or is needed for those activities to occur, e.g., a Microlab STAR. The Scheduler needs information about the available and required resources involved in the [workflow](#workflow). That information is provided by the method programmer and is used to synchronize the activities scheduled according to the [processing specification](#processing-specification) associated with the activity. Resources are built-in HSL objects that can be declared at global or local scope. Because scheduling is divided into three [phases](#scheduling-phases) - Planning, Scheduling, and Controlling - the Scheduler requires resources to be declared at global scope. Resources have a finite capacity, are not consumable, do not have a lifetime, and cannot be aggregated.

### Resource definition syntax

Declare resources at global scope for scheduling:

```csharp
// Syntax: resource name(maxCount, color, "viewName");
resource ML_STARRes(1, hslBlack, "Microlab STAR");
```

Resources can also be declared locally within functions, but global scope is required for scheduling across multiple methods.

### Resource initializers

| Name | [Direction] Type | Description |
| --- | --- | --- |
| maxCount | [in] integer | The maximum usage count (number of identical units) for the resource. Must be greater than or equal to zero (0). |
| color | [in] integer | The color associated to the resource. Used in [Gantt-Charts](#gantt-chart). It can be one of the predefined color constants (`hslRed`, `hslGreen` etc.) or an integer number representing an [RGB](#rgb) color value. |
| viewName | [in] string | The view name of the resource. Used in Gantt-Charts. |

Objects of the type resource have pre-defined element functions. Their names are reserved.

### Resource element functions

| Type | Element function | Description |
| --- | --- | --- |
| `resource` | GetMaxCount() | Returns the maximum number of resource units (integer, constant during a run). |
|  | GetEnabledCount() | Returns the number of currently enabled resource units (integer). |
|  | GetAvailable() | Returns the number of currently available resource units (integer, numberOfAvailableUnits = numberOfActualUnits - numberOfDisabledUnits). Remark This value is not available until the workflow is executed. |
|  | GetViewName() | Returns the (user defined) view name of the resource (string). |
|  | Disable(  unit  [,cancelTaskOnDemand]) | Disables the specified unit of the resource. Parameters [in] unit  The unit of the resource to disable (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#getmaxcount)).    [in, optional] cancelTaskOnDemand  Indicates whether a task that requires this unit to execute an activity should be cancelled on demand (i.e., as soon as the next activity requires this unit) or whether the activity requiring this unit should wait (integer; if zero don't cancel task, otherwise cancel task; defaults to don't cancel task). Return Non-zero if the function was successful; otherwise zero (0). Remarks 1) This is especially useful to signal a resource breakdown to the Scheduler before re-scheduling the workflow based on the new resource availability.  2) An activity that requires a disabled unit to execute can't start until the disabled unit is enabled.  3) If a task is cancelled during the transition from one activity to the next, it's not determined whether the cancel handler of the first or the second activity is executed. The cancel handler of both activities must be able to handle the cancellation of the task. |
|  | Enable(unit) | Enables the specified unit of the resource. Parameter [in] unit  The unit of the resource to be enabled (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#getmaxcount)). Return Non-zero if the function was successful; otherwise zero (0). Remark This is especially useful to make a previously broken resource available again to the Scheduler before re-scheduling the workflow based on the new resource availability. |
|  | IsEnabled(unit) | Indicates whether the specified unit of the resource is enabled Parameters [in] unit  The unit of the resource (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#getmaxcount)). Return Non-zero if the unit is enabled; otherwise zero (0). |
|  | DisableAll(  [cancelTaskOnDemand]) | Disables all units of the resource. Parameters [in, optional] cancelTaskOnDemand  Indicates whether a task that requires this unit to execute an activity should be cancelled or whether the activity requiring this unit should wait (integer; if zero don't cancel task, otherwise cancel task; defaults to don't cancel task). Return Non-zero if the function was successful; otherwise zero (0). |
|  | EnableAll() | Enables all units of the resource. Return Non-zero if the function was successful; otherwise zero (0). |
|  | EqualsToResource(res) | Determines whether the specified resource is equal to the current resource. Parameters [in] res  The resource to compare with the current resource. Return Non-zero if the specified resource is equal to the current resource; otherwise zero (0). |
|  | SetDistribution(  distribution  [,distributionOption]) | Specifies the distribution of the resource units that the Scheduler uses. Parameters [in] distribution  Specifies the distribution of the resource units as:     | Distribution | Description | | 0 | First fit, the Scheduler selects the first unit that fits best. | | 1 | Next fit, the Scheduler selects the next unit that fits best. | | 2 | Random fit, the Scheduler selects a random unit that fits best. |     [in] distributionOption  The meaning of this optional parameter depends of the distribution as follows:     | Distribution | Meaning | | 0 | None | | 1 | Specifies the starting value for the next fit distribution (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#getmaxcount)).  Specifying zero for this parameter, draws a random starting value for the next fit distribution. | | 2 | Specifies the seed for the random fit distribution (integer, must be greater than or equal to zero).  Specifying zero for this parameter, initializes the random-number generator with a seed based on the system timer. Remark Because the random-number generator is global to all resources, the last seed specified wins. |    Return The seed that was used to initialize the random-number generator (integer). |

### Resource Example

Fine grained resource model of a Microlab STAR.

```csharp
resource arm(1, hslBlack, "Arm");
resource autoload(1, hslGrey, "Autoload");
resource iSWAP(1, hslDarkGrey, "iSWAP");
resource temperatureCarrier_1(1, hslRed, "Temperature Carrier 1");
resource temperatureCarrier_2(1, hslDarkRed, "Temperature Carrier 2");
resource washer_1(1, hslBlue, "Washer 1");
resource washer_2(1, hslDarkBlue, "Washer 2");
```

Coarse grained resource model of a Microlab STAR.

```csharp
resource ML_STARRes(1, hslBlack, "Microlab STAR");
```

Instruments are the candidates modeled by resources. Instruments can be integrated into a method in many different ways:

1) by a command (COMponent), e.g., the Microlab STAR

2) by a terminal program (COM port), e.g., AGOWA Magnetic Separator

3) by an external program (Shell)

4) by a component (Automation object), e.g., Bio-Tek Microplate Reader

The granularity of the resource modeling depends on the problem domain, and therefore must be defined by the method programmer.

Commands are involved in a method by the instantiation of a device object. To avoid multiple instantiation of the same command in a workflow, device objects must be shared among the methods in a workflow using the global declaration specifier. They must have an identical name as well as an identical deck layout. Consequently, resources and deck sequences are shared among the methods in a workflow, thereby representing the correct model.

// Microlab STAR device

```csharp
global device ML_STAR("SystemDeckLayout.lay", "ML_STAR", hslTrue);
```

// Microlab STAR resource

```csharp
global resource ML_STARRes(1, hslBlack, "Microlab STAR");
method Method1()
{
}
```

---

## Dedicated Units

Usually all [resources](#resource) contain one element sets of [units](#unit). In this case the unit is called dedicated. If a resource contains more than one identical units the units are called parallel. An [activity](#activity) that requires a resource containing parallel units can be processed on any of the available units.

An activity can be dedicated to a specific unit of a resource that schedules the activity to be activated on the specified unit. This constraint can be specified by passing the specific unit in the parameter dedicatedUnits to the activity block associated to the activity (go to [Activity Relevant Data](#activity-relevant-data) for more information).

```csharp
variable dedicatedUnit;
resource washer(2, hslBlue, "Washer");
dedicatedUnit = 2;
activity (120, washer, 1, dedicatedUnit, hslBlue, "Wash", 120, 180)
{
    // Wash on unit 2
    ...
}
```

---

## Activity Relevant Data

An HSL block with an associated [processing specification](#processing-specification) represents an [activity](#activity) to be scheduled by the Scheduler. Activities are the basic scheduling units. The Scheduler may receive information (a processing specification) about the estimated execution time of the activities involved in the [workflow](#workflow). For this purpose, a function or method may activate itself at a later time by the execution of the passivation statement activity. This is useful to represent an activity that takes some time.

### Activity definition syntax

Activities are HSL blocks with scheduling metadata. They define what work needs to be done and what resources are required:

```csharp
// Basic activity block
activity (duration, requiredResource, count, dedicatedUnit, color, "name") 
{
    // Activity code here
}

// Activity with cancellation handler
activity (duration, resArray, countArray, unitArray, color, "name", minDur, maxPlanDur, maxExecDur)
{
    // Activity code
}
oncanceltask
{
    // Cleanup if task is cancelled
}
```

### Activity Parameters (bindings)

| Name | [Direction] Type | Description |
| --- | --- | --- |
| duration | [in] integer | The estimated time needed to execute the activity (s). |
| requiredResources[ ] | [in] array of resources or single resource | An array of resources or a single resource that are (is) needed to perform the activity. This can be an empty array or a resource containing no service units. This allows to model activities that require no resources to perform. The parameters requiredResources and requiredCounts must either both be single valued or both be an array. The arrays requiredCounts and requiredResources must have the same size. |
| requiredCounts[ ] | [in] array of integers or single integer | An array of associated usage counts or a single usage count that are (is) needed to perform the activity. This can be an empty array or a zero usage count. This allows to model activities that require no resources to perform. The parameters requiredResources and requiredCounts must either both be single valued or both be an array. The arrays requiredCounts and requiredResources must have the same size. Remarks 1) The required usage counts must have a value of zero or one.  2) For more than one unit from the same resource, repeat the resource in the array of required resources as many times as needed, each time requiring one unit. |
| dedicatedUnits[ ] | [in/out], [out] reference to array of variables or single variable | A reference to an array of variables or to a single variable to retrieve (specify) the units of the resources the activity is (must be) planned on. To avoid specifying the units of the planned resources for the activity, use an empty array or pass zero (0) as the value of the variable(s).  To specify that these activities must be planned on any other unit of any resource, pass the same (arbitrary) negative integer number as the value of the variable(s) to two or more activities within the same task.  The size of the array dedicatedUnits must be less than or equal to the size of the array requiredResources. The dedicated unit of a resource is returned as a positive integer value. Remarks 1) These values are not available until the workflow is executed.  2) The method programmer is responsible to map these logical units dedicated by the Scheduler to physical units as they are needed by the Executor. Example  | Logical unit | Physical unit | | 1 | Washer 1 | | 2 | Washer 2 | |
| color | [in] integer | The color associated to the activity. Used in Gantt views. This can be one of the predefined color constants (`hslRed`, `hslGreen` etc.) or an integer number representing an [RGB](#rgb) color value. |
| viewName | [in] string | The view name associated to the activity. Used in [Gantt-Charts](#gantt-chart). |
| minExecutedDuration | [in, optional] integer | Minimum executed duration for the activity (s; defaults to duration). Must be greater than or equal to 0 and less than or equal to duration. If specified explicitly (and not equal to `hslUseDefault`), the Scheduler monitors the minimum executed duration constraint at runtime, otherwise not. Any violation of the constraint cancels the task associated to the causing activity. |
| maxPlannedDuration | [in, optional] integer | Maximum planned duration for the activity (s; defaults to [MaxActivityDurationFactor](#scheduler-configuration) x duration). Must be greater than or equal to duration and less than or equal to infinite. This is useful to specify that the maximum duration between the start of two succeeding activities must not exceed an upper limit at schedule time. Specifying a maximum planned duration allows to fully control any critical timings inside a method and ensures repeatability for every task executing this method. For example, to add a reagent, incubate and then wash to a plate. Then, set the time for these consecutive activities to the desired time the reagent is in contact with the samples on the plate. The Scheduler does NOT monitor the maximum planned duration constraint at runtime (use parameter maxExecutedDuration instead). |
| maxExecutedDuration | [in, optional] integer | Maximum executed duration for the activity (s; defaults to [MaxActivityDurationFactor](#scheduler-configuration) x duration). Must be greater than or equal to duration and less than or equal to infinite. This is useful to specify that the maximum duration between the start of two succeeding activities must not exceed an upper limit at runtime. Specifying a maximum duration allows to fully control any critical timings inside a method and ensures repeatability for every task executing this method. For example, to add a reagent, incubate and then wash to a plate. Then, set the time for these consecutive activities to the desired time the reagent is in contact with the samples on the plate. If specified explicitly (and not equal to `hslInfinite` or `hslUseDefault`), the Scheduler monitors the maximum executed duration constraint at runtime. Any violation of the constraint cancels the task associated to the causing activity.  If maxExecutedDuration is less than maxPlannedDuration, maxPlannedDuration is set to maxExecutedDuration. |
| statisticIndex | [in, optional] integer | Specifies the index of the statistic to use to estimate the activity duration from the statistical data. Supported statistics are:     | Index | Statistic | | 0 | Don't estimate activity duration (default). | | -1 | Use arithmetic mean of measured activity durations to estimate activity duration. | | -2 | Use min of measured activity durations to estimate activity duration. | | -3 | Use max of measured activity durations to estimate activity duration. | | N | Use moving average over the last N (> 0) measured activity durations to estimate activity duration. |     Use the predefined constant hslUseDefault to specify statistic index 0. |
| activityGUID | [in, optional] string | A "globally" unique identifier (GUID) that allows the statistic to distinguish this activity from other activities (up to 255 characters; must not be empty; defaults to the view name). Use the predefined constant hslUseDefault to automatically assign the view name as a GUID to this activity. |

### Activity Description

The activity statement specifies the passage of time to execute an activity in a method on a number of resources with associated usage counts. This can correspond to a period of working or a period of waiting. Specifying an estimated execution time for an activity using the activity statement prevents the Scheduler from delving into the associated [block](#block) during the syntax tree walking (go to [scheduling phases](#scheduling-phases) for more information). If the minimum or maximum duration are not specified explicitly, they default to the duration and [MaxActivityDurationFactor](#scheduler-configuration) x duration. The activity statement has no effect at execution time, except that the parameter expressions are evaluated and the statements inside the associated block are executed. The workflow definition must not contain activity statements ([scheduling error](#scheduling-errors)).

If a cancel handler has been specified for an activity block by means of the optional oncanceltask block, program control on a cancelled task is transferred directly to the cancel handler. This is especially useful for task cleanup operations. A cancel handler may contain activity blocks. These activity blocks however, will not be scheduled until the exceptional situation when the handler is executed. The activity blocks contained in a cancel handler have higher priority when they are scheduled against the current resource occupation.

If a task gets cancelled during the transition from one activity to the next, it's not determined whether the cancel handler of the first or the second activity gets executed. The cancel handler of both activities must be able to handle the cancellation of the task.

Cancelling a task after the last activity has no effect, the task is considered as processed.

A cancelled task cannot be resumed, neither in a cancel nor in an error handler. A cancel handler will never be executed in a non-scheduled method.

In non-scheduled methods (i.e., methods not involved in a workflow), activity blocks are executed but oncanceltask blocks aren't. The same is true in abort handlers. Activities in abort handlers will not be scheduled.

If a Vector error is raised outside of an activity, the same exception handling as in non-scheduled methods are applied.

If a Vector error is raised inside of an activity the exception handling proceeds as follows:

1. If an error handler has been activated, the error handler gets executed
2. If no error handler has been activated but the activity has a cancel handler, the cancel handler gets executed if the scheduler configuration setting [ErrorPolicy](#scheduler-configuration) has been set to 0 (execute task cancel handler if an unhandled exception has been raised; default), otherwise the cancel handler will not be executed
3. If no error handler has been activated and the activity has no cancel handler, the exception is propagated back up the call stack. If the exception is unhandled, the workflow is aborted.

If two consecutive activities require the same resource, both activities are scheduled on the same resource unit. The same is true for the cancel handler activities.

### Activity Remark

Each of the parameters (bindings) of the activity statement are evaluated twice: the first time in [scheduling phase I](#scheduling-phases) (planning), and the second time in [scheduling phase III](#scheduling-phases) (controlling).

### Activity Example

To specify that the activity Pipette takes 300 seconds to perform on one of the two identical Microlab STAR Instruments, let the corresponding method execute the statements:

```csharp
variable dedicatedUnit;
global device ML_STAR_1("SystemLayout.lay", "ML_STAR_1", hslTrue);
global device ML_STAR_2("SystemLayout.lay", "ML_STAR_2", hslTrue);
global resource ML_STARRes(2, hslBlack, "Microlab STAR");
activity(300, ML_STARTRes, 1, dedicatedUnit, hslBlue, "Pipette with Tips")
{
    if (1 == dedicatedUnit)
        Pipette(ML_STAR_1, ...);
    if (2 == dedicatedUnit)
        Pipette(ML_STAR_2, ...);
}
oncanceltask
{
    // Task has been cancelled -> cleanup
    activity(30, ML_STARTRes, 1, dedicatedUnit, hslBlack, "Move Plate")
    {
        if (1 == dedicatedUnit)
            MovePlate(ML_STAR_1, ...);
        if (2 == dedicatedUnit)
            MovePlate (ML_STAR_2, ...);
    }
}
```

---

## Action Relevant Data

Actions are similar to activities, but don't require resources. They represent something that takes time without needing exclusive access to equipment.

```csharp
// Basic action block
actionblock (duration, color, \"name\")\n{\n    // Action code here\n}\n\n// Action with cancellation handler\nactionblock (duration, color, \"name\", statisticIndex, \"actionGUID\")\n{\n    // Action code\n}\noncancelaction\n{\n    // Cleanup if action is cancelled\n}\n```

### Action Parameters (bindings)

| Name | [Direction] Type | Description |
| --- | --- | --- |
| duration | [in] integer | The estimated time needed to execute the action (s). |
| color | [in] integer | The color associated to the action (used in Gantt views). It can be one of the predefined color constants (hslRed, hslGreen etc.) or an integer number representing an RGB color value. |
| viewName | [in] string | The view name associated to the action. Used in Gantt views. |
| statisticIndex | [in, optional] integer | Specifies the index of the statistic to use to estimate the action duration from the statistical data. Supported statistics are:     | Index | Statistic | | 0 | Don't estimate the action duration (default). | | -1 | Use arithmetic mean of measured action durations to estimate the action duration. | | -2 | Use min of measured action durations to estimate the action duration. | | -3 | Use max of measured action durations to estimate the action duration. | | N | Use moving average over the last N (> 0) measured action durations to estimate the action duration. | |
| actionGUID | [in, optional] string | A "globally" unique identifier (GUID) that allows the statistic to distinguish this action from other actions (up to 255 characters; must not be empty; defaults to the view name). Use the predefined constant hslUseDefault to automatically assign the view name as a GUID to this action. |

### Action Description

The `actionblock` specifies the passage of time to execute a block in a method. This can correspond to a period of working or a period of waiting. Specifying an estimated execution time for an action using the `actionblock` prevents the Scheduler from delving into the associated block during the syntax tree walking (go to [scheduling phases](#scheduling-phases) for more information). The `actionblock` has no effect at execution time, except that the parameter expressions are evaluated, and the statements inside the associated block are executed. The workflow definition can't contain `actionblock`s (scheduling error).

If a cancel handler has been specified for an `actionblock` by means of the optional `oncancelaction` block, program control on an aborted method is transferred directly to the cancel handler. This is especially useful for method cleanup operations. A cancel handler may not contain `actionblock`s.

If a method gets aborted during the transition from one action to the next, it's not determined whether the cancel handler of the first or the second `actionblock`s gets executed. The cancel handler of both actions must be able to handle the cancellation of the method.

Aborting a method after the last action has no effect, the method is considered as processed.

An aborted method can resume in a cancel-handler. Resuming continues after the aborted action. A cancel handler is never executed in a non-scheduled method.

In non-scheduled methods (i.e., methods not involved in a workflow), `actionblock`s are executed, but `oncancelaction` blocks aren't. The same applies to abort handlers. Method blocks in abort handlers aren't scheduled.

If a Vector error is raised outside of a action, the same exception handling as in non-scheduled methods applies. If a Vector error is raised inside of a action the exception handling proceeds as follows:

1. If an error handler has been activated, the error handler gets executed
2. If no error handler has been activated but the action has a cancel handler, the cancel handler gets executed if the scheduler configuration setting [ErrorPolicy](#scheduler-configuration) has been set to zero (0; execute method cancel handler if an unhandled exception has been raised; default), otherwise the cancel handler will not be executed
3. If no error handler has been activated and the action has no cancel handler, the exception is propagated back up the call stack. If the exception is unhandled the workflow gets aborted.

In scheduling phase I (planning, go to [scheduling phases](#scheduling-phases) for more information), all but the `actionblock`s are ignored.

### Action Example

To specify that the action Pipette takes 300 seconds to perform let the corresponding method execute the statements:

```csharp
actionblock(300, hslBlue, "Pipette with Tips")
{
    Pipette(ML_STAR, ...);
}
oncancelaction
{
    // Method has been cancelled -> cleanup
}
```

---

## Task States

Overview of the processing states of a task:

| State | Description | Visible in view data |
| --- | --- | --- |
| notScheduled | The task is not scheduled. | no |
| notSchedulable | The task is not schedulable. | yes |
| scheduled | The task is scheduled. | yes |
| running | The task is running. | yes |
| processed | The task is processed. | yes |
| cancelling | The task is cancelling. | yes |
| cancelled | The task is cancelled. | yes |
| unscheduled | The task is unscheduled. | yes |

![](../image/TaskStates.bmp)

---

## Workflow Control

An important use of the [activity graph](#activity-graph) - built by the Scheduler - occurs during the execution of the workflow. Normally, the time schedule cannot be followed exactly during the execution. As soon as a disturbance occurs in the original plan, it becomes necessary to reschedule a new time schedule for the remaining portion of the workflow.

---

## Scheduling Control

An HSL Application program must be able to either include the user at runtime to create an interactive [workflow](#workflow) or operate without a user in an automated environment.

### Schedule Statement

Activate the Scheduler at runtime to schedule a sub-workflow:

```csharp
schedule
{
    // Sub-workflow code to be scheduled
    ActivateDelay(delay, hslSchedulingStart, methodId, "000", taskId);
}
```

Or schedule all unscheduled tasks:

```csharp
schedule;  // Schedules all tasks in state notScheduled or unscheduled
```

### Remark

Any sched\_statements in an abort handler registered via [RegisterAbortHandler( )](6. Functions#built-in-library-functions) are ignored (i.e., additional tasks cannot be activated when a workflow is being aborted.

### Scheduling Control Example 1

```csharp
workflow W()
{
    //...
    // Register methods
    RegisterMethod( "HCVMethod.hsl", "HCV Method, vol = 20 ul", hcv20MethodId, 20);
    RegisterMethod( "HCVMethod.hsl", "HCV Method, vol = 50 ul", hcv50MethodId, 50);

    //...
    while(!done)
    {
        // Read worklist, interpret worklist,
        // switch over methods to be activated
        //...
        if (methodName == "HCV" && volume == 50)
        {
            schedule
            {
                ActivateDelay(delay, hslSchedulingStart, hcv50MethodId, "000", taskId);
            }
        }
        //...
    }
}
```

File: HCVMethod.hsl

```csharp
method M()
{
    //...
    activity(...)
    {
    }
    //...
}
```

### Reschedule Statement

```csharp
reschedule;  // Reschedule all unschedulable tasks based on current resource availability
```

This activates the Scheduler at runtime and reschedules all currently unschedulable tasks (go to [Task States](#task-states) for more information) in the workflow based on the current resource availability. This is especially useful to activate the Scheduler in an automated environment at runtime at any time to reschedule a running workflow after a resource breakdown. This statement is ignored in [scheduling phase I](#scheduling-phases) (planning). Rescheduling and unscheduling (go to [UnscheduleTask](#unscheduletask) for more information) are serialized by the system (i.e., no parallel unscheduling and scheduling).

```csharp
reschedule(taskId);  // Reschedule remaining activities of a specific running task
```

This activates the Scheduler at runtime and reschedules all activities of the specified running task (go to [Task States](#task-states) for more information) that have not yet been started. This is especially useful to activate the Scheduler in an automated environment at runtime at any time to reschedule a running task after an activity completed earlier than planned. This statement is ignored in [scheduling phase I](#scheduling-phases) (planning) and for tasks that are not running (go to [Task States](#task-states) for more information). Rescheduling and unscheduling (go to [UnscheduleTask](#unscheduletask) for more information) are serialized by the system (i.e., no parallel unscheduling and scheduling).

### Scheduling Control Example 2

```csharp
global variable resourceBreakdown(hslFalse);
global variable cs(0);
workflow W()
{
    cs = SynInitializeCriticalSection();
    //...
    //...
    executoronly
    {
        SynEnterCriticalSection(cs);
        if (resourceBreakdown)
        {
            SynLeaveCriticalSection(cs);
            reschedule;
        }
        else
        {
            SynLeaveCriticalSection(cs);
        }
    }
    //...
}
```

### Scheduling Control Example 3

```csharp
method M()
{
    //...

    activity(10*60, Cytomat, 1, dedicatedUnit, hslGreen, "Incubate")
    {
        //...
    }
    executoronly
    {
        reschedule(GetCurrentTaskId());
    }
    //...
}
```

---

## Scheduling Control Directives

Control directives are used to control the scheduler.

```csharp
schedulerprompt = 0;  // 0, 1, or 2
```

| Directive | Description |
| --- | --- |
| schedulerprompt = number | Controls the dialog box prompting a security warning message before scheduling starts. The number must be one of { 0, 1, 2 }.  The control directive is ignored in all input files except the one supplied to the Executor via IHxExecute::SetInput().     | Value | Description | | 0 | A warning is displayed before scheduling starts (at edit and run time; default). | | 1 | A warning is displayed before scheduling starts in HxRun, if the simulation flag is switched off (at run time only, no warning at edit time). | | 2 | No warning is be displayed before scheduling starts (neither at edit nor at run time). | |

---

## Scheduling Flow Control

Just as the `executoronly` statement prevents the Scheduler - but not the Executor - from delving into the associated block during the syntax tree walking (go to [Scheduling Phases](#scheduling-phases) for more information), the `scheduleronly` statement prevents the Executor - but not the Scheduler - from delving into the associated block during the syntax tree walking. The `scheduleronly` statement has no effect at execution time except that the statements inside the associated block will not be executed. Consequently programming an `executoronly` block inside a `scheduleronly` block or vice versa represents a semantic error. The full HSL grammar is supported inside `scheduleronly` and `executoronly` blocks. The `executoronly` and the `scheduleronly` statement allows to separate the statements in a workflow or method into a schedulable and a executable set.

In non-scheduled methods (i.e., methods not involved in a workflow), executoronly blocks are executed, but scheduleronly blocks aren't. The same is true in abort handlers.

### Flow control syntax

Use `executoronly` and `scheduleronly` blocks to separate code for the Scheduler vs the Executor:

```csharp
scheduleonly
{
    // Only processed during scheduling phase (planning)
    // NOT executed at runtime
}

executoronly
{
    // Only processed during execution phase
    // Skipped during scheduling
}
```

---

## Constraint Monitoring

The Scheduler monitors timing constraints at runtime, if, and only if, specified explicitly in the activity statement. Any violation of the explicit constraint cancels the [task](#task) associated to the causing [activity](#activity).

### Constraint Monitoring Example 1

To specify a timing constraint for the minimum executed duration of an activity, explicitly set a value for the parameter minExecutedDuration in the [activity statement](#activity-relevant-data). In this case, the minimum executed duration is monitored, but the maximum executed duration is not.

```csharp
duration = 120 ;
minExecutedDuration = 2*duration/3 ;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", minExecutedDuration)
{
    //...
}
```

### Constraint Monitoring Example 2

To specify a timing constraint for the maximum executed duration of an activity explicitly set a value for the parameter maxExecutedDuration in the [activity statement](#activity-relevant-data). In this case, the maximum executed duration is monitored, but the minimum executed duration is not.

```csharp
duration = 120 ;
maxExecutedDuration = 3*duration/2 ;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", hslUseDefault, hslUseDefault, maxExecutedDuration)
{
    //...
}
```

### Constraint Monitoring Example 3

To specify a timing constraint for both, the minimum and the maximum executed duration of an activity explicitly set a value for both, the parameter minExecutedDuration and the parameter maxExecutedDuration in the [activity statement](#activity-relevant-data). In this case, both the minimum executed duration and the maximum executed duration are monitored.

```csharp
duration = 120 ;
minExecutedDuration = 2*duration/3 ;
maxExecutedDuration = 3*duration/2;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", minExecutedDuration, hslUseDefault, maxExecutedDuration)
{
    //...
}
```

---

## Optimality Criteria

The objective of the Scheduler is to minimize the maximum execution time

![](../image/OptimalityCriteria.bmp)

where Ci denotes the completion time of [task](#task) i.

---

## Predefined Constants

Since the following constants are built
into HSL (i.e., it isn't necessary to explicitly define them before use).
These constants can be used anywhere in the code to represent the values
shown.

| Name | Value | Meaning |
| --- | --- | --- |
| hslWhite | 0x00ffffff | A system-defined color. |
| hslBlack | 0x00000000 | A system-defined color. |
| hslDarkGray | 0x00404040 | A system-defined color. |
| hslGray | 0x00c0c0c0 | A system-defined color. |
| hslRed | 0x000000ff | A system-defined color. |
| hslDarkRed | 0x00000080 | A system-defined color. |
| hslYellow | 0x0000ffff | A system-defined color. |
| hslDarkYellow | 0x00008080 | A system-defined color. |
| hslGreen | 0x0000ff00 | A system-defined color. |
| hslDarkGreen | 0x00008000 | A system-defined color. |
| hslCyan | 0x00ffff00 | A system-defined color. |
| hslDarkCyan | 0x00808000 | A system-defined color. |
| hslBlue | 0x00ff0000 | A system-defined color. |
| hslDarkBlue | 0x00800000 | A system-defined color. |
| hslMagenta | 0x00ff00ff | A system-defined color. |
| hslDarkMagenta | 0x00800080 | A system-defined color. |
| hslSchedulingStart | -2147483648 | Specifying the predefined HSL constant hslSchedulingStart as the ID of the related task in the [After](#activateafter), [Before](#activatebefore) or [Delay](#activatedelay) form of the task activation functions relates the method to be activated to the start time of the scheduling. |
| hslLatestTaskStart | -2147483647 | Specifying the predefined HSL constant hslLatestTaskStart as the ID of the related task in the [Delay](#activatedelay) form of the task activation functions relates the method to be activated to the start time of the latest task. If the workflow contains no tasks, hslLatestTaskStart defaults to hslSchedulingStart. |
| hslLatestTaskEnd | -2147483646 | Specifying the predefined HSL constant hslLatestTaskEnd as the ID of the related task in the [After](#activateafter) form of the task activation functions relates the method to be activated to the completion time of the latest task. If the workflow contains no tasks, hslLatestTaskEnd defaults to hslSchedulingStart. |
| hslUseDefault | -2147483648 | Use system-defaults. |
| HSL\_SCHEDULE |  | Scheduler constant, automatically defined if the Parser recognizes a [workflow definition](#workflow-relevant-data). |
| HSL\_ACTION\_METHOD |  | Scheduler constant, automatically defined if the Parser recognizes a method containing actions. |

---

## Scheduler Configuration

The Scheduler allows the following values to be configured using the built-in library functions [GetSchedulerSettings](#getschedulersettings), [SetSchedulerSettings](#setschedulersettings), [GetSchedulerSettings2](#getschedulersettings2) and [SetSchedulerSettings2](#setschedulersettings2) respectively:

| Name | Value | Type | Description |
| --- | --- | --- | --- |
| ControlCycleTime | 1000 | long | Specifies the time interval (in milliseconds) between two control cycles of the Scheduler (sensitivity to start activities). |
| ControlPolicy | 0 | long | Indicates whether it's allowed to start activities earlier than originally planned (0 = allowed, 1 = not allowed). |
| ErrorPolicy | 0 | long | Indicates whether the task cancel handler of the currently running activity should be executed if an unhandled exception (Vector Error) has been raised in the activity (0 = execute task cancel handler if an unhandled exception has been raised, 1 = don't execute task cancel handler if an unhandled exception has been raised). |
| TaskPreActivationTime | 10 | long | Specifies the time interval (in seconds) between the pre-activation and the activation of a task (if necessary), which is used to parse a new method tree for the task. |
| BranchingMode | 0 | long | Specifies the mode of the Schedulers underlying branch-and-bound algorithm     | Value | Description | | 0 | accelerated task and activity branching | | 1 | exhaustive task and activity branching | | 2 | exhaustive task branching and accelerated activity branching | | 3 | accelerated task branching and exhaustive activity branching | |
| MaxDisposableTasks | 5 | long | Specifies the maximum number of processed/cancelled tasks to preserve in the time schedule during the next (re)schedule. |
| MaxOptimizedUnits | 30 | long | Specifies the threshold at which the units of a resource are no longer optimized. Adjusting this threshold is especially useful to speed up scheduling for a resource with a high number of units. |
| MaxActivityDurationFactor | 2 | float | Specifies the default maximum planned duration factor for an activity as    MaxActivityDuration = MaxActivityDurationFactor \* ActivityDuration    Adjusting this factor is especially useful in limiting the scheduler's ability to extend the maximum planned duration of an activity. The maximum planned duration of the activities aren't monitored. The factor must be greater than or equal to 1. |
| SearchingIntervalFactor | 6 | float | Specifies the default factor for the incremental time interval where the scheduler searches a solution for a task as    SearchingInterval = SearchingIntervalFactor \* DurationOfShortestActivity |
| LogActivityDurations | 0 |  | Indicates whether to log the activity durations at runtime (integer; 0 = don't log, 1 = log; defaults to 1 = log). Logging activity durations is useful to statistically improve the time estimate of the activity durations. |
| EstimateActivityDurations | 0 |  | Indicates whether to statistically improve the time estimate of the activity durations at runtime (integer; 0 = don't improve time estimate, 1 = improve time estimate; defaults to 1 = improve time estimate). |
| ProgressChangedInterval | 1000 | long | Specifies the time interval (in milliseconds) at which progress changed events are fired during scheduling. |
| ShowTaskDialog | 1 | long | Indicates whether to show the task dialog during workflow execution (0 = don't show, 1 = show; defaults to 1 = show). |
| TimeScaleFactor | 1.0 | float | The time scale factor for simulation mode. When simulation is on, this scales task dependencies and activity durations. Can be adjusted using GetTimeScaleFactor() and SetTimeScaleFactor(). |

---

## Library Functions

Library functions are pre-defined. Their names are reserved. Library functions are:

| Function | Description |
| --- | --- |
| GetTaskIds(  taskStatus,  taskIdArray) | The GetTaskIds function retrieves the identifiers of all tasks with the specified status. Parameters [in] taskStatus  Task status (0 = all task statuses)     | Status | Description | | 1 | The task is not scheduled. | | 2 | The task is not schedulable. | | 3 | The task is scheduled. | | 4 | The task is running. | | 5 | The task is canceling. | | 6 | The task is canceled. | | 7 | The task is processed. |     [in/out] taskIdArray  Array of variables to retrieve the identifiers of all tasks with the given status. Return Non-zero if the function succeeds; otherwise zero (0). |
| GetCurrentTaskId( ) | The GetCurrentTaskId function retrieves the identifier of the current task. Return A positive integer value if there is a current task, zero if there is no current task. |
| GetCurrentTaskViewName( ) | The GetCurrentTaskViewName function retrieves the view name of the current task. Return The view name of the current task if there is a current task, an empty string if there is no current task. |
| GetTaskViewName(taskId) | The GetTaskViewName function retrieves the view name of the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data) . Return If the specified task exists, the view name of the specified task, otherwise an empty string. |
| GetMethodViewName(taskId) | The GetMethodViewName function retrieves the view name of the method associated to the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return If the specified task exists, the view name of the method associated to the specified task, otherwise an empty string. |
| GetCurrentActivityViewName() | The GetCurrentActivityViewName function retrieves the view name of the current activity of the current task. Remark This function should only be called within activity blocks. Return The view name of the current activity if there is a current activity, an empty string if there is no current activity. |
| GetCurrentActivityDuration() | The GetCurrentActivityDuration function retrieves the ideal duration of the current activity of the current task.       Remark This function should only be called within activity blocks. Return The ideal duration (in seconds) of the current activity if there is a current activity, -1 if there is no current activity. |
| GetCurrentActivityPlannedDuration() | The GetCurrentActivityPlannedDuration function retrieves the planned duration of the current activity of the current task.       Remark This function should only be called within activity blocks. Return The planned duration (in seconds) of the current activity if there is a current activity, -1 if there is no current activity. |
| GetCancelledActivityViewName(taskId) | The GetCancelledActivityViewName function retrieves the view name of the canceled activity of the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return If the specified task exists and has been canceled, the view name of the canceled activity of the specified task, otherwise an empty string. |
| GetWorkflowFileName() | The GetWorkflowFileName function retrieves the path and name of the topmost HSL source file that includes the current HSL source file. Usually, this is the name of the file containing the workflow. |
| TaskIsCancelable(taskId) | Returns whether the task with the specified ID is cancelable. A task is then cancelable if the run state of the Executor is initialized or running and if the processing state of the task (go to [Task States](#task-states) for more information) is running or is scheduled. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return Non-zero if the task is cancelable; otherwise zero (0). Remark The function must not be used in connection with actions. |
| CancelTask(taskId) | Cancels the processing of the specified task. The task must be cancelable (see function [TaskIsCancelable()](#taskiscancelable)). The task is canceled before it executes the next statement in an activity. That means outstanding blocking calls as for example instrument low-level steps cannot be canceled immediately. The processing state of a canceled task changes first to canceling and then canceled. All planned resources of a canceled task are released. A canceled task will not be removed neither from the task graph nor from the activity graph. A canceled task will further be returned in any view data.If a cancel handler has been specified for the activity block currently being executed (go to [Activity Relevant Data](#activity-relevant-data) for more information), program control on a canceled task is transferred directly to the cancel handler. This is especially useful for task cleanup operations. A canceled task cannot be resumed, neither in a cancel nor in an error handler.  If a task gets canceled during the transition from one activity to the next, it's not determined whether the cancel handler of the first or the second activity gets executed. The cancel handler of both activities must be able to handle the cancellation of the task.  Canceling a task after the last activity has no effect; the task is considered processed. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Specifying 0 for this parameter cancels all currently cancelable tasks. Return Non-zero if the task has been canceled; otherwise zero (0). Remark The function must not be used in connection with actions. |
| TaskIsUnschedulable(taskId) | Returns whether the task with the specified ID is unschedulable. A task is then unschedulable if its processing state (go to [Task States](#task-states) for more information) is scheduled. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return Non-zero if the task is unschedulable; otherwise zero (0). Remark The function must not be used in connection with actions. |
| UnscheduleTask(  taskId,  removeTask) | Unschedules the specified task. The task must be unschedulable (see [TaskIsUnschedulable()](#taskisunschedulable) function). Unscheduling a task unschedules all successors of the specified task in the task graph. All planned resources of an unscheduled task are released. Unscheduling and scheduling are serialized by the system (→ no parallel unscheduling and scheduling). Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Specifying 0 for this parameter unschedules all currently unschedulable tasks.    [in] removeTask  Specifies whether to remove the task and its activities from the task and the activity graph respectively. Return Non-zero if the task has been unscheduled; otherwise zero (0). Remark The function must not be used in connection with actions. |
| GetTaskStatus(taskId) | The GetTaskStatus function retrieves the status of the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return If the specified task exists, the status of the specified task (see below) is displayed; otherwise, zero (0) is displayed.     | Status | Description | | 1 | The task is not scheduled. | | 2 | The task is not schedulable. | | 3 | The task is scheduled. | | 4 | The task is running. | | 5 | The task is canceling. | | 6 | The task is canceled. | | 7 | The task is processed. | | 8 | The task is unscheduled. | |
| GetTaskCancelReason(taskId) | The GetTaskCancelReason function retrieves the reason why the specified task has been canceled. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return If the specified task exists and has been canceled, the reason for the cancellation is displayed; otherwise, zero (0) is displayed.     | Reason | Description | | 0 | The task was not found or has not been canceled. | | 1 | The task has been canceled by the user. | | 2 | The task has been canceled by the method. | | 3 | The task has been canceled by the system. | | 4 | The task has been canceled because of a constraint violation. | | 5 | The task has been canceled because it was no longer schedulable. | | 6 | The task has been canceled because it was no longer executable. | | 7 | The task inherited the cancel from its predecessor. | |
| ValidateTaskResources(taskId) | The ValidateTaskResources function ensures that the resources associated to the activities of the specified task are all enabled. The task must be runnable (i.e., running or scheduled), and only activities of the task that have not yet started are taken into account. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return Non-zero if all resources associated to the activities of the specified task are enabled; otherwise zero (0; i.e., the task is not runnable or not all resources associated with the activities of the task are enabled). |
| GetMethodProperties(  methodId,  isVisible) | The GetMethodProperties function gets the properties that specify the behavior of a registered method. Parameters [in] methodId  The ID of the registered method as returned by the register function [RegisterMethod()](#registermethod).    [out] isVisible  Specifies whether the registered method with the specified ID is visible via the user interface function (default is "true"). Return Non-zero if the function succeeds; otherwise zero (0). |
| SetMethodProperties(  methodId,  isVisible) | The SetMethodProperties function sets the properties that modify the behavior of a registered method. Parameters [in] methodId  The ID of the registered method as returned by the register function [RegisterMethod()](#registermethod).    [in] isVisible  Specifies whether the registered method with the specified ID is visible via the user interface function (default is "true"). Return Non-zero if the function succeeds; otherwise zero (0). Remark The function must not be used in connection with actions. |
| SetTaskProperties(  taskId,  isUnschedulable,  isCancelable) | The SetTaskProperties function sets the properties that modify the behavior of a scheduled task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data).    [in] isUnschedulable  Specifies whether the task with the specified ID is unschedulable via the interface functions IHxSchedule::TaskIsUnschedulable() or IHxSchedule::UnscheduleTask() (default is "true").    [in] isCancelable  Specifies whether the task with the specified ID is cancelable via the interface functions IHxSchedule::TaskIsCancelable() or IHxSchedule::CancelTask() (default is "true"). Return Non-zero if the function succeeds; otherwise zero (0). Remark Note that setting the task properties using the SetTaskProperties function doesn't influence the return values of the built-in HSL library functions [TaskIsUnschedulable()](#taskisunschedulable), [UnscheduleTask()](#unscheduletask), TaskIsCancelable(), and CancelTask().    The function must not be used in connection with actions. |
| SetTaskViewName(  taskId,  taskViewName) | The SetTaskViewName function sets the view name of the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data).    [in] taskViewName  The view name of the task (string). Return Non-zero if the function succeeds; otherwise zero (0). |
| EnableReschedule() | Enables the reschedule-statement if it's triggered by the interface function IHxSchedule::Schedule(). Remark Note that the EnableReschedule function doesn't influence the behavior of the reschedule-statement if it's triggered by the workflow definition.    The function must not be used in connection with actions. |
| DisableReschedule() | Disables the reschedule-statement if it's triggered by the interface function IHxSchedule::Schedule(). Remark Note that the DisableReschedule function doesn't influence the behavior of the reschedule-statement if it's triggered by the workflow definition. |
| RescheduleIsEnabled() | Indicates whether the reschedule-statement is enabled if it's triggered by the interface function IHxSchedule::Schedule() (defaults to hslTrue = enabled). Remark Note that the RescheduleIsEnabled function doesn't reflect the behavior of the reschedule-statement if it's triggered by the workflow definition. |
| GetSchedulerSettings(  controlCycleTime, taskPreActivationTime,  controlPolicy,  errorPolicy,  branchingMode, maxDisposableTasks,  maxOptimizedUnits,  maxActivityDurationFactor,  searchingIntervalFactor) | The GetSchedulerSettings function retrieves the current Scheduler control settings. This is especially useful to configure the Scheduler control settings on a per method level using the SetSchedulerSettings function. Parameters [out] controlCycleTime  Specifies the time interval (in milliseconds) between two control cycles of the Scheduler (sensitivity to start activities; integer; defaults to 1000 milliseconds).    [out] taskPreActivationTime  Specifies the time interval (in seconds) between the pre-activation and the activation of a task (if necessary, used to parse a new method tree for the task; integer; defaults to 10 seconds).    [out] controlPolicy  Indicates whether activities can start earlier than originally planned (0 = allowed, 1 = not allowed; defaults to 0 = allowed)    [out] errorPolicy  Indicates whether the task cancel handler of the currently running activity should be executed if an unhandled exception (Vector Error) has been raised in the activity (0 = execute task cancel handler if an unhandled exception has been raised, 1 = don't execute task cancel handler if an unhandled exception has been raised).    [out] branchingMode  Specifies the mode of the Schedulers underlying branch-and-bound algorithm (0 = accelerated, 1 = exhaustive; defaults to 0 = accelerated).    [out] maxDisposableTasks  Specifies the maximum number of processed/canceled tasks to preserve in the time schedule during the next (re)schedule (integer; defaults to 5).    [out] maxOptimizedUnits  Specifies the threshold at which the units of a resource are no longer optimized (integer; defaults to 30). Adjusting this threshold is especially useful to speed up scheduling for a resource with a high number of units.    [out] maxActivityDurationFactor  Specifies the default maximum planned duration for an activity as    MaxActivityDuration = maxActivityDurationFactor \* ActivityDuration    (float; must be greater than or equal to 1; defaults to 2). Adjusting this factor is especially useful in limiting the scheduler's ability to extend the maximum planned duration of an activity. The maximum planned duration of the activities aren't monitored.    [out] searchingIntervalFactor  Specifies the default factor for the incremental time interval where the scheduler searches a solution for a task as    SearchingInterval = SearchingIntervalFactor \* DurationOfShortestActivity    (float; must be greater than or equal to 1; defaults to 6). Increasing this factor may speed up scheduling if the tasks contain long activities. |
| SetSchedulerSettings(  controlCycleTime, taskPreActivationTime,  controlPolicy,  errorPolicy,  branchingMode, maxDisposableTasks,  maxOptimizedUnits,  maxActivityDurationFactor,  searchingIntervalFactor) | The SetSchedulerSettings function sets the current Scheduler control settings. This is especially useful to configure the Scheduler control settings on a per method level. Parameters [in] controlCycleTime  Specifies the time interval (in milliseconds) between two control cycles of the Scheduler (sensitivity to start activities; integer; defaults to 1000 milliseconds).    [in] taskPreActivationTime  Specifies the time interval (in seconds) between the pre-activation and the activation of a task (if necessary), which is used to parse a new method tree for the task (integer; defaults to 10 seconds).    [in] controlPolicy  Indicates whether activities can start earlier than originally planned (0 = allowed, 1 = not allowed; defaults to 0 = allowed)    [in] errorPolicy  Indicates whether the task cancel handler of the currently running activity should be executed if an unhandled exception (Vector Error) has been raised in the activity (0 = execute task cancel handler if an unhandled exception has been raised, 1 = don't execute task cancel handler if an unhandled exception has been raised; defaults to 0).    [in] branchingMode  Specifies the mode of the Schedulers underlying branch-and-bound algorithm (0 = accelerated, 1 = exhaustive; defaults to 0 = accelerated).    [in] maxDisposableTasks  Specifies the maximum number of processed/canceled tasks to preserve in the time schedule during the next (re)schedule (integer; defaults to 5).    [in] maxOptimizedUnits  Specifies the threshold at which the units of a resource are no longer optimized (integer; defaults to 30). Adjusting this threshold is especially useful to speed up scheduling for a resource with a high number of units.    [in] maxActivityDurationFactor  Specifies the default maximum planned duration for an activity as    MaxActivityDuration = maxActivityDurationFactor \* ActivityDuration    (float; must be greater than or equal to 1; defaults to 2). Adjusting this factor is especially useful in limiting the scheduler's ability to extend the maximum planned duration of an activity. The maximum planned duration of the activities aren't monitored.    [in] searchingIntervalFactor  Specifies the default factor for the incremental time interval where the scheduler searches a solution for a task as    SearchingInterval = SearchingIntervalFactor \* DurationOfShortestActivity    (float; must be greater than or equal to 1; defaults to 6). Increasing this factor may speed up scheduling if the tasks contain long activities. |
| GetSchedulerSettings2(  logActivityDurations,  estimateActivityDurations) | The GetSchedulerSettings2 function retrieves the current Scheduler activity logging settings. Parameters [out] logActivityDurations  Indicates whether to log the activity durations at runtime (integer; 0 = don't log, 1 = log; defaults to 1 = log). Logging activity durations is useful to statistically improve the time estimate of the activity durations.    [out] estimateActivityDurations  Indicates whether to statistically improve the time estimate of the activity durations at runtime (integer; 0 = don't improve time estimate, 1 = improve time estimate; defaults to 1 = improve time estimate). Remarks Activity logging will always be disabled if simulation is switched on. |
| SetSchedulerSettings2(  logActivityDurations,  estimateActivityDurations) | The SetSchedulerSettings function sets the current Scheduler activity logging settings. Parameters [in] logActivityDurations  Indicates whether to log the activity durations at runtime (integer; 0 = don't log, 1 = log; defaults to 1 = log). Logging activity durations is useful to statistically improve the time estimate of the activity durations.    [in] estimateActivityDurations  Indicates whether to statistically improve the time estimate of the activity durations at runtime (integer; 0 = don't improve time estimate, 1 = improve time estimate; defaults to 1 = improve time estimate). Remarks Activity logging will always be disabled if simulation is switched on. |
| GetRunState() | The GetRunState function returns the current state for the run execution. Possible values are     | State | Description | | 1 | Scheduling, the workflow has not yet been started. | | 2 | Executing, the workflow / method is being executed. | |
| SetTaskDescription(  taskId,  description) | The SetTaskDescription function sets the description of the specified task (displayed in views). Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data).    [in] description  The description (string). Return Non-zero if the function succeeds; otherwise zero (0). |
| SetCurrentActivityDescription(  description) | The SetCurrentActivityDescription function sets the description of the current activity of the calling task (displayed in views). Parameters [in] description  The description (string). Return Non-zero if the function succeeds; otherwise zero (0). |
| GetEstimatedActivityDuration(  activityGUID,  statisticIndex) | The GetEstimatedActivityDuration function returns the statistical time estimate for the duration of an activity. Parameters [in] activityGUID  The "globally" unique identifier (GUID) that identifies the activity in the log data (go to [Activity Relevant Data](#activity-relevant-data) for more information).    [in] statisticIndex  Specifies the index of the statistic to use to estimate the activity duration from the statistical data. Supported statistics are:     | Index | Statistic | | -1 | Use arithmetic mean to estimate activity duration. | | -2 | Use min to estimate activity duration. | | -3 | Use max to estimate activity duration. | | N | Use moving average over the last N (> 0) measured activity durations to estimate activity duration. |  Return The statistical time estimate for the duration of the activity if the function succeeds (integer; in seconds), otherwise -1 (i.e., there are no data available or the specified activity was not found). Remarks Statistical data must have been recorded prior to use this function. Use function [SetSchedulerSettings2( )](#setschedulersettings2) to enable activity duration logging. |
| ResetActivityDurationLog(  activityGUID,  recordsAffected) | The ResetActivityDurationLog function resets the log data for a specific activity or for all activities respectively. Parameters [in] activityGUID  The "globally" unique identifier (GUID) that identifies the activity in the log data (string). Supply an empty string to reset the log data for all activities.    [out] recordsAffected  A variable to retrieve the number of records that the operation affected. Return Non-zero if the function succeeds; otherwise zero (0; i.e., the specified activity was not found). |
| PreActivity(  someFunctionName,  [,...]) | The PreActivity function specifies a preprocessing activity for another activity. Pre-activities are executed in parallel to the (main) activities of a task.       Parameters [in] someFunctionName  The name of the function that implements the pre-activity (string).    [in, optional], [out, optional] or [in/out, optional] [,...]  Zero or more arguments to be passed from the workflow to the function that implements the pre-activity (\* = any built-in type). Return Non-zero if the function succeeds; otherwise zero (0). Remarks  * The function that implements the pre-activity is executed in   a newly created temporary thread of control. * If an argument must be passed by a variable to function that implements the pre-activity, the variable must be declared in the global scope. * Each of the arguments are passed twice to the function that implements   the pre-activity: the first time in the [scheduling phase I](#scheduling-phases)   (planning), and the second time in [scheduling   phase III](#scheduling-phases) (controlling). * The function must not be used in connection with actions. |
| PostActivity(  someFunctionName,  [,...]) | The PostActivity function specifies a postprocessing activity for another activity. Post-activities are executed in parallel to the (main) activities of a task.       Parameters [in] someFunctionName  The name of the function that implements the post-activity (string).    [in, optional], [out, optional] or [in/out, optional] [,...]  Zero or more arguments to be passed from the workflow to the function that implements the post-activity (\* = any built-in type). Return Non-zero if the function succeeds; otherwise zero (0). Remarks  * The function that implements the post-activity is executed in a newly created temporary thread of control. * If an argument must be passed by a variable to function that implements the post-activity, the variable must be declared in the global scope. * Each of the arguments are passed twice to the function that implements the post-activity:   the first time in the [scheduling phase I](#scheduling-phases) (planning), and   the second time in [scheduling phase III](#scheduling-phases) (controlling). * The function must not be used in connection with actions. |

---

## Errors

### Scheduling Errors

A scheduling error is an error, that occurs, when an HSL program is scheduled. Scheduling errors are collected during the scheduling and reported in a summary. An HSL program, that contains scheduling errors can not be executed. The characters %s represent parameters, which are replaced by names of variables, by a single character or by a character string.

#### Overview scheduling errors

| Error code | Description |
| --- | --- |
| 2000 | no scheduler |
| 2001 | unable to register method %s |
| 2002 | the variable '%s' must be declared at global scope |
| 2003 | the scheduler prompt has already been set |
| 2004 | argument %s must be a constant number |
| 2005 | argument %s must be a constant string |
| 2006 | activities and actions must not be mixed |
| 2007 | method must not contain actions |

### Runtime Errors

| Error Name | Description | Example |
| --- | --- | --- |
| Action mismatch | The executor detected at the specified line an action mismatch, i.e., either an action has been scheduled but not executed or an action that has not been scheduled is tried to execute. | ```csharp if (0 == 1) {     actionblock(...)     {         // ...     } } actionblock(...)                 // error 0xa2230050 : action mismatch {     // ... } ``` |
| Activity mismatch | The executor detected at the specified line an activity mismatch (i.e., either an activity has been scheduled but not executed or an activity that has not been scheduled is trying to execute). | ```csharp scheduleronly {     ativity(...)     {         // ...     } } ativity(...) {     // ... } ``` |
| Dependencies not mutable | The dependencies of a scheduled task are immutable and cannot be changed. | ```csharp executoronly {     schedule     {         ActivateDelay( 0, hslSchedulingStart, methodHandle1, "Task 1", taskHandle1);         ActivateDelay( 0, hslSchedulingStart, methodHandle2, "Task 2", taskHandle2);     }      //...      schedule     {         ActivateDelay( 0, taskHandle1, taskHandle2, "Task 2", taskHandle2);         // error 0xa123004a : the dependencies of a scheduled task are immutable and cannot be changed     } } ``` |
| Invalid method or task id | The scheduler/executor detected at the specified line an invalid method or task identifier. | ```csharp workflow W() {     variable methodHandle(0);     variable taskHandle(0);     ActivateDelay(0, hslSchedulingStart, methodHandle, "Task 1", taskHandle);     // error 0xa2230043 : the method or task identifier is invalid } ``` |
| Must not contain actions | The scheduler detected at the specified line an action that cannot be assigned to a method (e.g., an action defined in the workflow). | ```csharp workflow W() {     //...      actionblock (10, hslRed, "Action 1")     {         //...     }     // error 0xa2230051 : workflow must not contain actions } ``` |
| Must not contain activities | The scheduler detected at the specified line an activity that cannot be assigned to a task (e.g., an activity defined in the workflow). | ```csharp workflow W() {     //...      activity (10, requiredResources, requiredCounts, dedicatedUnits, hslRed, "Activity 1")     {         //...     }     // error 0xa1230048 : workflow must not contain activities } ``` |
| No method | The method definition file supplied to the [RegisterMethod()](#registermethod) function does not contain a method entry point. | ```csharp workflow W() {     variable methodHandle(0);     variable taskHandle(0);      RegisterMethod("HSLMthLib.hsl", "Method 1", methodHandle);     ActivateDelay(0, hslSchedulingStart, methodHandle, "Task 1", taskHandle);     // error 0xa2230045 : no method found in method definition file     // C:\Program Files\Hamilton\Library\HSLMthLib.hsl' } ``` |
| Pre post activity mismatch | The executor detected at the specified line a pre post activity mismatch. |  |
| Resource out of units | The resource ran out of units during scheduling. Reduce the number of required units of the affected resource. | ```csharp global resource myResource(1, hslRed, "My resource");  method M() {     resource requiredResources[];     variable requiredCounts[];     variable dedicatedUnits[];      //...      dedicatedUnits.SetSize(0);     requiredResources.SetSize(2); requiredCounts.SetSize(2);     requiredResources.SetAt(0, myResource); requiredCounts.SetAt(0, 1);     requiredResources.SetAt(1, myResource); requiredCounts.SetAt(1, 1);     activity (60, requiredResources, requiredCounts, dedicatedUnits, hslRed, "My activity")     {     }     // error 0xa1230047: resource out of units } ``` |
| Task cancelled | The specified task has been cancelled by the scheduler / executor. | ```csharp method M() {     //...      activity (10, requiredResources, requiredCounts, dedicatedUnits, hslRed, "Activity 1")     {         //...         CancelTask(GetCurrentTaskId()); // error 0xa2230040 : task 'Task 1' has been cancelled     } } ``` |
| Task graph contains cycle | The scheduler detected a directed cycle in the task graph. ![](../image/TaskGraphContainsCycle.bmp) | ```csharp workflow W() {     variable methodHandle(0);     variable taskHandle1(0);     variable taskHandle2(0);     variable taskHandle3(0);      //...     ActivateDelay(0, hslSchedulingStart, methodHandle, "Task 1", taskHandle1);     ActivateDelay(10, taskHandle1, methodHandle, "Task 2", taskHandle2);     ActivateDelay(10, taskHandle2, methodHandle, "Task 3", taskHandle3);     ActivateDelay(10, taskHandle3, taskHandle1, "Task 1", taskHandle1); } ``` |
| Unable to register method | The scheduler / executor failed at the specified line to register the given method. |  |

---

## Timer Best Practices

When developing methods that include timer-driven waits, use development-safe settings to reduce operator error and test time.

- Avoid enabling stoppable timer options during development unless explicitly required for a test case.
- In development or simulation, use very short timer values (for example 1 second) to validate logic quickly.
- Assign timer durations conditionally using variables so development/simulation and production timing can share the same method structure.
- Validate both timer set and timer wait behavior under simulation before full runtime testing.
- If simulation scaling is used, coordinate with [GetTimeScaleFactor() / SetTimeScaleFactor()](6. Functions#built-in-library-functions) and simulation mode checks.

# 12. Saving and Exporting

This page describes best practices for saving and exporting methods. In general, version control and backups are the highest-priority controls.

## Saving

### Folder Structure

Save methods, custom libraries, and labware in their respective Hamilton directory folders. Group project-specific files in project subfolders. Keep simulation assets and archived drafts in clearly labeled subfolders.

### File Naming

All method names should include a version suffix in the format `MethodName_v1.1`.

- The first number is the major revision (for significant release-level changes).
- The second number is the minor revision (for development and incremental edits).

Use generic, shareable naming that describes the application instead of company-specific names. When creating a new version, move older versions to an archive folder.

For new labware definitions, follow default labware naming style (manufacturer prefix + concise descriptor). Put detailed metadata (for example part number) in the description field.

For larger projects, use a git repository for collaboration and version control where feasible.

### Footer Metadata Behavior on Save

When an HSL-type file is saved through Hamilton tools, the metadata footer (author/time/checksum/length/valid) is updated on the last line.

- User-edited/saved files are typically written with `valid=0`.
- `valid=1` is associated with Hamilton-validated protected content.
- Manual edits in external text editors can desynchronize footer metadata and checksum.

The VS Code extension automatically regenerates the checksum on every save using the Hamilton `HxSecurityCom` COM object, keeping the footer in sync with the file content.

### Block Markers and Method Files

Method files (`.hsl` files created by the Hamilton Method Editor) contain **block markers** — structured comments that map GUI compound steps to generated HSL code. These markers are critical for the Method Editor to open and display a method correctly.

When saving a method file in VS Code, the extension automatically:
1. **Renumbers block marker rows** sequentially (1, 2, 3, ...)
2. **Rebuilds the companion `.med` file** from the corrected `.hsl` content

This correction only applies to method files that already contain block markers — library files are never modified. For the complete block marker specification including CLSID registry, GUID format, `.med` file format, and the CRC-32 algorithm, see the [[Hamilton HSL Block Marker Specification & SDK]] wiki page.

### Installation Folder

Maintain all files required to recreate the system setup in the default Hamilton installation directory under a subfolder named `Hamilton Software and Manuals`.

- Store installers for main software, libraries, and drivers.
- Store electronic manual copies.
- Periodically export method files to this folder during development.
- Add a desktop shortcut to this folder for faster recovery/migration workflows.

## Exporting

Export methods as `*.pkg` and include original Hamilton files during export. Include required dependencies and file paths so imports run correctly on target systems.

![Page 26 Image](image/venus_best_practices_p026_img001.png)

Export to local drives first, then copy to shared/network drives. Direct export to network shares can corrupt files. Keep backups of files that may not export reliably (for example some liquid classes) in their native editors.

---

### Community Notes — Version Control and Git

**Using Git with Hamilton Methods:** Git can be used for version control of Hamilton methods and libraries. Key practices:
- **Always close** all Hamilton editors (Method Editor, Deck Layout Editor, System Configuration Editor) before committing. Open editors can lock files or write partial changes.
- **Never merge binary files** (`.lay`, `.med`, `.stp`, `.res`, `.dck`) — these are binary and cannot be meaningfully diffed or merged. Treat them as "replace only" in version control. Note: the VS Code extension automatically rebuilds `.med` files from `.hsl` content on save, so the `.hsl` source file is the authoritative source for method logic.
- **HSL source files** (`.hsl`, `.hs_`, `.hsi`, `.sub`) are plain text and can be diffed and merged normally.
- **`HxCfgFilConverter.exe`** (included with Venus) can convert binary `.med` files and deck layout files to ASCII representation for inspection/diffing, though the ASCII output is not meant to be hand-edited. The converter is located at `C:\Program Files (x86)\Hamilton\Bin\HxCfgFilConverter.exe` — use `/t` for binary-to-text and `/b` for text-to-binary conversion (in-place). See [[Hamilton HSL Block Marker Specification & SDK]] for the full `.med` text format specification.
- Git works well for maintaining a linear main branch. Branching and merging are possible for HSL source files but problematic for binary files.
- *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

### Community Notes — HxRun Command-Line Execution

**`HxRun.exe`** is the Venus command-line method executor. Key flags:
- `-t` — terminate after method run completes
- `-r` — run the method immediately without manual start
- Custom method parameters **cannot** be passed via command-line arguments. Workaround: write parameters to a file and read them at runtime.
- The **Vector Unit Test Framework** can be used to test individual sub-methods in isolation. *(Source: [Passing Parameters to HxRun.exe](https://labautomation.io/t/passing-parameters-to-hxrun-exe/349))*

### Community Notes — Custom Library Icons

**To assign a custom icon to a library or sub-method in VENUS:** Name an `.ico` or `.bmp` file with the same base name as the method/library file and place it in the same directory. Use a 25x25 pixel BMP for best results. VENUS will automatically pick it up as the icon in the editor. *(Source: [Venus Questions](https://labautomation.io/t/venus-questions/314))*

