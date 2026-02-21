# Statements

The following statements exist: the simple, the compound, the jump, the control statement, and the error handler. Statements are executed sequentially.

```csharp
statement :
    simple_statement ';'
    compound_statement
    flow_control_statement ';'
    control_statement ';'
    error_handler
```

### Simple Statement

A simple statement is an assignment or the calculation of an expression.

```csharp
simple_statement :
    assignment_expression
    sequence_expression
    string_expression
    device_expression
    resource_expression
    dialog_expression
    object_expression
    array_expression
    timer_expression
    event_expression
    file_expression
    expression
```

Assignment:

As assignment statement, only the simple assignment operator = is supported.

```csharp
assignment_expression :
    id '=' simple_statement
    dmemid '=' simple_statement
```

The left operand must always be an l-value. It must not be a vector, not a structure and not a function. Either both operands must be of the integer or floating point types or both operands are string types. The type of the result of the assignment is that of the left operand and the value is that, which is after the assignment in the left operand.

Examples:

```csharp
v1 = 1
v2 = v1
v3 = v1 == v2
v4 = Sin(v1 + v2)
arr[v1] = (v1 + v2)^2
point.x = point.y = v1
```

String expressions:

As string expressions, only the [[simple assignment|Reference/Element Functions#OperatorAssignStr]] and the [[concatenation|Reference/Element Functions#Operator+]] are supported.

```csharp
string_expression :
    stringid '=' string_expression
    stringid '=' function_reference '+' string_expression
    stringid '=' cstring '+' string_expression
    stringid '=' id '+' string_expression
    stringid '=' function_reference
    stringid '=' cstring
    stringid '=' id
    stringid '+' string_expression
    stringid '+' function_reference
    stringid '+' cstring
    stringid '+' id
    stringid
```

Both operands of the operators = and + must always be of string types. The type of the result of the assignment and the concatenation is that of the left operand and the value is that, which is after the assignment or the concatenation in the left operand.

Sequence expressions:

As sequence expressions, the [[simple assignment|Reference/Element Functions#OperatorAssignSeq]], the [[increment|Reference/Element Functions#Operator++]] and the [[decrement|Reference/Element Functions#Operator--]] operator are supported.

```csharp
sequence_expression :
    sequenceid '=' sequence_expression
    sequenceid '=' function_reference
    sequenceid '++'
    sequenceid '--'
    sequenceid
```

Both operands of the assignment operator must always be of the `sequence` type. The type of the result of the assignment is that of the left operand and the value is that, which is after the assignment in the left operand.

The operand of the ++ operator must always be of the type `sequence`. The ++ operator increments the current position of the calling object by (used - current + 1) positions in iteration order (go to [[element functions|Reference/Element Functions]] for more information).

The operand of the -- operator must always be of the type `sequence`. The -- operator decrements the current position of the calling object by (used - current + 1) positions in iteration order (go to [[element functions|Reference/Element Functions]] for more information).

Device expressions:

As device expressions, only [[names|Reference/Names]] are supported.

```csharp
device_expression :
    deviceid
```

Resource expressions:

As resource expressions, only [[names|Reference/Names]] are supported.

```csharp
resource_expression :
    resourceid
```

Dialog expressions:

As dialog expressions, only [[names|Reference/Names]] are supported.

```csharp
dialog_expression :
    dialogid
```

Object expressions:

HSL supports the following object expressions:

```csharp
object_expression :
    objectid '=' object_expression
    objectid '=' function_reference
    objectid
    objectid '.' id '=' expression
    objectid '.' id '=' object_expression
```

Array expressions:

As dynamic array expressions, the simple [[assignment operator =|Reference/Element Functions#OperatorAssignArr]] and the [subscription operator [ ]](Element_functions.htm#Array subscript) are supported.

```csharp
array_expression :
    arrayid '=' arrayid
    arrayid '=' function_reference
    arrayid '[' expression ']' '=' simple_statement
    arrayid '[' expression ']'
    arrayid
```

Both operands of the assignment operator must always be of the type of a dynamic array. The type of the result of the assignment is that of the left operand and the value is that, which is after the assignment in the left operand.

An indexed reference to an element of a dynamic array is an expression followed by an expression in square brackets. The first expression must be a dynamic array and the second expression must have an integer type. A reference to an element of a dynamic array is an l-value.

Timer expressions:

As timer expressions, only [[names|Reference/Names]] are supported.

```csharp
timer_expression :
    timerid '=' timer_expression
    timerid
```

Event expressions:

As event expressions, only [[names|Reference/Names]] are supported.

```csharp
event_expression :
    eventid '=' event_expression
    eventid
```

File expressions:

As file expressions, only [[names|Reference/Names]] are supported.

```csharp
file_expression :
    fileid
```

Variable expressions:

Go to [[expressions|Reference/Expressions]]
for more information.

### Compound Statement

A compound statement is either a selection, an iteration or a block statement.

```csharp
compound_statement:
    if_statement
    iteration_statement
    block
```

Selection statement:

Selection statements select one of several continuation possibilities in the program.

```csharp
if_statement :
    if '(' expression ')' statement
    if '(' expression ')' statement else statement
```

The expression `expression` must be of the integer or floating point type. The expression `expression` is evaluated. If it is not equal to 0, the first sub-expression is executed. In production with `else`the second sub-expression is executed if the expression evaluates to 0. The `else`ambiguity in nested `if`statements is resolved, by assigning the `else`to the last `else`-loose `if`.

Example:

```csharp
if (v2 != 0)
    v3 = v1 / v2;
else
    Trace("Division by zero !");
```

Iteration statement:

Iteration statements specify loops. Loops can be nested or chained.

Two types of loops are distinguished:

* conditional loops (while and for)
* loops with counter (loop)

```csharp
iteration_statement :
    while '(' expression ')' statement
    loop '(' expression ')' statement
    for '('opt_init_expression ';' opt_expression ';' opt_for_expression ')' statement

opt_init_expression :
    assignment_expression

opt_expression :
    expression

opt_for_expression :
    assignment_expression
```

In the while loop, the sub-statement `statement` is repeatedly executed until the value of the expression `expression` is 0. The expression must be of the integer or a floating point type. The while loop is executed as follows:

1. The expression `expression` is calculated.

2. If `expression` is initially false (0), the sub-statement `statement` is never executed and the control flow goes from the while loop to the next statement in the program. If `expression` is true (not 0), the sub-statement `statement` is executed before the program is continued with step 1.

In the loop statement, the sub-statement `statement` is executed N times, whereby N is the initial value of the expression `expression`. The expression `expression` must be of the integer type. The loop statement is executed as follows:

1. An (anonymous) loop counter is initialized to zero (0).

2. The expression `expression` is calculated and assigned to an (anonymous) loop limiter.

3. The expression `loop counter < loop limiter` is calculated.

4. If the expression calculated in step 3 is initially false (zero), the sub-statement `statement` is never executed and the control flow goes from the loop statement to the next statement in the program. If the expression calculated in step 3 is true (not zero), first the sub-statement `statement` is executed, then the loop counter is incremented and finally the program is continued with step 3.

In the for loop, the sub-statement `statement` is repeated executed, until the value of the expression `opt_expression is` 0 (if available). The expression `opt_expression` must be of the integer or the floating point type. The for loop is executed as follows:

1. The expression `opt_init_expression` is calculated (if available).

2. The expression `opt_expression` is calculated (if available). If the expression `opt_expression` is missing, then its value is considered as true (not zero).

3. If the expression `opt_expression` is initially false (zero), the sub-statement `statement` is never executed and the control flow goes from the for loop to the next statement in the program. If the expression `opt_expression` is true (not zero), first the sub-statement `statement is` executed, then the expression `opt_for_expression` is calculated and finally the program is continued with step 2.

An iteration statement is also terminated if the sub-statement `statement` contains one of the jump statements `break`, `return` or `abort`.

Examples:

```csharp
#define MAX 12

variable v;
v = 0;
while (v < MAX)
{
...
v++;
}

while (1)  /* forever */
{
...
}

loop (12)
{
...
}

for (v = 0; v < MAX; v++)
{
...
}

for ( ; ; )  /* forever */
{
...
}
```

Block Statement:

Blocks serve to combine several statements into a statement. The body of a function is a block.

```csharp
block :
    '{' opt_control_line opt_locals opt_statement_list '}'

opt_control_line :
    opt_control_line control_line

opt_locals :
    locals

locals :
    locals type variable_list ';'
    locals declaration ';'
    locals control_line
    type variable_list ';'
    declaration ';'

declaration:
    structure
    array
    function_declaration

variable_list :
    variable_list ',' typeid opt_initializer
    typeid opt_initializer

opt_statement_list :
    statements

statements :
    statements statement
    statements control_line
    statement
```

Example:

```csharp
{
    variable v;
    v = 1;
    //...
}
```

### Jump Statement

Jump statements result in non-conditional program execution.

```csharp
flow_control_statement :
    break
    return
    return '(' simple_statement ')'
    abort
    pause
    onerror goto id
    onerror goto '0'
    onerror resume next
    resume next
    lock
    unlock
```

Break Statement:

A breakstatement may only be within an iteration statement. The program is continued with the statement, which follows directly after the abandoned statement, if one is available.

Example:

```csharp
#define MAX 12

variable v;
v = 0;
while (1)
{
    //...
    if (MAX <= v)
        break;
    v = v + 1;
}
```

Return Statement:

The return statement consists of the symbol `return`, which possibly follows an expression in parentheses. It signals that the execution of a function is terminated. The expression specifies the value returned by a function. A function returns with a return statement to the calling context. The normal termination of a function is equivalent to a return statement.

Abort Statement:

Terminates the program abnormally, by controlled aborting the execution.

Pause Statement:

Suspends the program execution at the next position where the [lock](Statements.htm#Lock unlock statement) and [unlock](Statements.htm#Lock unlock statement) statements match exactly.

Onerror Statement:

The `onerror` statement syntax can have any of the following forms:

| Statement | Description |
| --- | --- |
| ``` onerror goto id ``` | Enables the error handler that starts at the specified label. If a runtime error occurs, the control branches to the label, activating the error handler. The specified label must be in the same function or method as the `onerror` statement; otherwise, a syntax error occurs. |
| ``` onerror resume next ``` | Specifies that when a runtime error occurs, the control goes to the statement immediately following the statement where the error occurred where execution continues. The `err` object's properties are reset to zero or zero-length strings ("") after an `onerror resume next` statement. Use the `err.Clear()` function to explicitly reset `err`. |
| ``` onerror goto 0 ``` | Disables any enabled error handler in the current function or method. |

Resume Statement:

The `resume next` statement syntax has the following form:

| Statement | Description |
| --- | --- |
| ``` resume next ``` | Resumes execution after an error handler is finished.  If the error occurred in the same function as the error handler, execution resumes with the statement immediately following the statement that caused the error. If the error occurred in a called function, execution resumes with the statement immediately following the statement that last called from the function containing the error-handler (or `onerror resume next` statement). |

Lock and Unlock Statement:

`lock` and `unlock` are control-of-flow language keywords that enclose a series of HSL statements so that a group of HSL statements can be executed without interruption. `lock` ... `unlock` blocks can be nested.

Example:

```csharp
lock;
onerror goto Unexpected;
ML_STAR.Aspirate();
ML_STAR.Dispense();
onerror goto 0;
unlock;
//...

Unexpected:
{
    unlock;
    //...
}
```

### Control Statement

A control statement of the form

```csharp
control_statement :
    '<<' cstring
    '<<' stringid
```

activates the parser at runtime. The current input stream of the parser as well as the current interpreter data are stacked. The file with the name `cstring` becomes the new input stream of the parser. The character eof causes the parser to close the file with the name `cstring` and to continue the translation with the preceding input stream. The file name specified in `cstring` can be relative or absolute. The specified file is searched in the following directories in the following sequence:

1) in the current directory.

2) in the directory that is listed under the registry key Methods.

3) in the directory that is listed under the registry key Library.

4) in the directories that are listed in the PATH environment variable.

In contrast to the control directive `#include cstring,` the control statement `<< cstring` starts a new translation at run-time. Control statements can be nested.

Example:

```csharp
method Main()
{
    Trace("+Main()");
    //...
    << "c:\\vector\\methods\\utils.hsl";
    //...
    f1();
    Trace("-Main()");
}
```

File: `utils.hsl`

```csharp
function f1()
{
    Trace("+f1()");
    //...
    Trace("-f1()");
}
```

### Error Handler

To transfer program control on a runtime error directly to a given error handler, the error handler must be labeled. The appearance of an identifier label in the source program declares an error handler. Only an `onerror goto` statement can transfer control to an error handler.

```csharp
error_handler :
    id ':' block
```

Example:

```csharp
method Main()
{
    variable v;
    onerror goto UnhandledError;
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