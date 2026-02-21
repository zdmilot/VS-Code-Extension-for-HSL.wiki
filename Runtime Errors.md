# User-Defined Runtime Error Handling
Ideally, users should define error handling to prevent runtime errors from causing method failure or unsafe execution flow.

The error handling mechanism is based on the `onerror goto` statement and a global object `err` of type `error`. The `onerror goto` statement enables or disables a user-defined error handler. If an error handler is enabled, execution continues in that handler when an error occurs. However, if no error handler is enabled, program execution is aborted when an error occurs. There are three types of the `onerror goto` statement: `onerror goto` `id`, `onerror goto` `0` and `onerror resume next`.

The `onerror` statement syntax can have any of the following forms:

| Statement | Description |
| --- | --- |
| ``` onerror goto id ``` | Enables the error handler that starts at the label specified. If a runtime error occurs, control branches to the label, activating the error handler. The specified label must be in the same function or method as the `onerror` statement; otherwise, a syntax error occurs. The statement has no effect within an error handler. |
| ``` onerror resume next ``` | Specifies that, when a runtime error occurs, the control goes to the statement immediately following the statement where the error occurred where the execution continues. The `err` objects properties are reset to zero or zero-length strings () after an `onerror resume next` statement. The `err.Clear()` function can be used to explicitly reset `err`. |
| ``` onerror goto 0 ``` | Disables any enabled error handler in the current function or method. The statement has no effect within an error handler. |
| ``` resume next ``` | Resumes execution after an error handler is finished.  If the error occurred in the same function as the error handler, the execution resumes with the statement immediately following the statement that caused the error. If the error occurred in a called function, the execution resumes with the statement immediately following the statement that last called from the function containing the error-handler (or `onerror resume next` statement). The statement has no effect outside of an error handler. |

Use the global object `err` of type `error` to transfer error information from a location in the program execution to an error handler. Objects of type `error` represent run time errors and cannot be instantiated. For each valid program exists exactly one global error object with the name `err`. Objects of type `error` have pre-defined element functions. Their names are reserved. Functions to manipulate the global object `err` of type `error` are listed in [element functions](Data Element Functions#error).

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

# Runtime Error List

| Error Name | Description | Example |
| --- | --- | --- |
| Array reference out of bound | The executor detected at the specified line an invalid index value to refer to an element of an array. | ```csharp<br>method main()<br>{<br>    variable i;<br>    long a[2];<br>    for (i = 0; i <= 2; i++)<br>        a[i] = i;    /* error 0xa1230019: array reference out of bound */<br>}<br>``` |
| Array size is not an integer | The executor detected at the specified line an error in the size of an array. | ```csharp<br>struct<br>{<br>    long a[1.5]; /* error 0xa2230026: array size not an integer */<br>} s;<br>``` |
| Automation type not supported | The executor detected at the specified line a reference of an automation function having a parameter whose automation type is not supported (go to [Automation types](Data Element Functions#automation-types) for more information). |  |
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
