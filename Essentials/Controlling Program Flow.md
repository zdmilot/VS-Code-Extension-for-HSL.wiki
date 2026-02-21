# Controlling Program Flow

### Why Control the Flow of Execution?

Often, a program is required to do different things under different conditions. There are several types of conditions that can be tested. All conditional tests in HSL are Boolean, so the result of any test is either true or false. Boolean or numeric type values can be freely tested.

HSL provides control structures for a range of possibilities. The simplest control structures are the conditional statements.

### Using Conditional Statements

HSL supports [[if|Essentials/Syntax#selection-ifelse]] and [[if...else|Essentials/Syntax#selection-ifelse]] conditional statements. if statements test a condition, and if the condition meets the test, some HSL code written by the programmer is executed. (In the if...else statement, different code is executed if the condition fails the test.) The simplest form of an if statement can be written entirely on one line, but multi-line if and if...else statements are much more common.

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

### Using Repetition, or Loops

There are several ways to execute a statement or block of statements repeatedly. In general, repetitive execution is called looping. It is typically controlled by a test of some variable whose value is changed each time the loop is executed. HSL supports many types of loops: [[for|Essentials/Syntax#iteration]] loops, [[while|Essentials/Syntax#iteration]] loops, and the [[loop|Essentials/Syntax#iteration]] statement.

#### Using for Loops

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

#### Using while Loops

The while loop is very similar to a for loop. The difference is that a while loop does not have a built-in counter variable or an update expression. If there are already a changing condition that is reflected in the value assigned to a variable, and if this condition is used to control repetitive execution of a statement or block of statements, use a while loop.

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

#### Using break Statements

HSL provides a statement, [[break|Essentials/Syntax#jump-statements]], which can be used to stop the execution of a loop if some condition (presumably special) is met.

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
* Events are the only objects that allow one thread mutually exclusive access to a resource (data).

### Example

Using functions as entry points to new threads:
```csharp
device swap("SystemDeckLayout.lay", "ML\_SWAP", hslTrue);

device star("SystemDeckLayout.lay", "ML\_STAR", hslTrue);

function SWAPInit()
{
    swap.Initialize("be5b5ed0\_1bf7\_11d4\_b878002035848439");
    return;
}

function STARInit()
{
    star.Initialize("ce5b5ed0\_1bf7\_11d4\_b878002035848439");
    return;
}

method Main()
{
    variable rc(0);
    variable timeout(2\*60);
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