# Syntax

This page covers practical HSL syntax: program structure, variable placement rules, comments, special characters, and statement types. For data types and their modifiers, see [[Data Types|Essentials/Data Types]]. For function definitions, see [[Functions|Essentials/Functions]].

---

## HSL Language Overview

HSL (Hamilton Standard Language) is a statically-typed, procedural language designed for laboratory automation. Key characteristics:

| Feature | Description |
|---------|-------------|
| **File extension** | `.hsl` (methods) and `.hs_` (libraries) |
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

The `<<` operator parses and executes an HSL file at runtime (unlike `#include` which is compile-time):

```csharp
method Main()
{
    << "c:\\vector\\methods\\utils.hsl";
    f1();  // Function from utils.hsl now available
}
```
