# Using Conditional Compilation

Use conditional directives to include or exclude blocks of code from a source file, based on the definition of a single identifier. Conditional directives are useful in several aspects of development, such as:

Selectively including or excluding a source file.

Placing a unique include guard around the contents of an included file.

The following example demonstrates the use of conditional directives:

File MyMethod.hsl:

```csharp
#ifndef __utils_hsl__ // redundant include guard, avoid reopening an reprocessing
#include "utils.hsl"   //incule file line by line in its entirety searching for
#endif                     // the trailing #endif
```

```csharp
method MyMethod()
{
    //...
}
```

File Utils.hsl:

```csharp
#ifndef __utils_hsl__   /* include guard */
#define __utils_hsl__ 1
```

```csharp
function f()
{
    //...
}
//...
#endif
```