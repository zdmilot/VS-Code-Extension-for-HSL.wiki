# Syntax

This page covers practical HSL syntax: program structure, variable placement rules, comments, special characters, and statement types. For the formal BNF grammar, see [[Grammar|Essentials/Grammar]].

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
