# Data Element Functions

In HSL, many values are **objects** (such as `string`, `file`, `device`, `sequence`, and `resource`).
Those objects expose two kinds of members:

- **Data elements**: named values you read from the object (for example, a sequence that belongs to a `device` layout)
- **Element functions**: operations you call on the object (for example, `GetLength()`, `Open()`, `ReadRecord()`)

If you are coming from C#/Java/Python, element functions are similar to object methods (`obj.Method()`), but in HSL they are strongly tied to built-in runtime object types.

### Why this matters

- You use **data elements** when you need to reference object-owned data
- You use **element functions** when you need the object to perform an action or return computed information
- Both use dot notation, but they are not interchangeable

### Quick comparison

| Concept | Looks like | Purpose | Example |
|---|---|---|---|
| Data element access | `object.member` | Read object-owned data | `Ml_Star.Plate1` |
| Element function call | `object.member(...)` | Execute behavior on object | `port.ReadRecord()` |

This page explains **what they are**, **why they differ from regular functions**, **when to use each**, and **how to write them correctly**.

---

## Data Elements

Data elements are object members that behave like values, not function calls.

In practice, the most common HSL case is `device` objects exposing layout-defined sequences as data elements.
These sequence names come from the loaded layout and are resolved at runtime.

| Type | Data Element | Description |
|------|--------------|-------------|
| `device` | Layout-specific sequences | The data elements supported by a `device` object are the sequences defined in its layout. They are queried from the component represented by the object and are not known until run-time. |

### Accessing Data Elements

To access a data element of a `device` object, use dot notation:

```csharp
sequence_expression :
    sequenceid
    
sequenceid :
    deviceid '.' id
```

The access consists of:
1. The object name (`deviceid`)
2. A period (`.`)
3. The data element name (`id`)

No parentheses are used, because you are reading a member value.

**Rules:**
- The second name must be a data element of the first object's type
- A data element can only be accessed if the object declaration is accessible within the current scope

**Example:**
```csharp
device Ml_Star("SystemDeckLayout.lay", "ML_STAR", hslTrue);
sequence s;
s = Ml_Star.Plate1;    // access Plate1 sequence from device
```

Use data elements when the object already contains the value you need (for example, a known layout sequence), rather than computing or requesting it through a function call.

---

## Element Function Calls

Element functions are callable operations that belong to an object type.

They are different from regular global/user-defined functions because:
- They are invoked **on an object instance** (`obj.Function(...)`)
- The available functions depend on the object type
- They can operate on object state directly

Use element functions when you need behavior: open a port, read data, transform text, query metadata, control resources, etc.

To call an element function on an object, use dot notation with the function name and arguments:

```csharp
function_reference :
    typeid '.' funcid '(' bindings ')'
```

Where `typeid` can be any of:
- `sequenceid`
- `stringid`
- `deviceid`
- `resourceid`
- `dialogid`
- `objectid`
- `arrayid`
- `timerid`
- `eventid`
- `fileid`
- `id`

**Rules:**
- The function name must be an element function of that object type
- An element function can only be called if the object declaration is accessible within the current scope
- Parentheses are required, even when no arguments are passed

**Example:**
```csharp
string s;
s = "Hello World";
variable len;
len = s.GetLength();   // call GetLength() element function on string
```

### When to use normal functions vs element functions

| Use this | When |
|---|---|
| User-defined/global function | Logic is not tied to a specific object type; reusable business/process logic |
| Element function | Operation belongs to an object type and needs that object context/state |

Example:
- `TrimLeadingZeros(barcode)` is a normal function (your reusable logic)
- `barcode.GetLength()` is an element function (built into `string` behavior)

---

## Serial Communications Code Example

This program demonstrates the serial communication with a RS-232 scanner. The program is for demonstration purposes only. It is only intended to prove that cabling is correct, the COM port and the scanner are working. If the bar code data is displayed on the screen while using this program, it only demonstrates that the hardware interface and scanner are working.

The program negotiates with the scanner to use ACK/NAK flow control and STX/ETX data formatting. When the ACK/NAK option is enabled, the executor will not transmit again unless an ACK (ASCII 006) is received after data transmission. If a NAK (ASCII 021) is received, the executor will retransmit the data. When STX/ETX option is enabled, the executor will transmit a STX (ASCII 002) character before transmitting the data and an ETX (ASCII 003) character immediately following a data transmission, and remove a STX immediately preceding data reception and remove an ETX immediately following a data reception.

```csharp
method Main()
{
    file port;              /* communications port */
    variable barcode("");    /* place to read barcodes from the scanner */

    /* Specify the timeout values */

    /*
    Remarks:
    A value of hslInfinite, combined with zero values for both the
    ReadTotalTimeoutConstant and ReadTotalTimeoutMultiplier members,
    specifies that the read operation is to return immediately
    with the characters that have already been received, even if no
    characters have been received.

    If an application sets ReadIntervalTimeout and ReadTotalTimeoutMultiplier
    to hslInfinite and  sets ReadTotalTimeoutConstant to a value greater
    than zero and less than hslInfinite, one of
    the following occurs when the ReadRecord function is called:
    If there are any characters in the input buffer, ReadRecord returns immediately with the characters in the buffer.
    If there are no characters in the input buffer, ReadRecord waits until a character arrives and then returns immediately.
    If no character arrives within the time specified by ReadTotalTimeoutConstant, ReadRecord times out.
    */

    variable ReadIntervalTimeout(hslInfinite);       /* maximum time between read chars */
    variable ReadTotalTimeoutMultiplier(hslInfinite); /* multiplier of characters */
    variable ReadTotalTimeoutConstant(10.000);       /* constant in seconds */
    variable WriteTotalTimeoutMultiplier(0.000);     /* multiplier of characters */
    variable WriteTotalTimeoutConstant(10.000);      /* constant in seconds */

    /* Open the port */

    port.SetDelimiter(hslAsciiText);
    port.AddField(1, barcode, hslString);
    port.Open("COM2 9600,S,7,2,ACK/NAK,STX/ETX", hslWrite);

    /* Set the timeouts */

    SetCommTimeouts(port);

    /* Configurate the scanner */

    if (!port.WriteString("999999"))   /* enter configuration mode */
    {
        MessageBox("WriteString failed", "ERROR", hslError);
        abort;
    }
    if (!port.WriteString("118414"))   /* enable fast beep */
    {
        MessageBox("WriteString failed", "ERROR", hslError);
        abort;
    }
    if (!port.WriteString("318515"))   /* optional tone 6 */
    {
        MessageBox("WriteString failed", "ERROR", hslError);
        abort;
    }
    if (!port.WriteString("999999"))   /* exit configuration mode */
    {
        MessageBox("WriteString failed", "ERROR", hslError);
        abort;
    }

    /* Read barcodes */

    while (1)
    {
        barcode = "";
        if (!port.ReadRecord())
        {
            MessageBox("ReadRecord failed", "ERROR", hslError);
            abort;
        }
        Trace("barcode = ", barcode);
    }

    return;
}
```
