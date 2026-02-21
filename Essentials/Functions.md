# Functions
## What Is a Function?

HSL functions perform actions. They can also return results. Sometimes these are the results of calculations or comparisons.

Functions combine several operations under one name and enable the streamlining of the written code. It is possible to write a set of statements, name it, and then execute the entire set at any time, just by calling it and passing to it the information it needs.

Information is passed to a function by enclosing the information in parentheses after the functions name. Pieces of information that are being passed to a function are called arguments or parameters. Some functions do not take any arguments at all; some functions take one argument; some take several. There are even functions for which the number of arguments depends on how the function is used.

HSL supports two kinds of functions: those that are built into the language, and those created by the programmer.

## Special Built-in Functions

The HSL language includes several built-in functions. Some of them enable the handling of expressions and special characters, and convert strings to numeric values. For example, IStr() and FStr() are used to convert numbers to strings.

Consult the [[library functions|Reference/Built-In Library Functions]] and [[element functions|Reference/Built-In Element Functions]] for more information about these and other built-in functions.

## Creating Own Functions

Programmers can create their own functions and use them wherever needed. A function definition consists of a function header and a block of HSL statements.

The `TrimLeadingZeros` function in the following example takes as its argument a barcode string, and trims leading zero characters from the string before returning with the number representation of the barcode.

```csharp
function TrimLeadingZeros    // Function keyword followed by function name
(string barcode)             // Formal arguments
{
    variable index, length;  // Variable declarations
    string null;
    null = "0";             // HSL statements
    length = barcode.GetLength();
    for (index = 0; index < length; index++)
        if (null.Compare(barcode.Mid(index, 1)) != 0)
            break;
    return(IVal(barcode.Mid(index,length)));
}                            // Function body
```

---

## Returning a Value

Use the `return` statement to stop the execution of a function and return an optional value to the calling context.

### Return Value Types

| Type | By Value | By Reference |
|------|----------|--------------|
| `variable` | Yes | No |
| `sequence` | Yes | No |
| `string` | Yes | No |
| `device` | No | No |
| `dialog` | No | No |
| `object` | No | No |
| `timer` | No | No |
| `event` | No | No |
| `file` | No | No |
| `type id[]` (arrays) | Yes | No |

**Scalar return values:** `variable`, `string`, or `sequence`

**Aggregate return values:** `variable[]`, `string[]`, `sequence[]`, `dialog[]`, `object[]`, `timer[]`, `event[]`, or `file[]`

### Example

```csharp
function AddSequence(
    variable index,      // index of source sequence
    string seqBaseName,  // base name of source sequence
    sequence targetSeq)  // target sequence (copy)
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

# Definition of Functions

A function definition consists of a function header and a block, the function body. The header specifies the function name and the formal parameters. The function body contains declarations and statements. All objects defined within the function body exist locally to the function. The values of local objects are undefined at the entry to the function. Function definitions cannot be nested. In a function also the global objects are well-known and accessible beside the formal parameters and the local objects.

### Declarators

The `static` declarator controls the export of named objects and functions from the analysis of HSL source files. When declaring an object or function at global scope, the `static` keyword specifies that its name is not exported by the Analyzer.

The `private` declarator controls the export of named objects and functions from the analysis of HSL source files. When declaring an object or function at global scope, the `private` keyword specifies that its name is not exported by the Analyzer if the declaration is not located in the HSL source file supplied to the Analyzer.

The `const` keyword can be used to specify that an object or variable can't be modified.

Use the `global` keyword if a named object should be shared with the entire system, particularly to share a named object among processes in a method or among [[Tasks|Essentials/Scheduler#definition-and-acronyms]] in a [[Workflow|Essentials/Scheduler#definition-and-acronyms]]. The `global` keyword declares a named object outside of any namespace. If a named global object is declared repeatedly, for example a device as the Microlab Star, all declarations are used as aliases for one and the same instance of the object.

### Function Definition Summary

**Basic syntax:**
```csharp
[modifiers] function FunctionName(parameters) ReturnType
{
    // body
}
```

**Available modifiers:**

| Modifier | Effect |
|----------|--------|
| `synchronized` | Thread-safe execution (only one caller at a time) |
| `private` | Hidden from external files unless in the main source file |
| `static` | Hidden from external files (file-local) |
| `global` | Shared across processes/tasks in workflows |
| `const` | Object cannot be modified after initialization |

**Return types:** `variable`, `sequence`, `string`, `device`, `resource`, `dialog`, `object`, `timer`, `event`, `file`, or `void` (no return). Use `type[]` (e.g., `variable[]`) to return arrays.

### Formal Parameters

Formal parameters designate actual parameters that are not specified until the function call. The binding between formal and actual parameters is done at the call of the function. Formal parameters are locally defined to the function (scope limited to the function body).

#### Pass by Value vs Pass by Reference

When a parameter is passed **by value**, a separate copy is made that exists only inside the function. When passed **by reference** (using `&`), changes to the parameter affect the original everywhere in the program.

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

#### Example: Pass by Value

```csharp
function AddSequence(
    variable index,      // index of source sequence
    string seqBaseName,  // base name of source sequence
    sequence targetSeq)  // target sequence (copy)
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

method Main()
{
    variable index, numberOfPlates;
    sequence plates;
    numberOfPlates = InputBox("Enter number of plates:", "Get Input", "i");
    for (index = 1; index <= numberOfPlates; index++)
        plates = AddSequence(index, "Plate_", plates);
}
```

#### Example: Pass by Reference (More Efficient)

```csharp
function AddSequence(
    variable index,       // index of source sequence
    string seqBaseName,   // base name of source sequence
    sequence& targetSeq)  // target sequence (reference - note the &)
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

method Main()
{
    variable index, numberOfPlates;
    sequence plates;
    numberOfPlates = InputBox("Enter number of plates:", "Get Input", "i");
    for (index = 1; index <= numberOfPlates; index++)
        AddSequence(index, "Plate_", plates);  // No return needed
}
```

#### Parameter Syntax Summary

Parameters are declared as `type name` or `type& name` for by-reference:

```csharp
function Example(
    variable count,         // by value
    string& message,        // by reference (note the &)
    sequence targetSeq)     // by value
{
    // ...
}
```

Use `&` after the type to pass by reference, allowing the function to modify the original value.