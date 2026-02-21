# Understanding User-Defined Error Handling

The error handling mechanism is based on the `onerror goto` statement and a global object `err` of type `error`. The `onerror goto` statement enables or disables a user-defined error handler. If an error handler is enabled, the program execution is continued with the error handler if an error occurs. However, if no error handler is enabled, then the program execution is aborted if an error occurs. There are three types of the `onerror goto` statement: `onerror goto` `id`, `onerror goto` `0` and `onerror resume next`.

The `onerror` statement syntax can have any of the following forms:

| Statement | Description |
| ``` onerror goto id ``` | Enables the error handler that starts at the label specified. If a runtime error occurs, control branches to the label, activating the error handler. The specified label must be in the same function or method as the `onerror` statement; otherwise, a syntax error occurs. The statement has no effect within an error handler. |
| ``` onerror resume next ``` | Specifies that, when a runtime error occurs, the control goes to the statement immediately following the statement where the error occurred where the execution continues. The `err` objects properties are reset to zero or zero-length strings () after an `onerror resume next` statement. The `err.Clear()` function can be used to explicitly reset `err`. |
| ``` onerror goto 0 ``` | Disables any enabled error handler in the current function or method. The statement has no effect within an error handler. |
| ``` resume next ``` | Resumes execution after an error handler is finished.  If the error occurred in the same function as the error handler, the execution resumes with the statement immediately following the statement that caused the error. If the error occurred in a called function, the execution resumes with the statement immediately following the statement that last called from the function containing the error-handler (or `onerror resume next` statement). The statement has no effect outside of an error handler. |

Use the global object `err` of type `error` to transfer error information from a location in the program execution to an error handler. Objects of type `error` represent run time errors and cannot be instantiated. For each valid program exists exactly one global error object with the name `err`. Objects of type `error` have pre-defined element functions. Their names are reserved. Functions to manipulate the global object `err` of type `error` are listed in [[element functions|Reference/Built-In Element Functions#error]].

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