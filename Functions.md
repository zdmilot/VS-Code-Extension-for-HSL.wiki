HSL functions perform actions. They can also return results. Sometimes these are the results of calculations or comparisons.

Functions combine several operations under one name and enable the streamlining of the written code. It is possible to write a set of statements, name it, and then execute the entire set at any time, just by calling it and passing to it the information it needs.

Information is passed to a function by enclosing the information in parentheses after the functions name. Pieces of information that are being passed to a function are called arguments or parameters. Some functions do not take any arguments at all; some functions take one argument; some take several. There are even functions for which the number of arguments depends on how the function is used.

HSL supports two kinds of functions: those that are built into the language, and those created by the programmer.

## Special Built-in Functions

The HSL language includes several built-in functions. Some of them enable the handling of expressions and special characters, and convert strings to numeric values. For example, IStr() and FStr() are used to convert numbers to strings.

Consult the [[library functions|Built-In Library Functions]] and [[element functions|Data Element Functions]] for more information about these and other built-in functions.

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

# Built-In Library Functions
Library functions are pre-defined. Their names are reserved. Library
functions are:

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
| IVal(istr) | Converts the sequence of digits, contained in the character string istr, into the corresponding integer. The sequence of digits is interpreted decimal. If the sequence begins with 0x, it is interpreted hexadecimal.  Conversion aborts at the first character in istr, which is neither a digit nor one of the characters "+" or "-".   Parameter istr  The string to convert.   Return The numeric value of the sequence of digits contained in the character string istr (integer). Zero (0), if the character string can not be converted into a number.  LONG\_MAX (LONG\_MIN) if the conversion results in an overflow.    Note:  This function is obsolete. New applications should use [[IVal2|Built-In Library Functions]] instead of [[IVal|Built-In Library Functions]]. |
| IVal2(istr) | This function has the same behavior as function [[IVal|Built-In Library Functions]], except that it generates a run-time error if the character string cannot be converted into a number. |
| FVal(fstr) | Converts the sequence of digits, contained in the character string fstr, into the corresponding floating point number. Conversion aborts with the first character in fstr, which is neither a digit nor one of the characters "+", "-", "e", or "E".   Parameter fstr  The string to convert.   Return The numeric value of the sequence of digits contained in the character string fstr (float). Zero (0), if the character string cannot be converted into a number. DBL\_MAX (DBL\_MIN) if the conversion results in an overflow.    Note:  This function is obsolete. New applications should use [[FVal2|Built-In Library Functions]] instead of [[FVal|Built-In Library Functions]]. |
| FVal2(fstr) | This function has the same behavior as function [[FVal|Built-In Library Functions]], except that it generates a run-time error if the character string cannot be converted into a number. |
| Trace([...]) | Trace function with variable argument list.   Parameter The values to be traced (integers, floats and strings). |
| FormatTrace(  source,  action,  status  [, ... ]) | Function with variable argument list to trace formated strings.   Parameter source  Source (string), e.g., System.    action  Action (string), e.g., Pipette.    status  Action status (integer). It can be one of the following predefined values:     | Value | Meaning | | 1 | start | | 2 | complete | | 3 | error | | 4 | progress | | 5 | completeWithError |     [...]  Variable argument list of the details to be traced (integers, floats and strings). |
| InputBox(  prompt,  title,  type  [,default]  [,timeout]) | Displays the input request prompt in a dialog box and returns the value of the specified type entered.   Parameter prompt  The input request prompt to display (string).    title  The title of the dialog box (string).    type  The parameter type specifies the type of the value to be entered by the user as follows:     | Name | Value | Meaning | | hslInteger | "i" | The input value is an integer | | hslFloat | "f" | The input value is a float | | hslString | "s" | The input value is a string |     default  The default value (optional; integer, float or string).    timeout  Specifies the amount of time to wait before the input dialog box is automatically dismissed without any user intervention, provided that each field has a value (in seconds, non-negative floating-point number, optional). The default timeout value is hslInfinite.   Return If the user selects OK, this returns the value of the appropriate type (e.g., the function [[GetType|Built-In Library Functions]] returns hslInteger, hslFloat or hslString).  If the user selects Cancel, the value returned has no type (e.g., the function [[GetType|Built-In Library Functions]] returns an empty string). |
| MessageBox(  message,  title  [, type]  [,timeout]) | Displays a message in a message box and returns with a value, which identifies the button selected by the user.   Parameter message  The message to display (string).    title  The title of the message box (string).    type  The optional type of the message box is a numeric expression that is the sum of the values specifying the number and type of the buttons to display and the icon style to use (integer).     | Name | Value | Meaning | | hslOKOnly | 0 | Display OK button only (default) | | hslOKCancel | 1 | Display OK and Cancel button | | hslAbortRetryIgnore | 2 | Display Abort, Retry and Ignore button | | hslYesNoCancel | 3 | Display Yes, No and Cancel button | | hslYesNo | 4 | Display Yes and No button | | hslRetryCancel | 5 | Display Retry and Cancel button | | hslError | 16 | Display Error Message icon | | hslQuestion | 32 | Display Warning Query icon | | hslExclamation | 48 | Display Warning Message icon | | hslInformation | 64 | Display Information Message icon |     To indicate the default button, specify one of the following values.     | Name | Value | Meaning | | hslDefButton1 | 0 | The first button is the default button.  hslDefButton1 is the default unless hslDefButton2, or hslDefButton3 is specified | | hslDefButton2 | 256 | The second button is the default button | | hslDefButton3 | 512 | The third button is the default button |     timeout  Specifies the amount of time to wait before the output dialog box is automatically dismissed without any user intervention (in seconds, optional; non-negative floating-point number). The default timeout value is hslInfinite.   Return If the function succeeds, one of the following values are returned:     | Name | Value | Meaning | | hslOK | 1 | OK button was selected | | hslCancel | 2 | Cancel button was selected | | hslAbort | 3 | Abort button was selected | | hslRetry | 4 | Retry button was selected | | hslIgnore | 5 | Ignore button was selected | | hslYes | 6 | Yes button was selected | | hslNo | 7 | No button was selected | |
| Shell(  pathname,  windowstyle,  concurrency  [,eventObj]  [,exitCode]) | Runs an executable (exe, com, bat) and returns a non-zero value if the function was successful; otherwise it returns zero (0). The Shell function runs other programs synchronously or asynchronously as specified by the parameter concurrency.   Parameter pathname  The name of the program to execute and any required arguments or command-line options; may include directory and drive (string).    windowstyle  The parameter windowstyle specifies for graphical user interface (GUI) processes the style of the window in which the program is to run as follows (integer):     | Name | Value | Meaning | | hslHide | 1 | Hides the window and activates another window. | | hslShow | 2 | Activates the window and displays it in its current size and position. | | hslShowMaximized | 3 | Activates the window and displays it as a maximized window. | | hslShowMinimized | 4 | Activates the window and displays it as a minimized window. |     concurrency  The parameter concurrency specifies the concurrency of the program to execute as follows (integer):     | Name | Value | Meaning | | hslSynchronous | 1 | The execution of the running HSL program is blocked until the program to execute terminates. | | hslAsynchronous | 2 | The execution of the running HSL program will not be blocked until the program to execute terminates. |     eventObj  The optional reference to an event object allows the method to block until completion of the asynchronous executable completes (event).    exitCode  A reference to a variable to retrieve the termination status of the executable (variable).   Return If the function succeeds, the return value is non-zero.  If the function fails, the return value is zero (0). |
| Fork(entryPoint) | The Fork function creates a new thread for an HSL program. The creating thread must specify the entry point to the new thread. Typically, the entry point is the name of a function defined in the HSL source code. This function takes no arguments and returns no value. If a function has not been specified as synchronized, a program cannot have multiple threads simultaneously executing the same function.   Parameter entryPoint  The name of the entry point to the new thread (string).   Return If the function succeeds, the return value is a handle (type variable) to the new thread.  If the function fails, the return value is zero (0). |
| Join(  handles,  timeout) | The Join function returns when one of the following occurs:   * All of the specified thread handles (or task identifiers)   are in the signaled state. * The time-out interval elapses.    Parameter handles  A reference to a single variable or to an array of variables containing thread handles (or task identifiers) returned by the [[Fork|Built-In Library Functions]] (or [[ActivateXxx|Scheduler#workflow-relevant-data]]) function (single variable, or array of variables).    timeount  Specifies the amount of time to wait for all thread handles to be signaled (in seconds, non-negative floating-point number).   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout). |
| GetBarcodeJoker(  barcodeJokerKey) | Returns the value for the barcode joker mapped to the selected key (string).   Parameter barcodeJokerKey  Specifies the key that identifies the barcode joker value (string). |
| GetType(var) | The GetType function retrieves the type of the value of a variable.   Parameter var  A reference to a variable (integer, float or string).   Return One of the following string valued constants that indicates the type of the value of a variable:     | Name | Value | Meaning | | hslInteger | "i" | The value is an integer | | hslFloat | "f" | The value is a float | | hslString | "s" | The value is a string | |  | "" | The value has no type | |
| GetTime(format) | The GetTime function returns a string that contains the formatted time.   Parameter format  A formatting string (string).  The value and meaning of the formatting codes for GetTime are listed below. If the formatting string is empty or an invalid format, the ISO format "%H:%M:%S" is used.    %H  Hour in 24-hour format (00 - 23).  %I  Hour in 12-hour format (01 - 12).  %M  Minute as decimal number (00 - 59).  %p  Current locales A.M./P.M. indicator for 12-hour clock.  %S  Second as decimal number (00 - 59).  %X  Time representation for current locale.   Return A string that contains the formatted time. |
| GetDate(format) | The GetDate function returns a string that contains the formatted date.   Parameter format  A formatting string (string).  The value and meaning of the formatting codes for GetDate are listed below. If the formatting string is empty or an invalid format, the ISO format "%Y-%m-%d" is used.    %a  Abbreviated weekday name.  %A  Full weekday name.  %b  Abbreviated month name.  %B  Full month name.  %d  Day of month as decimal number (01 - 31).  %m  Month as decimal number (01 - 12).  %x  Date representation for current locale.  %y  Year without century, as decimal number (00 - 99).  %Y  Year with century, as decimal number.   Return A string that contains the formatted date. |
| GetMethodFileName( ) | The GetMethodFileName function retrieves the path and name of the topmost HSL source file that includes the current HSL source file. Usually, this is the name of the file containing the method.   Return The path and name of the topmost HSL source file that includes the current HSL source file. |
| GetFileName( ) | The GetFileName function retrieves the path and name of the current HSL source file.   Return The path and name of the current HSL source file. |
| GetFunctionName( ) | The GetFunctionName function retrieves the name of the current HSL function.   Return The name of the current HSL function. |
| GetLineNumber( ) | The GetLineNumber function retrieves the current line of the current HSL source file.   Return The current line of the current HSL source file (string). |
| GetRowNumber( ) | The GetRowNumber function retrieves the current row of the current HSL source file.   Return The current row of the current HSL source file (string; "0" if the current HSL source file contains no row information). |
| GetColumnNumber( ) | The GetColumnNumber function retrieves the the current column of the current HSL source file.   Return The current column of the current HSL source file (string; "0" if the current HSL source file contains no column information). |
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
| RegisterAbortHandler(  abortHandler) | The RegisterAbortHandler function registers abortHandler as a custom HSL function called before a method is aborted. One ore more abort handlers can be registered.  A custom HSL abort handler can take no arguments and should neither return a value nor raise an exception.   Parameter abortHandler  The name of the HSL function called before a method is aborted (string).   Example  ``` namespace MyLib {     function OnAbortMyLib()     {         // cleanup     } }  function OnAbortMain() {     // cleanup }  method Main() {     RegisterAbortHandler("MyLib::OnAbortMyLib");     RegisterAbortHandler("OnAbortMain"); } ``` |
| UnregisterAbortHandler(  abortHandler) | The UnregisterAbortHandler function unregisters abortHandler as a custom HSL function called before a method is aborted.   Parameter abortHandler  The name of the HSL function to be unregistered (string). |
| GetVectorDbTrackerObject( ) | Returns the Vector Database Tracker object (object == IHxVectorDbTracking\*). |
| GetSimulationMode( ) | Returns the simulation mode (0 = simulation off, 1 = full simulation). |
| GetTimeScaleFactor( ) | Returns the current time scale factor (float; defaults to 1.0).  The time scale factor is used to scale:  - task dependencies  - activity durations Remark Timer durations can be scaled using the optional parameter 'scale' in the timer.SetTimer( ) function. |
| SetTimeScaleFactor(  timeScaleFactor ) | Sets the current time scale factor (float; defaults to 1.0).  If the simulation mode is switched on, the time scale factor is used to scale:  - task dependencies  - activity durations Parameter timeScaleFactor  [in] The new time scale factor (float; must be greater than zero). Remark Timer durations can be scaled using the optional parameter 'scale' in the timer.SetTimer( ) function. |
| IsDBNull(  value) | Returns an indication whether the specified variable is of type null (VT\_NULL). Parameter value  [in] A variable. Return Non-zero if the specified variable is of type null (VT\_NULL); otherwise zero (0). |
| SetDBNull(  value) | Sets the value of the specified variable to a null value (VT\_NULL). Parameter value  [in/out] A variable. |
| GetCommState(port) | The GetCommState function retrives the configuration information for a specified communications resource. The structure that contains the configuration information looks as shown below. The entries of the structure that retrive the configuration information must be accessible in the local scope.   Parameter port  The communications resource opened during the file-Open operation (file).   Return Non-zero if the function succeeds; otherwise zero (0). |
| SetCommState(  port,  cfgFile) | The SetCommState function configures a communications resource according to the specifications in a structure that contains the configuration information. The structure that contains the configuration information must look as shown below. Each entry in the structure is optional and overwrites the default value in parentheses.   Parameter port  The communications resource opened during the file-Open operation (file).    cfgFile  The name of the file that contains the configuration information (string; optional). If this parameter is omitted, the entries in the structure that contains the configuration information must be accessible in the local scope.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetCommTimeouts(  port) | The GetCommTimeouts function retrives the time-out parameters for all read and write operations for a specified communications resource. The structure that contains the time-out information looks as shown below. The entries of the structure that retrive the configuration information must be accessible in the local scope.   Parameter port  The communications resource opened during the file-Open operation (file).   Return Non-zero if the function succeeds; otherwise zero (0). |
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

The Shell function consists of these arguments:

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
    variable nubrOfPgms(4); // number of programs to execute asynchronously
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

    for (i = 0; i < nubrOfPgms; i++)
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