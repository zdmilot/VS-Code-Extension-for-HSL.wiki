# Errors

## Syntax Errors

| Error Name | Description | Example |
| --- | --- | --- |
| Analyzing completed with error | Analyzing completed with errors. In most cases, fixing the errors reported in the code and recompiling will solve the problem. |  |
| Bad argument list | The parser detected an error in the function argument list before the specified symbol. | ```csharp<br>function foo(  // error 1202: error in function argument list before symbol ';'<br>{<br>    variable i;<br>    v = 1;<br>}<br>``` |
| Bad argument name | The parser<br>detected an error in the specified function argument name. | ```csharp<br>function foo(p1, 2p) // error 1205: bad function argument name : number 2<br>{<br>variable v;<br>v = 1;<br>}<br>``` |
| Bad argument statement | The parser detected an error in the function argument statement before the specified symbol. | ```csharp<br>string s1, s2;<br>s1 = "ABCD";<br>s2 = s1.Mid(2,); // error 1211: error in function argument statement before symbol ')'<br>``` |
| Bad array expression | The parser detected an error in the array expression before the specified symbol. | ```csharp<br>variable v, va[];<br>va = v;  // error 1225: error in array expression before symbol ';'<br>``` |
| Bad array size | The parser detected an error in the size of an array before the specified symbol. | ```csharp<br>long a[]; // error 1221: error in array size before symbol ']'<br>``` |
| Bad array type | The parser detected an error in the array type before the specified symbol. | ```csharp<br>function f(varArray[]) // error 1226: bad type of array identifier before varArray<br>{<br>variable index;<br>for (index = 0; index < varArray.GetSize(); index++)<br>varArray[index] = 0;<br>}<br>``` |
| Bad block | The parser detected an error in the block before the specified symbol. | ```csharp<br>method main()<br>begin   // error 1218: error in block before identifier 'begin'<br>variable v;<br>v = 1;<br>end<br>``` |
| Bad constant | The parser detected an error in the specified constant. | ```csharp<br>#define D -1  // error 1227: bad constant : symbol '-'<br>``` |
| Bad event expression | The parser detected an error in the event expression before the specified symbol. | ```csharp<br>event e;<br>e = 0; // error 1231: error in event expression before number 0<br>``` |
| Bad expression | The parser detected an error in the expression before the specified symbol. | ```csharp<br>variable v;<br><br>v = 2*;  // error 1215: error in expression before symbol ';'<br>``` |
| Bad file name | The parser detected an error in the specified file name. | ```csharp<br>method main()<br>{<br>    << utils.hsl; // error 1216: bad file name : identifier 'utils'<br>}<br>``` |
| Bad for expression | The parser detected an error in one of the for-expressions before the specified symbol. | ```csharp<br>for (i = 1; i < 10; +++i) // error 1214: error in for-expression before symbol '+'<br>    a[i] = i;<br>``` |
| Bad function name | The parser detected an error in the specified function name. | ```csharp<br>function 1foo() // error 1203: bad function name : number 1<br>{<br>    variable i;<br>}<br>``` |
| Bad function reference | The parser detected a reference of the method. The method marks the beginning and end of program execution and therefore cannot be referenced. | ```csharp<br>method main()<br>{<br>    Trace("main");<br>}<br><br>function foo()<br>{<br>    main();  // error 1223: bad function reference<br>}<br>``` |
| Bad member declaration | The parser detected an error in the data member declaration of a structure before the specified symbol. | ```csharp<br>struct<br>{<br>    char c;<br>    int x;  // error 1217: error in member declaration before identifier 'int'<br>} s;<br>``` |
| Bad member declaration list | The parser detected an error in the list of data member declarations of a structure before the specified symbol. | ```csharp<br>struct<br>{<br>    LONG i;  // error 1212: error in member declaration list before identifier 'LONG'<br>} s;<br>``` |
| Bad member function name | The parser detected an error in the specified member function name.> | ```csharp<br>string s;<br>s.Rigth(2);  // error 1204: bad member function name : identifier 'Rigth'<br>``` |
| Bad member selection | The parser detected an error in the selection a data member of a structure before the specified symbol. | ```csharp<br>struct<br>{<br>    long a[10];<br>} s;<br>s.[0] = 1;  // error 1210: error in member-selection before symbol '['<br>``` |
| Bad namespace name | The parser detected an error in the specified namespace name. | ```csharp<br>namespace 1A() // error 1228: bad namespace name : number 1<br>{<br>    variable i;<br>}<br>``` |
| Bad number | The parser detected an error in the number before the specified symbol. | ```csharp<br>debug = -1;  // error 1219: bad number before symbol '-'<br>``` |
| Bad object expression | The parser detected an error in the object expression before the specified symbol. | ```csharp<br>object o;<br>o = 0; // error 1229: error in object expression before number 0<br>``` |
| Bad program | The parser detected an error in the structure of the program before the specified symbol. | ```csharp<br>file f;<br>f.Open("worklist.txt", "r"); // error 1220: error in program structure at identifier 'f'<br>method main()<br>{<br>    variable v;<br>    v = 1;<br>}<br>``` |
| Bad sequence expression | The parser detected an error in the sequence expression before the specified symbol. | ```csharp<br>sequence s;<br>s = 0;   // error 1224: error in sequence expression before number 0<br>``` |
| Bad statement | The parser detected an error in the statement before the specified symbol. | ```csharp<br>variable v;<br>v = ;   // error 1206: error in statement before symbol ';'<br>``` |
| Bad string expression | The parser detected an error in string expression before the specified symbol. | ```csharp<br>string s;<br>s = 'a'; // error 1222: error in string expression before number 97<br>``` |
| Bad structure name | The parser detected an error in the specified structure name. | ```csharp<br>struct<br>{<br>    long a[10];<br>} 1s;   // error 1207: bad structure name : number 1<br>``` |
| Bad subscript expression | The parser detected an error in the subscript expression of an array before the specified symbol. | ```csharp<br>method Main()<br>{<br>    variable v;<br>    long a[1];<br>    a[?] = 1;  // error 1209: error in subscript expression before symbol '?'<br>}<br>``` |
| Bad timer expression | The parser detected an error in the timer expression before the specified symbol. | ```csharp<br>timer t;<br>t = 0; // error 1230: error in timer expression before number 0<br>``` |
| Bad variable declaration | The parser detected an error in a declaration of an array or structure tag variable before the specified symbol. | ```csharp<br>long [10];    // error 1201: error in variable declaration before symbol '['<br>struct s<br>{<br>    long 1a; // error 1201: error in variable declaration before number 1<br>};<br>``` |
| Bad variable list | The parser detected an error in the declarations list of variables before the specified symbol. | ```csharp<br>string "A";  // error 1213: error in variable declaration list before string "A"<br>``` |
| Bad variable name | The parser detected an error in the specified variable name. | ```csharp<br>variable v1, 2v; // error 1208: bad variable name : number 2<br>``` |
| Empty statement | The parser detected an empty statement. | ```csharp<br>method main()<br>{<br>    ;  // error 1314: empty statement<br>}<br>``` |
| Handler redefined | The parser detected a handler that appeared before more than one statement in the same function. | ```csharp<br>method Main()<br>{<br>    onerror goto MainError;<br>    DoSomething();<br>    return;<br><br>    MainError :<br>    {<br>        abort;<br>    }<br><br>    MainError :<br>    {<br>        abort;  // error 1326: 'MainError' : handler redefined<br>    }<br>}<br>``` |
| Handler undefined | The parser detected an `onerror goto` label, but the specified handler did not exist in the same function. | ```csharp<br>method Main()<br>{<br>    onerror goto MainError;<br>    DoSomething();<br>    return;<br>} // error 1325: handler 'MainError' was undefined<br>``` |
| Include file not found | The parser could not find the specified include file. | ```csharp<br>#include "c:\\nonexist.hsl" // error 1312: cannot open include file: 'c:\nonexist.hsl'<br>``` |
| Instrument needs a deck layout | The specified instrument needs a deck layout. | ```csharp<br>device d("ML_STAR"); // error 1331: instrument 'ML_STAR' needs a deck layout<br>``` |
| Instrument needs no deck layout | The specified instrument needs no deck layout. | ```csharp<br>device d("vacuumBox.lay"); // error 1332: instrument 'VACUUM_BOX' needs no deck layout<br>``` |
| Instrument not registered | The parser could not find the specified instrument in the registry. | ```csharp<br>device d("nonExistingInstrument");<br>// error 1330: instrument 'nonExistingInstrument' not registered<br>``` |
| Integer divide by zero (1) | # Integer divide by zero<br><br>The parser detected an integer divided by zero (0). | ```csharp<br>method main()<br>{<br>    variable v;<br>    v = 1 / (2-2); // error 1323: integer divide by zero<br>}<br>``` |
| Internal error | The parser failed to recover the parser's internal state following the detection of a syntax error in the program. In most cases, fixing the errors reported in the code and recompiling will solve the problem. |  |
| L-value is an array identifier | The parser detected a data reference that is an array. | ```csharp<br>method main()<br>{<br>    variable v;<br>    long i[5];<br>    i = 5;  // error 1321: 'i' : l-value is an array identifier<br>}<br>``` |
| L-value is not a structure identifier (1) | # L-value is not a structure identifier<br><br>The parser detected a data reference that isn't a structure. | ```csharp<br>method Main()<br>{<br>variable i;<br>struct s<br>{<br>long x;<br>};<br>    i.x = 5; // error 1319: 'i' : l-value is not a structure identifier<br>}<br>``` |
| L-value is not an array identifier (1) | # L-value is not an array identifier<br><br>The parser detected a data reference that isn't an array. | ```csharp<br>method main()<br>{<br>    variable i;<br>    i[3] = 5; // error 1320: 'i' : l-value is not an array identifier<br>}<br>``` |
| L-value is structure identifier | The parser detected a data reference that is a structure. | ```csharp<br>method main()<br>{<br>    variable v;<br>    struct<br>    {<br>        long i;<br>    } s;<br>    s = 0;  // error 1322: 's' : l-value is a structure identifier<br>}<br>``` |
| Layout file not found | The parser could not find the specified layout file. | ```csharp<br>device d("nonExistingLayoutFile.lay", "ML_STAR", hslTrue);<br>// error 1328: cannot open layout file: 'nonExistingLayoutFile.lay'<br>``` |
| Lexer string buffer overflow | The constant string exceeds the Lexer's string buffer. Split the string into smaler pieces. |  |
| Missing assignment | The parser expected an assignment to appear before the specified symbol. | ```csharp<br>debug 1;  // error 1103: missing '=' before number 1<br>``` |
| Missing closing brace | The parser expected a closing brace to appear before the specified symbol. |  |
| Missing closing bracket | The parser expected a closing bracket to appear before the specified symbol. | ```csharp<br>long a [10;  // error 1109: missing ']' before symbol ';'<br>``` |
| Missing closing parenthesis | The parser expected a closing parenthesis to appear before the specified symbol. | ```csharp<br>function foo()<br>{<br>    return (1;  // error 1105: missing ')' before symbol ';'<br>}<br>``` |
| Missing comma or closing parenthesis | The parser expected a comma or a closing parenthesis to appear before the specified symbol. | ```csharp<br>function foo(p1, p2  // error 1110: missing ',' or ')' before symbol '{'<br>{<br>variable v;<br>v = 1;<br>}<br>``` |
| Missing comma or semicolon | The parser expected a comma or a semicolon to appear before the specified symbol. | ```csharp<br>variable v1 v2;  // error 1111: missing ',' or ';' before identifier 'v2'<br>``` |
| Missing opening brace | The parser expected an opening brace to appear before the specified symbol. | ```csharp<br>struct s long a;};  // error 1106: missing '{' before symbol 'long'<br>``` |
| Missing opening bracket | The parser expected an opening bracket to appear before the specified symbol. | ```csharp<br>long a 10];  // error 1108: missing '[' before number 10<br>``` |
| Missing opening parenthesis | The parser expected an opening parenthesis to appear before the specified symbol. | ```csharp<br>method main )  // error 1104: missing '(' before symbol ')'<br>{<br>    variable i;<br>    v = 1;<br>}<br>``` |
| Missing period | The parser detected that there is missing a period before the specified symbol. Ensure that the method contains a period before the symbol and compile again. | ```csharp<br>device d("SystemDeckLayout.lay", "ML_STAR", hslTrue);<br>d Plate1.GetCount(); // error 1101: missing '.' before identifier 'Plate1'<br>``` |
| Missing semicolon | The parser expected a semicolon to appear before the specified symbol. | ```csharp<br>string posId, labId;<br>posId = "A1"  /* error 1102: missing ';' before identifier 'labId' */<br>labId = "Plate2";<br>``` |
| Missing statement | The parser expected a statement to appear before the specified symbol. | ```csharp<br>method main()<br>{<br>    variable v;<br>    ?   // error 1112: missing statement before symbol '?'<br>}<br>``` |
| Must return a value | The specified function<br>must return a value. | ```csharp<br>function f(timer t) variable<br>{<br>    t.SetTimer(2);<br>    t.WaitTimer(hslFalse);<br>} // error 1339: function 'f' must return a value<br>``` |
| Name too long | The specified name is too long. Enter a shorter name.<br><br>Names cannot be longer than 255 characters (including any [[namespace|Essentials/Data Types#namespaces]] qualifiers). |  |
| Nested comments | The parser detected nested comments. | ```csharp<br>/*<br>A<br>/* B */      // error 1306: can't have nested comments<br>C<br>*/<br>``` |
| Nested function definition | Function definitions cannot be nested. | ```csharp<br>function f0()<br>{<br>    Trace("+f0");<br>    function f1() // error 1305: can't have nested function definitions<br>    {<br>        return;<br>    }<br>    return;<br>    Trace("-f0");<br>}<br>``` |
| No method | The method keyword marks the beginning and end of program execution. A HSL program must have one method.<br><br>The method cannot have arguments. | ```csharp<br>function main()<br>{<br>    Trace("main");<br>}<br>// error 1309: no method<br>``` |
| Not a data member | The parser detected a data reference that isn't a data member of the calling object. | ```csharp<br>device d("SystemDeckLayout.lay", "ML_STAR", hslTrue);<br>method main()<br>{<br>    sequence s;<br>    s = d.Plate; // error 1318: 'Plate' : not a data member<br>}<br>``` |
| Not a member function | The parser detected a function reference that isn't a member function of the calling object. | ```csharp<br>string s;<br>s.IStr(1);  // error 1316: 'IStr' : not a member function<br>``` |
| Not an l-value | The parser detected a left operand that is not an l-value. | ```csharp<br>#define d1 1<br>#define d2 "a"<br>#define d3 'a'<br>method Main()<br>{<br>    d1 = 2;   // error 1324: 'd1' : not an l-value<br>    d2 = "b";  // error 1324: 'd2' : not an l-value<br>    d3 = 'b';  // error 1324: 'd3' : not an l-value<br>}<br>``` |
| Not schedulable | The specified statement is not schedulable. |  |
| Obsolete statement | The specified statement is obsolete. |  |
| Parser token buffer overflow | The Parser runs out of memory for the state stack. |  |
| Private function reference | The specified private function cannot be referenced outside of its definition file. | ```csharp<br>private function f() void<br>{<br><br>}<br>// File B.hsl:<br>#include "A.hsl"<br>function g() void<br>{<br>    f(); // error 1343: private function 'f' cannot be referenced outside of its definition file<br>}<br>``` |
| Private object reference | The specified private object cannot be referenced outside of its definition file. | ```csharp<br>private variable v;<br>// File B.hsl:<br>#include "A.hsl"<br>function f() void<br>{<br>    v; // error 1342: private object 'v' cannot be referenced outside of its definition file<br>}<br>``` |
| Redefined formal parameter | The specified identifier has already been defined as a formal parameter. | ```csharp<br>function foo(variable v, variable v) // error 1304: redefinition of formal parameter 'v'<br>{<br>}<br>``` |
| Redefined identifier | The specified identifier has already been declared. A variable must be specified once in a declaration before it can be used.<br><br>The following examples illustrate this error:<br><br>```csharp<br>{<br>    variable s;<br>    sequence s;         // error 1303: identifier 's' has already been defined<br>}<br><br>function foo(variable v) // error 1303: identifier 'v' has already been defined<br>{<br>    variable v;<br>}<br>``` |  |
| Redefined method | The method keyword marks the beginning and end of program execution. An HSL program must have exactly one method. | ```csharp<br>method A()<br>{<br>    Trace("A");<br>}<br><br>method B()<br>{<br>    Trace("B");<br>}   // error 1310: method has already been defined<br>``` |
| Redefined workflow | The workflow keyword marks the beginning and end of program execution. An HSL program can have at most one workflow. | ```csharp<br>workflow A()<br>{<br>    Trace("A");<br>}<br>workflow B()<br>{<br>    Trace("B");<br>}    // error 1340: workflow has already been defined<br>``` |
| Skipped block intitialization | The initialization of a block is skipped by an onerror goto statement. | ```csharp<br>method Main()<br>{<br>    onerror goto a;<br>    IStr("a");<br>    if (0)<br>    {<br>        a:<br>        {<br>            Trace("a");<br>        } // error 1334: initialization of block is skipped by onerror goto 'a'<br>    }<br>}<br>``` |
| Syntax error (1) | # Syntax error<br><br>The parser could not determine the meaning of an expression or statement within the source program.<br><br>The parser detected the syntax error at the specified line. | ```csharp<br>var v;  // error 1001: syntax error<br>method Main()<br>{<br>    v = 1;<br>}<br>``` |
| Syntax error before | The parser could not determine the meaning of an expression or statement within the source program.<br><br>The parser detected the syntax error at the specified line before the specified symbol. | ```csharp<br>method Main()<br>{<br>    variable v;<br>    v = 1 0; // error 1002: syntax error before number 0<br>}<br>``` |
| Too few arguments | The parser detected a function or an initialization of an object with too few arguments. |  |
| Too many arguments | The parser detected a function or an initialization of an object with too many arguments. | ```csharp<br>method main(arg) // error 1315: 'main' : too many arguments<br>{<br>    variable v;<br>    v = 1;<br>}<br>``` |
| Type mismatch (1) | # Type mismatch<br><br>The parser detected a mismatch between the types of an actual and the corresponding formal initializer of a variable. | ```csharp<br>string s(1); // error 1327: type mismatch<br>``` |
| Type mismatch in formal parameter | The parser detected a mismatch between the types of an actual and the corresponding formal parameter of a function. | ```csharp<br>function f(timer t) void<br>{<br>    // ...<br>}<br>method M() void<br>{<br>    variable v;<br>    f(v); // error 1337: type mismatch in formal parameter 1 of function 'f'<br>}<br>``` |
| Type mismatch in return value | The parser detected a mismatch between the types of the return value of a function declaration and the corresponding function definition. | ```csharp<br>function f();<br>function f() void  // error 1338: type mismatch in return value of function 'f'<br>{<br>}<br>``` |
| Undeclared identifier | The specified identifier was not declared. A variable must be specified in a declaration before it can be used.<br><br>Tips<br><br>* Make sure the identifier name is spelled correctly.<br>* Make sure the identifier is using the correct upper- and lowercase letters. | ```csharp<br>method main()<br>{<br>i = 0;  // error 1302: 'i' undeclared identifier<br>}<br>``` |
| Unexpected end of file | The parser detected an unexpected end of the file. | ```csharp<br>method main()<br>{<br>    Trace("main ");<br>    // error 1311: unexpected end of file found<br>``` |
| Unterminated character constant | The parser detected an unterminated character constant. | ```csharp<br>variable c;<br>c = 'a;  // error 1307: unterminated character constant<br>``` |
| Unterminated string | The parser detected an unterminated string. | ```csharp<br>string s;<br>s = "a;  // error 1308: unterminated string<br>``` |
| Wrong member function | The parser detected a function reference that is not a member function of the calling object. | ```csharp<br>string s;<br>s.Close();  // error 1317: 'Close' : wrong member function<br>``` |



## Runtime Errors

| Error Name | Description | Example |
| --- | --- | --- |
| Array reference out of bound | The executor detected at the specified line an invalid index value to refer to an element of an array. | ```csharp<br>method main()<br>{<br>    variable i;<br>    long a[2];<br>    for (i = 0; i <= 2; i++)<br>        a[i] = i;    /* error 0xa1230019: array reference out of bound */<br>}<br>``` |
| Array size is not an integer | The executor detected at the specified line an error in the size of an array. | ```csharp<br>struct<br>{<br>    long a[1.5]; /* error 0xa2230026: array size not an integer */<br>} s;<br>``` |
| Automation type not supported | The executor detected at the specified line a reference of an automation function having a parameter whose automation type is not supported (go to [[Automation types\|Essentials/Using Automation#automation-types]] for more information). |  |
| Bad argument | The executor detected at the specified line an error in the function argument. | ```csharp<br>s.SetCurrentPosition(1.5); /* error 0xa1230034: bad argument */<br>``` |
| Bad argument parameter | The executor detected at the specified line an error in the specified function argument. | ```csharp<br>ActivateDelay(-5, hslSchedulingStart, methodHandle, "Plate 1", taskHandle, hslFlase);<br>/* error 0xa1230046: bad argument parameter 1 */<br>``` |
| Bad array identifier type | The executor detected at the specified line an unrecognized storage type for an array identifier. |  |
| Bad l-value | The executor detected at the specified line a bad left value for an operation. | ```csharp<br>method main()<br>{<br>variable v1, v2, v3;<br><br>v1 = 1.5;<br><br>v2 = 1;<br><br>v3 = v1 & v2;  /* error 0xa2230015: bad l-value */<br>}<br>``` |
| Bad memory type | The executor detected at the specified line a bad memory type for an array. |  |
| Bad number (2) | # Bad number<br><br>The executor detected at the specified line an error in a number.<br><br>The folowing example illustrates this error:<br><br>```csharp<br>method main()<br>{<br>    loop (2.0)  /* error 0xa2230009: bad number */<br>    {<br>        variable v;<br>        v = 1;<br>    }<br>}<br>``` |  |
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
| Inserting idetifier failed | The parser or executor could not insert the specified identifier into the symbol table. |  |
| Int64 not supported | 64 bit integers are not supported on a Windows 2000 platform. |  |
| Integer divide by zero (2) | # Integer divide by zero<br><br>The executor detected at the specified line an integer divided by zero (0). | ```csharp<br>method main()<br>{<br>    variable v1, v2;<br>    v1 = 0;<br>    v2 = 1 / v1; /* error 0xa2230036: integer divide by zero */<br>}<br>``` |
| Invalid entry | The executor detected an invalid symbol table entry. |  |
| L-value is not a structure identifier (2) | # L-value is not a structure identifier<br><br>The executor detected at the specified line a data reference that isn't a structure. |  |
| L-value is not an array identifier (2) | # L-value is not an array identifier<br><br>The executor detected at the specified line a data reference that isn't an array. |  |
| L-value not a number | The executor detected that the left hand side of the expression at the specified line is not a number. | ```csharp<br>variable v, s("a");<br>v = s + 1; /* error 0xa2230004: left hand side of expression is not a number */<br>``` |
| No context | The executor failed at the specified line to create a new symbol table (context). |  |
| No memory | The system could not allocate or access enough memory or disk space for the specified operation. | ```csharp<br>method m()<br>{<br>    variable v;<br>    long a[1000000000]; /* error 0xa0220001: No memory */<br>    return;<br>}<br>``` |
| Not an identifier | The executor detected that the symbol table entry of the identifier at the specified line is not an identifier. |  |
| Out of units | Type topic text here. |  |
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
