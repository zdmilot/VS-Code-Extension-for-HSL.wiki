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
| **Automation Types** | COM/OLE interoperability | VT_* types (VT_BSTR, VT_DISPATCH, etc.) that define how HSL maps to external COM objects. See [Automation Types](Data Element Functions#automation-types) for the full mapping table |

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
| `sequence` | A collection of labware positions used for pipetting operations. Has special [element functions](Data Element Functions) for iteration. |
| `string` | A sequence of characters enclosed in double quotes. Supports [element functions](Data Element Functions). |
| `device` | Represents an instrument (e.g., ML_STAR) and its deck layout. Provides access to sequences and instrument commands. |
| `dialog` | Used for creating input/output dialog boxes to interact with users. |
| `object` | An automation object (COM object) for interacting with external applications and libraries. |
| `timer` | Used to create time delays and schedule events. |
| `event` | Used for thread synchronization between parallel tasks. |
| `file` | Used for reading/writing files (text, CSV, Excel, databases) and serial communications. |
| `resource` | Represents a schedulable resource (e.g., an instrument) in the Scheduler. Has [element functions](Data Element Functions) for enabling/disabling units and querying availability. See [[Scheduler]] for details. |
| `error` | Represents runtime error information. |

---

## Objects

In HSL, objects are collections of [data elements](Data Element Functions#data-elements) and [element functions](Data Element Functions). An element function is a function that is a member of an object (e.g., `device.GetSequence("SomeSequence")`), and a data element is a value that is a member of an object (e.g., `device.SomeSequence`).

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
| `device` | **No** — cannot create device arrays |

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

---

## Type Conversion

Since HSL is loosely-typed, `variable` objects have no fixed type—their type matches their current value. Use these functions to convert between types:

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

---

## String Data Type

Strings are delineated by double quotation marks. A string is an object with special [element functions](Data Element Functions).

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

For more information on comparisons, see [[Controlling Program Flow|Controlling Program Flow]].

---

## Common Pitfalls

- Always initialize variables before reading them (uninitialized variables are undefined).
- Use `0.5`, not `.5`, for floating-point literals.
- Arrays are passed by reference, so function changes affect the caller.
- Avoid returning arrays that contain references to local objects created with `AddAsLast()`.
- Do not reuse reserved keywords or predefined constants as variable names.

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
| `hslInfinite` | (predefined) | Infinite time-out value |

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

## Reserved Keywords

The following words are reserved in HSL and cannot be used as variable names. They can only be used with their pre-defined meaning.

### Control Flow Keywords

| Keyword | Description |
|---------|-------------|
| `if` | Conditional statement |
| `else` | Alternative branch of conditional |
| `for` | Loop with counter |
| `while` | Loop with condition |
| `loop` | Infinite loop (use with `break`) |
| `break` | Exit from loop |
| `next` | Skip to next loop iteration |
| `return` | Return from function |
| `goto` | Jump to label |
| `abort` | Abort execution |
| `resume` | Resume execution after error |
| `pause` | Pause execution |
| `onerror` | Error handling block |
| `lock` | Acquire mutex lock |
| `unlock` | Release mutex lock |

### Data Type Keywords

| Keyword | Description |
|---------|-------------|
| `variable` | Loosely-typed variable |
| `string` | Character string |
| `sequence` | Collection of labware positions |
| `device` | Instrument and deck layout |
| `dialog` | User input/output dialogs |
| `object` | COM/automation object |
| `timer` | Time delay and scheduling |
| `event` | Thread synchronization |
| `file` | File I/O and serial communications |
| `error` | Runtime error information |
| `void` | No return value (functions) |

### Storage Types

| Keyword | Description |
|---------|-------------|
| `char` | Signed 8-bit character |
| `short` | Signed 16-bit integer |
| `long` | Signed 32-bit integer |
| `float` | Floating-point number |
| `uchar` | Unsigned 8-bit character |
| `ushort` | Unsigned 16-bit integer |
| `ulong` | Unsigned 32-bit integer |

### Storage Modifiers

| Keyword | Description |
|---------|-------------|
| `const` | Constant value (cannot be modified) |
| `static` | Retains value between function calls |
| `private` | Private to current file/namespace |
| `global` | Global scope |
| `synchronized` | Thread-safe access |

### Declaration Keywords

| Keyword | Description |
|---------|-------------|
| `function` | Define a function |
| `method` | Define a method (entry point) |
| `namespace` | Define a namespace scope |
| `struct` | Define a data structure |

### Preprocessor Directives

| Keyword | Usage | Description |
|---------|-------|-------------|
| `include` | `#include "file.hsl"` | Include another file |
| `define` | `#define NAME value` | Define a constant |
| `ifdef` | `#ifdef NAME` | Compile if defined |
| `ifndef` | `#ifndef NAME` | Compile if not defined |
| `endif` | `#endif` | End conditional compilation |
| `pragma` | `#pragma once` | Parser directive |
| `once` | `#pragma once` | Include file only once |

See [Control Directives](Syntax#control-directives) for detailed usage.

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

See [[Scheduler|Scheduler]] documentation for details.

### Other Keywords

| Keyword | Description |
|---------|-------------|
| `debug` | Control debug output level (obsolete) |
| `echo` | Control output listing (obsolete) |
| `__filename__` | Built-in macro for current filename |

### Complete Keyword Reference

All reserved keywords in alphabetical order:

```
abort          actionblock    activity       break          char
const          debug          define         device         dialog
echo           else           endif          error          event
executoronly   file           float          for            function
global         goto           if             ifdef          ifndef
include        lock           long           loop           method
namespace      next           object         oncancelaction oncanceltask
onerror        once           pause          pragma         private
reschedule     resource       resume         return         schedule
scheduleronly  schedulerprompt sequence      short          static
string         struct         synchronized   timer          unlock
variable       void           while          workflow       __filename__
```