# Using the Shell Function

The Shell function consists of these arguments:

* The program to be started (including any command-line options)
* The style of the window the program runs in (for graphical user interface programs)
* The concurrency of the program to start (i.e., a program started with concurrency 'hslAsynchronous' might not finish executing before the statements following the Shell Function are executed)

The following examples illustrate the use of the Shell Function:

### Example 1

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

### Example 2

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