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

    /* Configure the scanner */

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

When using Automation, components are integrated in an HSL method in a way that appears seamless. Working with objects through Automation is similar to working with objects in HSL itself: users set and retrieve object properties and call object functions.

To use Automation in HSL:

1. refer to the components object library.
2. Create an instance of a class that defines an object in the components object library by using its [CreateObject()](Data Element Functions#object) function and assign it to an object variable.

Example:

```csharp
   // declare objects
   object outlook;
   object mail;
   // create objects
   outlook.CreateObject("Outlook.Application");
   mail = outlook.CreateItem(outlook.olMailItem);
   ```
3. Work with the new object by setting its properties and applying
   its functions.

   Example:

```csharp
   // use objects
   mail.To = "bandenmatten@hamilton.ch";
   mail.Subject = "Subject of mail message";
   mail.Body = "Body of mail message";
   mail.Send();
   ```
4. Release the memory that was allocated to the object variable by
    using its [ReleaseObject()](Data Element Functions#object) function.  
   (only needed in special situations, see notes below)

   Example:

```csharp
   // release objects
   mail.ReleaseObject();
   outlook.ReleaseObject();
   ```

Notes:

* HSL supports the automation types listed in [Automation Types](#automation-types) below.
* To intercept the events launched by an Automation component in HSL (see [Working with Events](#working-with-events) below).
* The created objects are automatically released in HSL when the last object reference runs out of scope. Explicit release is only needed in special situations (see [ReleaseObject()](Data Element Functions#object) function).

---

## Working with Events

HSL can automatically handle asynchronous notifications from Automation objects through events if the Automation server uses the connection point method for event notification. HSL makes it easy to develop methods that can handle these notifications. HSL reads the component type library and automatically connects to the default outgoing dispatch interface.

To intercept the events launched by an Automation component in HSL, perform these steps:

1.) Consult the components object library.

2.) Create an instance of a class that defines an object in the components object library by using its [CreateObject()](Data Element Functions#object) function and assign it to an object variable. Set the value of the parameter `withEvents` to `hslTrue`.

```csharp
// declare objects
variable withEvents(hslTrue);
object outlook;
// create objects
outlook.CreateObject("Outlook.Application", withEvents);
```

3.) Create an event handler function. All the event handler functions must reside in the same namespace as the object sourcing events. All the event handler functions associated with an object sourcing events will have the object name followed by an underscore as a prefix. The signature of the event handler function must conform to the signature of the associated function which is defined in the components object library.

```csharp
function outlook_ItemSend(object item, variable cancel)
{
    // write code to handle event here
}
```

### Event Remarks

* HSL supports the automation types listed in [Automation Types](#automation-types) below.
* HSL does not support events having in/out or out parameters (event will be ignored).

---

## Automation Types

HSL supports the following subset of the automation types for COM interop:

### Basic Types

| HSL Data Type | Automation Type | Description |
|---------------|-----------------|-------------|
| `variable` | VT_UI1 | Unsigned char (Byte) |
| `variable` | VT_I2 | Signed 8-bit integer |
| `variable` | VT_I4 | Signed 32-bit integer |
| `variable` | VT_R4 | 4-byte floating point |
| `variable` | VT_R8 | 8-byte floating point |
| `variable` | VT_INT | Signed machine integer |
| `variable` | VT_DATE | Date and time (double-precision; midnight Jan 1, 1900 = 2.0) |
| `variable` | VT_BOOL | Boolean (True=-1, False=0) |
| `variable`, `string` | VT_BSTR | Binary string |
| `variable` | VT_DECIMAL | 16-byte fixed point (converts to VT_R8) |
| `object` | VT_DISPATCH | IDispatch*, pointer to an object |
| `object` | VT_UNKNOWN | IUnknown*, pointer to IUnknown interface |
| `variable` | VT_USERDEFINED | User-defined type (enums only) |

### By-Reference Types (VT_BYREF)

| HSL Data Type | Automation Type | Description |
|---------------|-----------------|-------------|
| `variable` | VT_BYREF \| VT_UI1 | Pointer to unsigned char |
| `variable` | VT_BYREF \| VT_I2 | Pointer to signed 8-bit integer |
| `variable` | VT_BYREF \| VT_I4 | Pointer to signed 32-bit integer |
| `variable` | VT_BYREF \| VT_R4 | Pointer to 4-byte float |
| `variable` | VT_BYREF \| VT_R8 | Pointer to 8-byte float |
| `variable` | VT_BYREF \| VT_INT | Pointer to signed machine integer |
| `variable` | VT_BYREF \| VT_DATE | Pointer to date/time value |
| `variable` | VT_BYREF \| VT_BOOL | Pointer to boolean |
| `variable`, `string` | VT_BYREF \| VT_BSTR | Pointer to binary string |
| `variable` | VT_BYREF \| VT_DECIMAL | Pointer to 16-byte fixed point |
| `object` | VT_BYREF \| VT_DISPATCH | IDispatch**, pointer to object pointer |
| `object` | VT_BYREF \| VT_UNKNOWN | IUnknown**, pointer to IUnknown pointer |
| `variable` | VT_BYREF \| VT_VARIANT | VARIANT*, pointer to another VARIANT |

### Array Types (VT_ARRAY)

| HSL Data Type | Automation Type | Description |
|---------------|-----------------|-------------|
| `variable[]` | VT_ARRAY \| VT_UI1 | SAFEARRAY* of VT_UI1 |
| `variable[]` | VT_ARRAY \| VT_I2 | SAFEARRAY* of VT_I2 |
| `variable[]` | VT_ARRAY \| VT_I4 | SAFEARRAY* of VT_I4 |
| `variable[]` | VT_ARRAY \| VT_R4 | SAFEARRAY* of VT_R4 |
| `variable[]` | VT_ARRAY \| VT_R8 | SAFEARRAY* of VT_R8 |
| `variable[]` | VT_ARRAY \| VT_INT | SAFEARRAY* of VT_INT |
| `variable[]` | VT_ARRAY \| VT_DATE | SAFEARRAY* of VT_DATE |
| `variable[]` | VT_ARRAY \| VT_BOOL | SAFEARRAY* of VT_BOOL |
| `variable[]`, `string[]` | VT_ARRAY \| VT_BSTR | SAFEARRAY* of VT_BSTR |
| `variable[]` | VT_ARRAY \| VT_DECIMAL | SAFEARRAY* of VT_DECIMAL |
| `object[]` | VT_ARRAY \| VT_DISPATCH | SAFEARRAY* of VT_DISPATCH |
| `variable[]`, `object[]` | VT_ARRAY \| VT_VARIANT | SAFEARRAY* of VT_VARIANT |
| `variable[]`, `object[]` | VT_ARRAY \| VT_BYREF | SAFEARRAY**, pointer to array |

---

## GUIs and Visual Libraries

VENUS editors can be hard for routine users to navigate directly. For production-facing workflows, consider a GUI layer to simplify operation and standardize launch behavior.

### GUI Options

- **Hamilton Dashboard**: Desktop GUI for organizing/launching methods, managing logs, and tracking runtime and maintenance.
- **Application Launcher**: Shortcut-style launcher for STAR/NIMBUS/VANTAGE methods with configurable icons and command-line options.
- **Method Manager**: Touch-friendly method selection/organization with icon and color mapping.

### Selection Guidance

- For formal products, use formally released and version-controlled GUI software.
- Prefer solutions that minimize operator navigation complexity.
- Ensure installers and deployment prerequisites are documented with the method package.

### Visual Libraries

When workflows use NTRs, plate stacking, or specialized plate/tip mapping, visual libraries can improve both runtime visibility and advanced sequence/labware control.


# Built-In Element Functions

Objects of the types `variable`,
`sequence`, `string`,
`device`, `resource`,
`dialog`, `object`,
`timer`, `event`,
`file`, and `error`
as well as dynamic arrays containing objects of the preceding types have
pre-defined element functions. Their names are reserved.

Terms used to describe element functions of objects of type `sequence`:

current : The current
position in this sequence

next : The next position
in this sequence

used : The
number of positions in this sequence processed by the last single step

count : The current
total number of positions in this sequence

total : The total
number of positions in this sequence

All positions are represented by 1-based indices. The current position
will only be updated by the explicit call to one of the functions sequence.SetCurrentPosition(),
sequence.GetNext(), sequence.Increment(), sequence.Operator++() or sequence.Operator--().
The used positions is always updated automatically after a step using
this sequence completed.

Element functions are:

## ``` variable ```

| Element function | Description |
| --- | --- |
| Operators defined for string types are:  =, +, <, <=, ==, >=, >    Operators defined for integer and floating point types are:  =, +, -, \*, /, %, ^, <, <=, ==, >=, > | Refer to operators. |

## ``` sequence ```

| Element function | Description |
| --- | --- |
| GetTotal( ) | Returns the total number of positions in this sequence. |
| GetCount( ) | Returns the current total number of positions. |
| SetCount(newCount) | 1. case: 0 < newCount <= total  Sets the current total number of positions in this sequence to the value newCount.    2. case: newCount <= 0  Sets the current total number of positions in this sequence to the value zero (0).    3. case: total < newCount  Sets the current total number of positions in this sequence to the value total.   Parameter newCount  The new current total number of positions in this sequence (unsigned integer). An integer value that is greater than 0 and less than or equal to the value returned by sequence.GetTotal().   Return The new current total number of positions in this sequence.   Remark By setting the current total number of positions of a sequence, the sequence almost always shrinks, but never grows.  Manipulations to a sequence from HSL are not written to the deck layout definition file. |
| GetCurrentPosition( ) | Returns the current position (1-based index). The value zero defines the invalid position. |
| SetCurrentPosition(pos) | First case: 0 < pos <= count  Sets pos as the current position.    Second case: pos <= 0 || count < pos  Sets 0 as the current position.   Parameter pos  The current position (unsigned integer).   Return The current position. |
| GetNext( ) | First case: 0  Sets the current position on the next position in iteration order.    Second case: current = count  Sets the current position to zero (0).    Third case: current = 0  The current position stays at zero (0).   Return The current position. |
| GetMax( ) | Returns the maximum number of positions that are permitted to process per step. |
| SetMax(max) | First case: 0 < max <= count  Sets the max. number of positions that are permitted to process per step to the value max.    Second case: max <= 0  Sets the max. number of positions that are permitted to process per step to the value zero (0).    Third case: count < max  Sets the max. number of positions that are permitted to process per step to the value count.   Parameter max  The max. number of positions that are permitted to process per step (unsigned integer).   Return The max. number of positions that are permitted to process per step. |
| Increment(inc) | Increments the current position by inc positions in iteration order.  First case: 0 < current + inc <= count  Sets the current position to current + inc.    Second case: current + inc <= 0 || count < current + inc  Sets the current position to zero (0).   Parameter inc  The increment (signed integer).   Return The current position. |
| CopySequence(seq) | Overwrites the state of this sequence object with the state of another sequence.   Parameter seq  The sequence whose state should overwrite the state of this sequence object. |
| OperatorAssignSeq(seq) | The assignment (=) assigns another sequence to this sequence object.   Parameter seq  The sequence that should be assigned to this sequence object.   Example  ``` sequence s;  s = ML_STAR.Samples; ``` |
| Operator++( ) | The ++ operator increments the current position of the calling object to  current + used    The call of the ++ operator is equivalent to the call of the function Increment(used). |
| Operator--( ) | The -- operator decrements the current position of the calling object to    current - used    The call of the -- operator is equivalent to the call of the function Increment(- used). |
| RemoveAt(pos) | Removes the labware item at the position pos.   Parameter pos  The position at which the item is to be removed (unsigned integer).   Remark Manipulations to sequences from HSL are not written to the deck layout definition file. |
| DeleteLabware(labId) | Deletes all items for the specified labware id in the sequence. Parameter labId  The name of the labware to delete (string). |
| InsertAt(pos, labId, posId) | Inserts specified labware item at position pos.   Parameter pos  The position at which the item is to be inserted (unsigned integer). 0 = at beginning of sequence.    labId  The name of the item to be inserted (string).    posId  The position of the item to be inserted (string).   Remark Manipulations to sequences from HSL are not written to the deck layout definition file. |
| Add(  labId,  posId  [,deviceContext]) | Adds the labware item with the name labId and the position posId at the end of the sequence.   Parameter labId  The name of the item to be added (string).    posId  The position of the item to be added (string).    deviceContext  An optional device context of the sequence (device). If supplying this optional parameter, the function raises an error if the labware item being added doesn't exist in the device's deck layout.   Remark Manipulations to sequences from HSL are not written to the deck layout definition file.    Max and Count are maintained if Max and Count was equal to Total. |
| LookupPosition(  labId,  posId,  start,  forward) | Looks up a specified labware position.   Parameter labId  The name of the labware to be looked up (string).    posId  The name of the position to be looked up (string). If this parameter is empty, only the name of the labware is taken as the searching criteria.    start  The starting position for the lookup (integer; 1-based).    forward  Indicates whether to search forward or backward (integer; 0 = backward, 1 = forward).   Return The sequence position if the specified labware position has been found (integer; 1-based); otherwise 0. |
| GetLabwareId( ) | Returns the labware identifier of the item at the current position.   Return The labware identifier of the item at the current position (string). An empty string, if the current position is invalid (0). |
| GetPositionId( ) | Returns the position identifier of the item at the current position.   Return The position identifier of the item at the current position (string). An empty string, if the current position is invalid (0). |
| GetUsedPositions( ) | Returns the number of positions in this sequence that were processed by the previous step. |
| SetUsedPositions(usedPositions | Sets the number of positions in this sequence that was processed by the previous step. |
| Edit(  deviceContext,  title,  prompt,  timeout,  initFromCfg,  first,  last,  editable,  cfgFile) | The Edit function provides a way to edit a sequence graphically.   Parameter deviceContext  The device context of the sequence (device).    title  The title of the edit sequence dialog box (string).    prompt  The prompt of the edit sequence dialog box (string).    timeout  Specifies the amount of time to wait before the edit sequence dialog box is automatically dismissed without any user intervention (in seconds, non-negative floating-point number).    initFromCfg  Specifies whether the sequence should be initialized from a configuration file (integer; hslTrue or hslFalse).    first  The first position in the sequence (integer). An integer number, that is greater than or equal to 1 and less than or equal to sequence.GetCount().    last  The last position in the sequence (integer). An integer number, that is greater than or equal to 0 and less than or equal to sequence.GetCount().    editable  Specifies whether sequence editing by the user is enabled (integer).    cfgFile  The name of the file that contains the persisted configuration information of the sequence (string).  The name of the configuration file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.  If initFromCfg is enabled and the configuration file name is empty the name returned by the function GetMethodFileName - the extension hsl replaced by mdb - is used as default configuration file name.   Remark Manipulations to a sequence from HSL are not written to the deck layout definition file. |
| Edit2(  deviceContext,  title,  prompt,  timeout,  sound,  initFromCfg,  editedSeqence,  editable,  cfgFile) | The Edit2 function displays the Edit Sequence Dialog, which shows the deck layout with all the sequence positions of the original sequence (the sequence on which this element function is called). The sequence positions can be enabled/disabled on the deck layout in a graphical manner using the mouse.   Parameter deviceContext  The device context of the sequence (device).    title  The title of the edit sequence dialog box (string).    prompt  The prompt of the edit sequence dialog box (string).    timeout  Specifies the amount of time to wait before the edit sequence dialog box is automatically dismissed without any user intervention (in seconds, non-negative floating-point number).    sound  Specifies the name of the sound file (\*.wav) to play (string).  If the sound name is an empty string, no sound is played.    initFromCfg  Specifies whether the original sequence should be initialized from a configuration file (integer; hslTrue or hslFalse).    editedSeqence  The sequence object that contains the edited sequence positions (sequence).  All the sequence positions that are pre-filled in this sequence are initially enable and displayed as highlighted positions on the deck layout in the Edit Sequence Dialog.  After closing the Edit Sequence Dialog, this sequence object contains all the sequence positions that were enabled and highlighted immediately before closing the dialog.    editable  Specifies whether sequence editing by the user is enabled (integer).    cfgFile  The name of the file that contains the persisted configuration information of the sequence (string).  The name of the configuration file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.  If initFromCfg is enabled and the configuration file name is empty the name returned by the function GetMethodFileName - the extension hsl replaced by mdb - is used as default configuration file name.   Remarks  * Manipulations to a sequence from HSL are not written to the deck layout definition file. * Only sequence positions between 1 and Count (refer to [sequence.SetCount()](#sequence)) of the original sequence are available for editing . |
| ReadFromFile(  deviceContext,  indexesOnly,  cfgFile) | Initializes the sequence instance data from a configuration. file.   Parameter deviceContext  The device context of the sequence (device).    indexesOnly  Specifies whether only the indexes of the sequence should be read from the configuration file (integer; hslTrue or hslFalse).    cfgFile  The name of the file that contains the configuration information of the sequence (string), e.g., an ASCII text file, a Microsoft Excel file, or a Microsoft Jet database. Because the table names are selected by the software (Indexes and Positions), the name of the file must not include a table name for a Microsoft Excel file or a Microsoft Jet database.  The name of the configuration file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.  If the configuration file name is empty, the name returned by the function GetMethodFileName (the extension hsl replaced by mdb) is used as the default configuration file name.   Return Greater than 0 if the function succeeds.  -1 if the sequence could not be found in the database table.  -2 if the file configuration file could not be found. |
| WriteToFile(  deviceContext,  indexesOnly,  cfgFile) | Writes the sequence instance data to a configuration file.   Parameter deviceContext  The device context of the sequence (device).    indexesOnly  Specifies whether only the indexes of the sequence should be written to the configuration file (integer; hslTrue or hslFalse).    cfgFile  The name of the file that contains the configuration information of the sequence (string), e.g., an ASCII text file, a Microsoft Excel file, or a Microsoft Jet database. Because the table names are selected by the software (Indexes and Positions), the name of the file must not include a table name for a Microsoft Excel file or a Microsoft Jet database.  The name of the configuration file can be relative or absolute. The file is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.  If the configuration file name is empty, the name returned by the function GetMethodFileName (the extension hsl replaced by mdb) is used as the default configuration file name. |
| GetName( ) | The GetName function retrieves the name of the sequence.  If the sequence is defined in the deck layout the function returns the unqualified name of the sequence. |
| GetLabwareIds(labIds) | Retrieves the unique labware names of the sequence.   Parameter labIds  A reference to an array of variables to retrieve the unique labware names.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetPositionCountForCurrLabware( ) | Returns the position count remaining for the current labware.   Example -----------------------------------------  nun\_96\_fl\_I\_0001 A1  nun\_96\_fl\_I\_0001 C3 current sequence element  nun\_96\_fl\_I\_0001 F4  nun\_96\_fl\_I\_0001 H4  nun\_96\_fl\_I\_0002 C2 next element on different labware  nun\_96\_fl\_I\_0002 C7  nun\_96\_fl\_I\_0002 G8  nun\_96\_fl\_I\_0001 F10  nun\_96\_fl\_I\_0001 E12    GetPositionCountForCurrLabware() returns 3 (nun\_96\_fl\_I\_0001: C3, F4, H4) |
| EqualsToSequence(seq) | Determines whether the specified sequence is equal to the current sequence.  Two sequences are considered as being equal, if they have the same count (= [sequence.GetCount()](#sequence)) and if all positions between 1 and count are identical (labwareId and positionId). Parameters [in] seq  The sequence to compare with the current sequence. Return Non-zero if the specified sequence is equal to the current sequence; otherwise zero (0). |
| SetSequenceProperty(  position,  propertyName,  propertyValue) | Sets at the specified sequence position the specified property to the specified value. Parameters [in] position  The one-based sequence position whose property to set (integer).    [in] propertyName  The name of the property whose value to set (string).    [in] propertyValue  The value associated with the specified property (integer, float or string). If the specified property is not found, attempting to set it creates a new property using the specified name. Return None. |
| SetSequencePropertyRange(  startPosition,  endPosition,  propertyName,  propertyValue) | Sets at the specified sequence positions the specified property to the specified value. Parameters [in] startPosition  The one-based sequence start position whose property to set (integer).    [in] endPosition  The one-based sequence end position whose property to set (integer).    [in] propertyName  The name of the property whose value to set (string).    [in] propertyValue  The value associated with the specified property (integer, float or string). If the specified property is not found, attempting to set it creates a new property using the specified name. Return None. |
| GetSequenceProperty(  position,  propertyName) | Gets at the specified sequence position the value associated with the specified property. Parameters [in] position  The one-based sequence position whose property to get (integer).    [in] propertyName  The name of the property whose value to get (string).  If the specified property is not found, attempting to get it throws a 'property not found' exception. Return The value associated with the specified property. If the specified property is not found, attempting to get it throws a 'property not found' exception. |
| RemoveSequenceProperty(  position,  propertyName) | Removes at the specified sequence position the specified property. Parameters [in] position  The one-based sequence position whose property to remove (integer).    [in] propertyName  The name of the property to remove (string).  If the specified property is not found, attempting to remove it throws a 'property not found' exception. Return None. |
| RemoveAllSequenceProperties(position) | Removes at the specified sequence position all properties. Parameters [in] position  The one-based sequence position whose properties to remove (integer). Return None. |

## ``` device ```

| Element function | Description |
| --- | --- |
| Command-specific    Signature:  StepName(guid) | The element functions supported by a `device` object are the executable steps. They are queried at the component represented by the object and therefore are not known until runtime.   Parameter guid  The unique identification of the step data in the configuration file (string).   Return Step-specific (integer, float or string). |
| GetSequence(seqId) | Returns a copy of the deck sequence with the name seqId.   Parameter seqId  The name of the desired deck sequence (string).   Return A `sequence` object, which contains a copy of the desired deck sequence. This property can be empty if the calling `device` object does not contain the desired deck sequence). |
| GetSequenceRef(  seqId,  seqObj) | Gets a reference to the deck sequence with the name seqId.   Parameter seqId  The name of the desired deck sequence (string).    seqObj  A sequence to retrieve a reference to the specified deck sequence (sequence).   Return Non-zero if the desired deck sequence was found; otherwise zero (0). |
| ResetSequence(seqId) | Reloads the original deck sequence with the name seqId from the deck layout file; all indexes, limits and positions are re-initialized. The sequence must exist.   Parameter seqId  The name of the deck sequence to reset (string).    Return  Non-zero if the desired deck sequence was found; otherwise zero (0). |
| CopyResetSequence(  seqId,  seqObj) | Reloads a copy of the original deck sequence with the name seqId from the deck layout file into the sequence object seqObj. All indexes, limits and positions are re-initialized. The sequence must exist. The original deck sequence remains unchanged. Parameter seqId  The name of the desired deck sequence (string).    seqObj  A sequence to retrieve a copy of the specified deck sequence (sequence). Return Non-zero if the desired deck sequence was found; otherwise zero (0). |
| AddLabware(  labId,  cfgFile,  position  [,preloadedLabIdBase]) | Adds the specified labware to the deck layout using deck coordinates.   Parameter labId  The name of the labware item to add (string).    cfgFile  The configuration file name for the labware item to add (string).    position  The position vector (x, y, z, angle) of the labware origin relative to the deck coordinate system (array of floating point numbers). The optional angle defines the rotation of the labware coordinate system about the z-axis (in degrees).  Position[0] = float : x-coord for position  Position[1] = float : y-coord for position  Position[2] = float : z-coord for position  Position[3] = float: angle    preloadedLabIdBase  An optional string that specifies the base name of the preloaded labware on a named template (string). If this parameter is not supplied or the empty string, preloaded labware will not be added to a template. If the labware specified in labId is not a template, this parameter is ignored and the name of the preloaded labware is generated as  preloadedLabIdBase + siteId  where siteId is the name of the site on the template.   Return Non-zero if the function succeeds; otherwise zero (0).   Remark Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| RemoveLabware(labId) | Removes the specified labware from the deck.   Parameter labId  The name of the labware item to remove (string).   Return Non-zero if the function succeeds; otherwise zero (0).   Remark Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| AddContainerToRack(  rackId,  posId  cfgFile,  offset) | Replaces a container on a rectangular pre-loaded rack. Parameter rackId  The name of the rack (labware id) where to replace the container (string, e.g., "SMP\_CAR\_24\_0001").    posId  The name of the position (position id) on the rack where to replace the container (string, e.g., "1").    cfgFile  The configuration file name for the container to replace (string, e.g., "ml\_star\\cup\_15x75.ctr").    offset  The offsets (x, y, z) of the container relative to the container position posId (array of floating point numbers).  offset[0] = float : x-offset for container  offset[1] = float : y- offset for container  offset[2] = float : z- offset for container   Return Non-zero if the function succeeds; otherwise zero (0).   Note Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| AddLabwareToTemplate(  labwareId,  configFile,  templateId,  siteId) | Adds the specified labware to the deck site on the named template.   Parameter labwareId  The name of the labware item to add (string).    configFile  The configuration file name for the labware item to add (string).    templateId  The name of the template where to add the labware item (string).    siteId  The name of the site on the template where to add the labware item (string).   Return Non-zero if the function succeeds; otherwise zero (0).   Note Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| RemoveLabwareFromTemplate(  labwareId,  templateId) | Removes the specified labware from the named template.   Parameter labwareId  The name of the labware item to remove (string).    templateId  The name of the template where to remove the labware item (string).   Return Non-zero if the function succeeds; otherwise zero (0).   Note Manipulations to the deck layout from HSL are not written to the deck layout definition file. |
| IsValidLabwareForCurrentDeckLayout(  labId) | Checks whether the specified labware is valid for the current deck layout.   Parameter labId  The name of the labware item (string).   Return Non-zero if the given labware item is valid for the current deck layout; otherwise zero (0). |
| GetLabwarePosition(  labId,  position  [,posId]) | Obtains the position of the specified labware item from the deck layout using deck coordinates.   Parameter labId  The name of the labware item (string).    position  A reference to an array of variables to retrieve the position (x, y, z, angle) of the specified labware item. The angle defines the rotation of the labware coordinate system about the z-axis (in degrees).  Position[0] = float : x-coord for position  Position[1] =  float : y-coord for position  Position[2] =  float : z-coord for position  Position[3] =  float: angle    posId  An optional name of that position of the specified labware item that should be converted to deck coordinates (string). If this parameter is omitted, it defaults to the name of the first position in the default sequence of the specified labware item.   Return Non-zero if the function succeeds; otherwise zero (0).  An exception if the specified labware is invalid for the current deck layout. |
| GetLabwarePositionEx(  labId,  position  [,posId]) | Obtains the position information of the specified labware item from the deck layout using deck coordinates.   Parameter labId  The name of the labware item (string).    position  A reference to an array of variables to retrieve the position information of the specified labware item.  Position[0] = float : x-coord for position  Position[1] =  float : y-coord for position  Position[2] =  float : z-coord for position  Position[3] =  float: angle  Position[4] =  float: dx, labware extent  Position[5] =  float: dy, labware extent  Position[6] =  float : boundary 1 x-coord  Position[7] =  float : boundary 1 y-coord  Position[8] =  float : boundary 2 x-coord  Position[9] =  float : boundary 2 y-coord  Position[10] =  float : boundary 3 x-coord  Position[11] =  float : boundary 3 y-coord  Position[12] =  float : boundary 4 x-coord  Position[13] =  float : boundary 4 y-coord  Position[14] =  float: x-offset from rack position to container center (if container exists at position)  Position[15] =  float: y-offset from rack position to container center (if container exists at position)  Position[16] =  float: z-base  Position[17] =  float: z-clearance  Position[18] =  float: z-liquid seek (if container exists at position)    posId  An optional name of that position of the specified labware item that should be converted to deck coordinates (string). If this parameter is omitted, it defaults to the name of the first position in the default sequence of the specified labware item.   Return Non-zero if the function succeeds; otherwise zero (0).  An exception if the specified labware is invalid for the current deck layout. |
| GetTemplateLabwareNames(  templateNames,  labwareNames) | The GetTemplateLabwareNames function returns labware names with associated template name.   Parameter templateNames  A reference to an array of variables to retrieve the associated template names.    labwareNames  A reference to an array of variables to retrieve the labware names.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetPositionsLabwareNames(  sequenceObj,  labwareName,  templateSites,  labwareNames,  positionNames) | The GetPositionsLabwareNames function returns template sites with associated labware names or labware names with the associated position names of all positions on the specified labware referenced by the specified sequence.   Parameter sequenceObj  The sequence object (sequence).    labwareName  The labware name (string).    templateSites  A reference to an array of variables to retrieve the associated template sites (strings). If the specified labware doesn't represent a template, the associated template site is empty.    labwareNames  A reference to an array of variables to retrieve the associated labware names (strings).    positionNames  A reference to an array of variables to retrieve the associated position names (strings). If the specified labware represents a template, the associated position name is empty.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetLabwareData(  labId,  propertyKeys,  propertyValues) | The GetLabwareData function returns the property values for the property keys specified via propertyKeys.   Parameter labId  The name of the labware (string).    propertyKeys  A reference to an array of variables containing the property keys.    propertyValues  A reference to an array of variables to retrieve the property values. If the specified labware doesn't support a property key an empty string is returned as the associated property value.   Return Non-zero if the function succeeds; otherwise zero (0). |
| GetBarcodeData(  labwareId,  positionId) | Gets the barcode mask for the specified instance of labware (at the optional position). Parameter labwareId  The name of the labware to get barcode mask (string, e.g., "SMP\_CAR\_24\_0001").    positionId  The name of the position to get barcode mask (string, optional, e.g., "1").  If the value is provided (i.e., not empty), the barcode mask for that position is set. Return The barcode mask for the specified instance of labware (at the optional position) (string, e.g., "E001207326353"). If no barcode mask has been set, the empty string is returned. |
| SetBarcodeData(  labwareId,  positionId,  barcodeData) | Sets barcode mask for the specified instance of labware (at the optional position). Parameter labwareId  The name of the labware to set barcode mask (string, e.g., "SMP\_CAR\_24\_0001").    positionId  The name of the position to set barcode mask (string, optional, e.g., "1").  If the value is provided (i.e., not empty), the barcode mask for that position is set.    barcodeData  The barcode mask to set (string, e.g., " E001207326353"). |
| GetUniqueBarcode(  labwareId,  positionId) | Gets the unique barcode flag for the specified instance of labware (at the optional position). Parameter labwareId  The name of the labware to get the unique barcode flag (string, e.g., "SMP\_CAR\_24\_0001").    positionId  The name of the position to get the unique barcode flag (string, optional, e.g., "1").  If a value is provided (i.e., not empty), the unique barcode flag for that position is set. Return The unique barcode flag for the specified instance of labware (at the optional position) (integer, 0 = not unique or 1 = unique). If the unique barcode flag has not been set, 0 = not unique is returned. |
| SetUniqueBarcode(  labwareId,  positionId,  uniqueBarcode) | Sets the unique barcode flag for the specified instance of labware (at the optional position). Parameter labwareId  The name of the labware to set the unique barcode flag (string, e.g., "SMP\_CAR\_24\_0001").    positionId  The name of the position to set the unique barcode flag (string, optional, e.g., "1").  If a value is provided (i.e., not empty), the unique barcode flag for that position is set.    uniqueBarcode  The unique barcode flag to set (integer, 0 = not unique or 1 = unique). |
| ComputeContainerVolume(  labId,  posId,  height,  deckCoordinates  [,connectedContainers]) | Calculates the volume (in mL) for the container at the specified position and the specified internal height.   Parameter labId  The name of the container (string).    posId  The position of the container (string). If this parameter is the empty string, the first position in the default sequence of the specified labware is taken as the position of the container.    height  The internal height in mm in the container (float).    deckCoordinates  Specifies whether the internal height is measured in deck coordinates or container coordinates (integer, hslTrue or hslFalse).    connectedContainers  An optional flag, that indicates whether to calculate the volume for the connected containers contained in the specified labware (integer, hslTrue or hslFalse, defaults to hslFalse for backward compatibility). If true and the property 'Containers are connected' of the specified labware has been checked, the volume returned is calculated as    volume = positionCount \* volume\_0    where     | volume | = | volume contained in connected containers | | volume\_0 | = | volume contained in the specified container | | positionCount | = | number of positions in the default sequence of the specified labware |    Return The volume (in mL) of the specified container at the specified internal height. |
| AddSequence(  sequenceObj,  initFromCfg,  first,  last,  editable,  cfgFile) | Adds a sequence to the collection holding the editable sequences of the device.   Parameter sequenceObj  The sequence object to add (sequence).    initFromCfg  Reserved for future use (integer; hslTrue or hslFalse, use hslFalse).    first  The first position in the sequence (integer). An integer number, that is greater than or equal to 1 and less than or equal to sequence.GetCount().    last  The last position in the sequence (integer). An integer number, that is greater than or equal to 0 and less than or equal to sequence.GetCount().    editable  Specifies whether sequence editing by the user is enabled (integer; hslTrue or hslFalse).    cfgFile  Reserved for future use (string; use an empty string).   Note: Use `device.RemoveSequences()` to remove sequences previously added by `device.AddSequence()`.   See also `device.AddSequence2()`, `device.EditSequences()`, `sequence.Edit()`, `sequence.Edit2()` |
| AddSequence2(  editedSeqence,  baseSeqence,  editable) | Adds a sequence to the collection holding the editable sequences of the device. After adding all editable sequences, the device element function `device.EditSequences()` can be called to display the Edit Sequence Dialog.   Parameter editedSeqence  The sequence object which contains the edited sequence positions (sequence).  All the sequence positions that are pre-filled in this sequence are initially enable and displayed as highlighted positions on the deck layout in the Edit Sequence Dialog.  After closing the Edit Sequence Dialog, this sequence object contains all the sequence positions that were enabled and highlighted immediately before closing the dialog.    baseSeqence  The sequence object that contains the base sequence positions (sequence).  All the sequence positions of this sequence are available to edit on the deck layout in the Edit Sequence Dialog. Sequence positions that are only part of this sequence (not contained in editedSeqence) are initially disabled and displayed as non-highlighted.  This sequence is never changed by the Edit Sequence Dialog.    editable  Specifies whether sequence editing by the user is enabled (integer; hslTrue or hslFalse).   Remarks Use `device.RemoveSequences()` to remove sequences previously added by `device.AddSequence2()`.   See also `device.AddSequence()`, `device.EditSequences()`, `sequence.Edit()`, `sequence.Edit2()` |
| EditSequences(  title,  prompt,  timeout  [,sound]) | The EditSequences function displays the Edit Sequence Dialog, which shows the deck layout with all the sequence positions of the sequences set by the `device.AddSequence()` or the `device.AddSequence2()` functions.  The Edit Sequence Dialog allows it to enabled/disabled sequence positions on the deck layout in a graphical manner by using the mouse.   Parameter title  The title of the edit sequences dialog box (string).    prompt  The prompt of the edit sequences dialog box (string).    timeout  Specifies the amount of time to wait before the edit sequences dialog box is automatically dismissed without any user intervention (in seconds, non-negative floating-point number).    sound  Specifies the name of the sound file (\*.wav) to play (string; optional).   Remark Manipulations to a sequence from HSL are not written to the deck layout definition file. |
| RemoveSequences( ) | Removes all sequences from the collection holding the editable sequences of the device. |
| GetInstrumentName( ) | Returns the instrument (key) name (string), e.g., 'ML\_STAR'. |
| GetInstrumentViewName( ) | Returns the instrument view name (string), e.g., 'Microlab STAR'. |
| GetDeckLayoutFileName( ) | Returns the absolute deck layout file name (string; can be empty for a device without deck layout). |
| GetCfgValueWithKey(key) | Returns the configuration value for the instrument mapped to a specified key (integer, float, or string).   Parameter key  Specifies the key identifying the configuration value to look up. |
| GetReleaseVersion( ) | Returns the release version for the instrument, e.g., 3.0.0.630 (string). |
| OperatorAssignDev(dev) | The assignment (=) operator sets the device object on the left hand side to a reference of the device on the right hand side of the assignment operator.   Parameter dev  The device on the right hand side of the assignment operator.   Example  ``` device ML_STARRef("", "", hslTrue); device ML_STAR("MyDeckLayout.lay", "ML_STAR", hslTrue); //... ML_STARRef = ML_STAR; ``` |
| IsNullDevice( ) | Returns true if the device is null (i.e., the device is not bound to an instrument); otherwise false. |
| GetDeckLayoutObject([iid]) | Returns the deck layout object associated with this device (object == IDeckLayoutX\*, where X = highest interface index).   Parameter iid  An optional identifier of the requested interface (string, e.g., "{FC399424-0445-45FA-BB89-0F43205BB602}"). |
| GetCommandObject( ) | Returns the command object associated with this device (object == IHxGruCommandRunX\*, where X = highest interface index). |
| GetChildCommandObjects(  instrumentNames,  childCommands) | Gets the child command objects associated with this device.   Parameter instrumentNames  A reference to an array of variables to retrieve the instrument (key) names of the child commands.    childCommands  A reference to an array of objects to retrieve the child commands (object == IHxGruCommandRunX\*, where X = highest interface index). |
| GetChildInstrumentInfo(  instrumentNames,  instrumentViewNames,  instrumentReleaseVersions) | Gets the information about the child instruments associated with this device. Parameter instrumentNames  A reference to an array of variables to retrieve the instrument (key) names of the child commands.    instrumentViewNames  A reference to an array of variables to retrieve the instrument view names of the child commands.    instrumentReleaseVersions  A reference to an array of variables to retrieve the instrument release versions of the child commands. |

## ``` resource ```

| Element function | Description |
| --- | --- |
| Go to [Resource Relevant Data](Scheduler#resource-relevant-data) for more information. | Go to [Resource Relevant Data](Scheduler#resource-relevant-data) for more information. |

## ``` dialog ```

| Element function | Description |
| --- | --- |
| GetInputSize( ) | Returns the input size of the dialog (integer). Since indexes are zero-based, the input size is 1 greater than the largest index. |
| SetInputSize(newSize) | Establishes the input size of an empty or existing dialog; allocates memory if necessary.   Parameter newSize  The new input size (number of input fields, integer). Must be greater than or equal to 0. |
| SetInputField(  index,  prompt,  type  [,default]  [,minimum]  [,maximum]) | Sets the input field at the specified index.   Parameter index  An integer field index that is greater than or equal to 0 and less than the value returned by GetInputSize().    prompt  The input request prompt to display (string).    type  The parameter type specifies the type of the input as follows:     | Name | Value | Meaning | | hslInteger | "i" | The input value is an integer | | hslFloat | "f" | The input value is a float | | hslString | "s" | The input value is a string |     default  The default value (optional; integer, float or string).    minimum  The minimum value (optional; integer or float). Ignored, if type is hslString.    maximum  The maximum value (optional; integer or float). Ignored, if type is hslString. |
| GetInputField(index) | Gets the value of the input field at the specified index.   Parameter index  An integer field index that is greater than or equal to 0 and less than the value returned by GetInputSize().   Return The value of the input field currently at this index. |
| ShowInput(  [title]  [,timeout]  [,type]) | Invokes the modeless input dialog box and returns the dialog box result when done.   Parameter title  The title of the input dialog box (string, optional).  Omit the optional parameter or supply an empty string to use the title currently set in the input dialog box.    timeout  Specifies the amount of time to wait before the input dialog box is automatically dismissed without any user intervention, provided that each field has a value (in seconds, non-negative floating-point number, optional). The default timeout value is hslInfinite.    type  The optional type of the input dialog box is a numeric expression that is the sum (|) of the values specifying the number and type of the buttons to display (integer, optional).    To indicate the buttons displayed in the message box, specify one of the following values.     | Name | Value | Meaning | | hslOKOnly | 0 | Display OK button only | | hslOKCancel | 1 | Display OK and Cancel button (default) |     To indicate the default button, specify one of the following values.     | Name | Value | Meaning | | hslDefButton1 | 0 | The first button is the default button. hslDefButton1 is the default unless hslDefButton2 is specified | | hslDefButton2 | 256 | The second button is the default button |    Return If the function succeeds, one of the following values are returned:     | Name | Value | Meaning | | hslOK | 1 | OK button was selected | | hslCancel | 2 | Cancel button was selected | |
| SetOutput(...) | Sets a variable number of output fields. Overwrites any existing output fields. This element function is similar to the library function Trace(...), except that the output target is not the trace, but the dialog.   Parameter The values to display (integers, floats and strings). |
| ShowOutput(  [title]  [,type]  [,timeout]) | Invokes the modeless output dialog box and returns the dialog box result when done.   Parameter title  The title of the output dialog box (string, optional).  Supply an empty string to use the title currently set in the output dialog box.    type  The optional type of the output dialog box is a numeric expression that is the sum (|) of the values specifying the number and type of the buttons to display and the icon style to use (integer, optional).    To indicate the buttons displayed in the message box, specify one of the following values.     | Name | Value | Meaning | | hslOKOnly | 0 | Display OK button only (default) | | hslOKCancel | 1 | Display OK and Cancel button | | hslAbortRetryIgnore | 2 | Display Abort, Retry and Ignore button | | hslYesNoCancel | 3 | Display Yes, No and Cancel button | | hslYesNo | 4 | Display Yes and No button | | hslRetryCancel | 5 | Display Retry and Cancel button |     To display an icon in the message box, specify one of the following values.     | Name | Value | Meaning | | hslError | 16 | Display Error Message icon | | hslQuestion | 32 | Display Warning Query icon | | hslExclamation | 48 | Display Warning Message icon | | hslInformation | 64 | Display Information Message icon |     To indicate the default button, specify one of the following values.     | Name | Value | Meaning | | hslDefButton1 | 0 | The first button is the default button. hslDefButton1 is the default unless hslDefButton2, or hslDefButton3 is specified | | hslDefButton2 | 256 | The second button is the default button | | hslDefButton3 | 512 | The third button is the default button |     timeout  Specifies the amount of time to wait before the output dialog box is automatically dismissed without any user intervention (in seconds, non-negative floating-point number, optional). The default timeout value is hslInfinite.   Return If the function succeeds, one of the following values are returned:     | Name | Value | Meaning | | hslOK | 1 | OK button was selected | | hslCancel | 2 | Cancel button was selected | | hslAbort | 3 | Abort button was selected | | hslRetry | 4 | Retry button was selected | | hslIgnore | 5 | Ignore button was selected | | hslYes | 6 | Yes button was selected | | hslNo | 7 | No button was selected | |
| PlaySound(sound) | Plays a sound specified by the file name provided or a system event. A system event can be associated with a sound in the registry or in the WIN.INI file.   Parameter sound  A string that specifies the sound to play. If this parameter is empty, any currently playing waveform sound is stopped.  If the sound specifies a file name, it can be relative or absolute. In this case, the file specified is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.   Return If the function succeeds, the return value is non-zero.  If the function fails, the return value is zero (0). || InitCustomDialog(dialogName) | Initializes a custom dialog by its name.   Parameter dialogName  The name of the custom dialog to initialize (string).   Return Non-zero if the function succeeds; otherwise zero (0). |
| ShowCustomDialog([timeout]) | Displays the custom dialog and returns the dialog result when done.   Parameter timeout  (optional) Specifies the amount of time to wait before the dialog is automatically dismissed (in seconds, non-negative floating-point number). Default is hslInfinite.   Return The dialog result code. |
| GetCustomDialogProperty(propertyName) | Gets the value of a property from the custom dialog.   Parameter propertyName  The name of the property to retrieve (string).   Return The property value (integer, float, or string). |
| SetCustomDialogProperty(propertyName, propertyValue) | Sets the value of a property in the custom dialog.   Parameters propertyName  The name of the property to set (string).    propertyValue  The value to set (integer, float, or string). |
| GetCustomDialogArrayProperty(propertyName, arrayRef) | Gets the value of an array property from the custom dialog.   Parameters propertyName  The name of the array property to retrieve (string).    arrayRef  A reference to an array to receive the property values.   Return Non-zero if the function succeeds; otherwise zero (0). |
| SetCustomDialogArrayProperty(propertyName, arrayRef) | Sets the value of an array property in the custom dialog.   Parameters propertyName  The name of the array property to set (string).    arrayRef  A reference to an array containing the property values. |
## ``` timer ```

| Element function | Description |
| --- | --- |
| SetTimer(  dueTime  [,scale]) | Activates the calling timer to be signaled after the specified time interval. Because the timer is automatic, the timer remains signaled until a single thread is released. The system then sets the state of the timer to non-signaled. If no threads are waiting, the state remains signaled until one thread is released. Parameter dueTime  The time at which the timer is signaled (in seconds; non-negative floating-point number).  If dueTime is hslInfinite, the timer will never be signaled.     | Name | Meaning | | hslInfinite | Infinite timeout value |     scale  Indicates whether dueTime should be scaled using the time scale factor, provided the simulation mode is switched on (integer; 0 = don't scale, 1 = scale; defaults to 0 = don't scale). Go to [GetTimeScaleFactor( )](Functions#built-in-library-functions) and [SetTimeScaleFactor( )](Functions#built-in-library-functions) for more information. Return Non-zero if the function succeeds; otherwise zero (0). |
| SetAbsTimer(  YYYY,  MM,  DD,  hh,  mm,  ss) | Activates the calling timer to be signaled at the specified absolute time.   Parameter YYYY  The year the timer should be signaled (integer, range: 1970-2038).    MM  The month the timer should be signaled; January is 1 (integer, range: 1-12).    DD  The day of the month the timer should be signaled (integer, range: 1-31).    hh  The hour the timer should be signaled (integer, no constraint).    mm  The minutes into the hour the timer should be signaled (integer, no constraint).    ss  The seconds into the minute the timer should be signaled (integer, no constraint).   Return Non-zero if the function succeeds; otherwise zero (0). |
| WaitTimer(  [show]  [,isStoppable]) | Waits until the time interval of the calling timer expires (i.e., until the timer is signaled). If the timer has already been signaled, the function returns immediately.   Parameter show  Specifies how the timer is to display (integer; optional). It can be one of the following predefined values:     | Name | Meaning | | hslTrue | Shows the timer (default). | | hslFalse | Hids the timer. |     isStoppable  Specifies whether the timer is stoppable (integer; optional). Use the Stop Timer button on the timer display to stop stoppable timers. If a stoppable timer is stopped, the timer is signaled, releasing all threads waiting for this timer. The parameter can be one of the following predefined values:     | Name | Meaning | | hslTrue | Timer is stoppable. | | hslFalse | Timer is not stoppable (default). |    Remark If a stoppable timer is stopped the timer.[GetElapsedTime()](Data Element Functions#timer) function still returns the elapsed time relative to the timer start event.   Return Non-zero if the function succeeds; otherwise zero (0).  hslAbort if the Stop Timer button on the timer display is selected. |
| GetElapsedTime( ) | Returns the elapsed time relative to the timer start event in seconds as a floating point number with millisecond resolution. |
| RestartTimer( ) | Reactivates the calling timer to be signaled after the time interval supplied in the previous call to SetTimer(dueTime).    Return:  Non-zero if the function succeeds; otherwise zero (0). |
| StopTimer( ) | Stops the timer.    Return:  Nonzero if the function succeeds, otherwise zero. |
| SetTimerViewName(  viewName) | Sets the view name of the timer (used in the timer display).   Parameters viewName  [in] The view name of the timer (string). |
| GetTimerViewName( ) | Returns the view name of the timer (string). |

## ``` event ```

| Element function | Description |
| --- | --- |
| SetEvent( ) | Sets the state of the event to signaled, releasing anyone of the waiting threads. Because the event is automatic, the event will remain signaled until a single thread is released. The system will then set the state of the event to nonsignaled. If no threads are waiting, the state remains signaled until one thread is released.   Return Non-zero if the function succeeds; otherwise zero (0). |
| WaitEvent(timeout) | Waits until the event is signaled. If the event has already been signaled, the function returns immediately.   Parameter timeout  Specifies the amount of time to wait for the event to be signaled (in seconds; non-negative floating-point number).   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout). |

## ``` file ```

| Element function | Description |
| --- | --- |
| Open(  dataSource,  mode  [,commandStr]  [,connectionStr]) | Opens the file data source specified in dataSource (e.g., an ASCII text file, a Microsoft Excel file, a Microsoft Jet database, or a communications resource).    A file object supports the concept of a record set. An instance of a file object holds one command (e.g., a SELECT statement) that is intended to be executed against a data source. The instance sends the command to the database server in the file-Open function and lets the operator retrieve the records in the resulting record set from the database server one at a time.    Note: The Microsoft Jet database engine is inherently case-insensitive. When joining tables, it matches lowercase (abc) to uppercase (ABC), which is preferred in most cases.  However, if the delimiter has been set to the value hslAsciiText before opening the file, the file object supports the concept of a document-based ASCII text file or a communications resource, such as the serial port COM1.    Remark  If not stated anything else, any description of a file function refers to a record set.   Parameter dataSource  The name of the file data source, including a table name for a Microsoft Excel file or a Microsoft Jet database (string).  The name of the file data source can be relative or absolute. The file data source is searched in the following directories in the following sequence:  1) in the current directory  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable.    When creating a new file, and the directory has not been specified explicitly, the file is created in the directory that is listed under the registry key LogFiles.    Use the file-Open function with an empty dataSource to refresh the entire contents of a file object from the file data source by reissuing a command and retrieving the data a second time. Calling the function this way is equivalent to calling the Close and Open functions in succession.    For communications resources, the dataSource parameter must specify the communications port includig an optional string of settings (e.g., "COM1 9600,N,8,1,N,LF").  The optional string is composed of six settings and has the following format: "BBBB,P,D,S,H,F"  Where BBBB is the baud rate, P is the parity, D is the number of data bits, S is the number of stop bits, H is the handshaking (flow control), and F is the data formating. The default value of settings is: "9600,N,8,1,N,N"    The following table lists the valid baud rates:     | Setting | | 110 | | 300 | | 600 | | 1200 | | 2400 | | 4800 | | 9600 (Default) | | 14400 | | 19200 | | 38400 | | 56000 | | 57600 | | 115200 | | 128000 | | 256000 |     Remark  Although 128000 and 256000 are defined, they are not used in the communications driver COMM.DRV.    The following table describes the valid parity values:     | Setting | Description | | E | Even | | M | Mark | | N | None (Default) | | O | Odd | | S | Space |     The following table lists the valid data bit values:     | Setting | | 4 | | 5 | | 6 | | 7 | | 8 (Default) |     The following table lists the valid stop bit values:     | Setting | Description | | 1 | 1 (Default) | | 15 | 1.5 (decimal point omitted) | | 2 | 2 |     Remark  When the structure that contains the configuration information is used to configure the serial chip (Intel 8250), the following restrictions apply to the values specified for the ByteSize and StopBits members: The use of 5 data bits with 2 stop bits is an invalid combination, as is 6, 7, or 8 data bits with 1.5 stop bits.    The following table lists the valid handshaking values:     | Setting | Description | | N | No handshaking (Default). | | ACK/NAK | ACK/NAK handshaking. When this option is enabled, The executor will not transmit again unless an ACK (ASCII 006) is received after transmission of data. If a NAK (ASCII 021) is received, The executor will retransmit the data.  Also, when this option is enabled in combination with a data formating option, The executor will transmit an ACK (ASCII 006) immediately following a data reception. | | RTS/CTS | RTS/CTS (Request To Send/Clear To Send) handshaking. When this option is enabled, The executor will output an RTS (Ready To Send) signal and wait for a CTS (Clear To Send) signal before any data is transmitted. | | XON/XOFF | XON/XOFF handshaking. When this option is enabled, The executor will stop transmission whenever an XOFF (ASCII 019) is received. Transmission will resume after an XON (ASCII 017) is received. | | ACK/RTS | ACK/NAK and RTS/CTS handshaking. | | ACK/XON | ACK/NAK and XON/XOFF handshaking. | | RTS/XON | RTS/CTS and XON/XOFF handshaking. |     The following table lists the valid data formating values:     | Setting | Description | | N | No data formating (Default). | | CR | When this option is enabled, The executor will transmit a carriage return (ASCII 013) immediately following a data transmission and remove a carriage return immediately following a data reception. | | LF | When this option is enabled, The executor will transmit a line feed (ASCII 010) immediately following a data transmission and remove a line feed immediately following a data reception. | | CR/LF | When this option is enabled, The executor will transmit a carriage return line feed pair (ASCII 013 010) immediately following a data transmission and remove a carriage return line feed pair immediately following a data reception. | | STX | When this option is enabled, The executor will transmit a STX (ASCII 002) character before transmitting the data and remove a STX immediately preceding a data reception. | | ETX | When this option is enabled, The executor will transmit an ETX (ASCII 003) character immediately following a data transmission and remove an ETX immediately following a data reception. | | STX/ ETX | When this option is enabled, The executor will transmit a STX (ASCII 002) character before transmitting the data and an ETX (ASCII 003) character immediately following a data transmission, and remove a STX immediately preceding a data reception and remove an ETX immediately following a data reception. | | (\ppp)\*:(\sss)\* | When this option is enabled, The executor will transmit the characters ASCII ppp\* before transmitting the data and the characters ASCII sss\* immediately following a data transmission, and remove the characters ASCII ppp\* immediately preceding a data reception and remove the characters ASCII sss\* immediately following a data reception. The asterik operator \*, following a regular expression, forms a new regular expression that matches an arbitrary number (zero or more) of adjacent occurences of the first regular expression. The parentheses set the priority of the asterik operator. Because no characters are used to delimit this data formating option, remove any whitespace that should not be included into the data formating value.    Examples:     | \065\065:\066\066 | prefix AA, suffix BB | | \065\065:\066 | prefix AA, suffix B | | :\066\066 | no prefix, suffix BB | | \065\065: | prefix AA, no suffix | |     mode  The parameter mode specifies the access mode to the data source as follows (string):     | Name | Value | Meaning | | hslRead | "r" | Opens the file data source for reading.The file data source must exist. | | hslWrite | "w" | Opens the file data source for writing. If the file data source does not exist, a new file data source is created. If the file data source already exists, and the provider supports DELETE, its contents is deleted. | | hslAppend | "a" | Opens the file data source for writing. If the file data source does not exist, a new file data source is created. |     Remark  A data source can only be open in one mode at a time. The first user to open the data source determines the access mode used while the data source is open.    commandStr  Defines a specific command intend to execute against the file data source (string, optional).  The default command string used by HSL for the OLE DB Provider for Microsoft Jet has the form:     ``` "SELECT * FROM [tableName]" ```     where    `tableName =` the table name of the file data source    connectionStr  Defines the connection string used to establish a connection to a data source (string, optional).  The default connection string used by HSL for the OLE DB Provider for Microsoft Jet has the form:    `"Provider=Microsoft.Jet.OLEDB.4.0;Data Source= databaseName;`properties`;"`    where    `databaseName =` the path to the file data source supplied in the file.Open function, and properties =  Extended Properties=Excel 8.0 for Microsoft Excel files (.xls),  Extended Properties=Text for Text files (.txt,.csv,.tab,.asc), and  empty for Microsoft Jet databases (.mdb).    Remark  The parameters commandStr and connectionStr are ignored if the file represents a document-based ASCII text file or a communications resource (e.g., if the delimiter has been set to the value hslAsciiText before opening the file).   Return Non-zero if the function succeeds; otherwise zero (0). |
| SetDelimiter(delimiter) | Sets the delimiter to read fields from the file data source.   Parameter delimiter  One delimiter character (string).  Can be set to one of the following values:     | Name | Value | Meaning | | hslCSVDelimited | "," | Fields in the file data source are delimited by commas (default). | | hslTabDelimited | "\t" | Fields in the file data source are delimited by tabs. | | hslFixedLength | "" | Fields in the text file are of a fixed width. | |  | "\*" | Fields in the file data source are delimited by asterisks. The asterisk can be substituted by any character except the double quotation mark ("). | | hslAsciiText | "\n" | Fields in the file data source are delimited by newline characters. |    Remarks Schema manipulation, as setting the delimiter, can only be done if the data source is opened in write or append mode.    Use the delimiter value hslAsciiText to specify that the file represents a document-based ASCII text file or a communications resource. |
| SetExtendedProperties(  extendedProperties) | Sets the specified additional extended properties in the default connection string. The additional extended properties are in a delimited text format that uses the semicolon (;) as delimiter, e.g "HDR=NO" or "HDR=NO;IMEX=1". The additional extended properties are ignored if a user-defined connection string is supplied in the Open function. |
| ReadString( ) | Reads the next record from the file data source as string-valued data. Row data, but no schema data, is saved to the string. After calling ReadString, the next unread record becomes the current record. If there are no more records, the Eof property is set to hslTrue.   Return The contents of the next field in the file data source as string-valued data (string). A run time error in case of an error. |
| WriteString(string) | Writes a string to the end of the file data source. After calling the WriteString function, the new record becomes the current record.   Parameter string  The string to be written.   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout for a communications resource). |
| Seek( numRows  [,start]  [,criteria]) | Repositions the cursor in a file object. The function permits random access to a row of a file object by moving the current cursor by a specified number of rows. No data is read. If a file object is opened, the cursor is positioned on the first row. Calling Seek(0, hslFirst) has the same effect.   Parameter numRows  Number of rows to move the current cursor (signed integer).    Remark  The parameter numRows must be unsigned if the file represents a document-based ASCII text file, e.g., if the delimiter has been set to the value hslAsciiText before opening the file (forward-only cursor).    start  The optional parameter start specifies the starting row as follows (integer):     | Name | Value | Meaning | | hslCurrent | 0 | Starts at the current row (default) | | hslFirst | 1 | Starts at the first row | | hslLast | 2 | Starts at the last row |     criteria  The optional parameter criteria is a string value that contains a statement specifying the column name, comparison operator, and value to use in the search.   Return - If the file represents a record set :  The row number of the new cursor position if the requested position is allowed; otherwise 0.  If Seek does not find the desired row, the row is not positioned at BOF or EOF respectively.  - If the file represents a document-based ASCII text file:  Non-zero if the desired position is allowed; otherwise zero (0).  - If the file represents a communications resource:  Always zero (0).   Remarks Only a single-column name can be specified in criteria.  The comparison operator in criteria can be ">" (greater than), "<" (less than), "=" (equal), ">=" (greater than or equal), "<=" (less than or equal), "<>" (not equal), or "like" (pattern matching).  The value in criteria can be a string or a number. String values are delimited with single quotes or "#" (number sign) marks (for example, "state = 'WA'" or "state = #WA#").  If the comparison operator is "like", the string value may contain an asterisk (\*) to find one or more occurrences of any character or substring. For example, "state like 'M\*'" matches Maine and Massachusetts. Use leading and trailing asterisks to find a substring contained within the values. For example, "state like '\*as\*'" matches Alaska, Arkansas, and Massachusetts.  Use asterisks only at the end of a criteria string, or together at both the beginning and end of a criteria string, as shown above. The asterisk cannot be used as a leading wildcard ('\*str'), or embedded wildcard ('s\*r'). This will cause an error.    The parameter criteria is ignored if the file represents a document-based ASCII text file (e.g., if the delimiter has been set to the value hslAsciiText before opening the file).    A file that represents a communications resource cannot be seeked. |
| Eof( ) | Indicates that the current record position is after the last record.   Return Non-zero if the current record position is after the last record; otherwise zero (0). |
| Close( ) | Closes the file data source.   Return Zero (0) if the function succeeds; otherwise non-zero. |
| AddField(  field,  variableObj,  type  [,width]) | Adds a new field to a record definition and binds the field to a variable object.   Parameter field  A variable that represents a single field name or a (one-based) ordinal position number (variable).    variableObj  A reference to the variable object whose value is bound in a call to the file-ReadRecord function (variable).    type  The parameter type specifies the type of field as follows:     | Name | Value | Meaning | | hslInteger | "i" | The input value is an integer | | hslFloat | "f" | The input value is a float | | hslString | "s" | The input value is a string |     width  An optional integer value that specifies the width of the field.   Return Non-zero if the function succeeds; otherwise zero (0).   Remarks Schema manipulation, as adding new columns to a table, can only be done if the data source is opened in write or append mode.    The only one field definition for a file that represents a document-based ASCII text file or a communications resource must have the following format:     | field | variableObj | type | width | | 1 | name | hslString | ignored | |
| RemoveFields( ) | Removes all fields from a record definition. |
| ReadRecord() | Reads the next record from the file object and binds the values to the variable objects specified in the record definition. After calling ReadRecord, the next unread record becomes the current record, or the Eof property is set to hslTrue if there are no more records.   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout for a communications resource).   Remark The only one field definition for a file that represents a document-based ASCII text file or a communications resource must have the following format:     | field | variableObj | type | width | | 1 | name | hslString | ignored | |
| WriteRecord( ) | Adds a new record to the file object. The record is initialized with the values of the variable objects specified in the record definition. After calling the WriteRecord function, the new record becomes the current record.   Return Non-zero if the function succeeds; otherwise zero (0; e.g., timeout for a communications resource).   Remark The only one field definition for a file that represents a document-based ASCII text file or a communications resource must have the following format:     | field | variableObj | type | width | | 1 | name | hslString | ignored | |
| UpdateRecord( ) | Updates the current record of the file object with the values of the variable objects specified in the record definition. The current record remains current after calling the UpdateRecord function. The provider must support UPDATE.   Return Non-zero if the function succeeds; otherwise zero (0).   Remark A file that represents a document-based ASCII text file or a communications resource is not updatable. |

## ``` string ```

| Element function | Description |
| --- | --- |
| SpanExcluding(str) | Use this function to search the string for the first occurrence of any character in the specified set str. SpanExcluding extracts and returns all characters preceding the first occurrence of a character from str (in other words, the character from str and all characters following it in the string, are not returned). If no character from str is found in the string, then SpanExcluding returns the entire string.   Parameter str  A string interpreted as a set of characters.   Return A substring that contains characters in the string that are not in str, beginning with the first character in the string and ending with the first character found in the string that is also in str (that is, starting with the first character in the string and up to but excluding the first character in the string that is found str). It returns the entire string if no character in str is found in the string. |
| Find(str) | Searches this string for the first match of a substring.   Parameter str  A substring to search for.   Return The zero-based index of the first character in this string object that matches the requested substring or characters; -1 if the substring is not found. |
| Left(count) | Extracts the first (that is, leftmost) count characters from this string object and returns a copy of the extracted substring. If count exceeds the string length, then the entire string is extracted.   Parameter count  The number of characters to extract from this string object (unsigned integer).   Return A string object containing a copy of the specified range of characters. The returned string object can be empty. |
| Mid(first, count) | Extracts a substring of length count characters from this string object, starting at position first (zero-based). The function returns a copy of the extracted substring.   Parameter first  The zero-based index of the first character in this string object to include in the extracted substring (unsigned integer).    count  The number of characters to extract from this string object (unsigned integer).   Return A string object that contains a copy of the specified range of characters. The returned string object can be empty. |
| Right(count) | Extracts the last (that is, rightmost) count characters from this string object and returns a copy of the extracted substring. If count exceeds the string length, then the entire string is extracted.   Parameter count  The number of characters to extract from this string object. (unsigned integer).   Return A string object that contains a copy of the specified range of characters. The returned string object can be empty. |
| GetLength( ) | Returns the number of characters in a string object (without `'\0'`). |
| MakeUpper( ) | Converts this string object to an uppercase string.   Return This string object converted to an uppercase string. |
| MakeLower( ) | Converts this string object to a lowercase string.   Return This string object converted to a lowercase string. |
| Compare(str) | Compares this string object with another string str.   Parameter str  The other string used for comparison.   Return   0, if the calling string object is equal to str  < 0, if the calling string object is less than str  > 0, if the calling string object is greater than str |
| Operator+(str) | The concatenation operator + joins two strings and returns a string object.   Parameter str  String object to concatenate.   Return The calling string object. |
| OperatorAssignStr(str) | The assignment (=) operator reinitializes an existing `string` object with new data.   Parameter str  The string to copy into this `string` object.   Example  ``` string s1, s2; //... s1 = s2; ``` |

## ``` type id[] type :     variable     squence     string     dialog     timer     event     file ```

| Element function | Description |
| --- | --- |
| GetSize( ) | Returns the size of the array (integer). Since indexes are zero-based, the size is 1 greater than the largest index. |
| SetSize(newSize) | Establishes the size of an empty or existing array; allocates memory if necessary.   Parameter newSize  The new array size (number of elements, integer). Must be greater than or equal to 0. |
| SetAt(index, newElement) | Sets the value for a specified index; array not allowed to grow.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().    newElement  The new element value to store at the specified position (`type`). |
| InsertElementAt(  index,  newElement) | Inserts an element at a specified index.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().    newElement  The new element to insert at the specified index (type). |
| RemoveElementAt(index) | Removes an element at a specified index. All elements above the removed element are shifted down.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize(). |
| GetAt(index) | Returns the value at a specified index.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().   Return The array element currently at this index (`type`). |
| ElementAt(index) | Returns a temporary reference to the element pointer within the array.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().   Return A reference to the array element currently at this index (`type&`). |
| AddAsLast(newElement) | Adds a new element to the end of an array, growing the array by 1.   Parameter newElement  The element to add to this array (`type`).   Return The index of the added element (integer). |
| OperatorAssignArr(arr) | Copies another array to the array; grows the array if necessary.   Parameter arr  The other array.   Example  ``` variable arr1[], arr2[]; //... arr1 = arr2; ``` |
| Operator[ ](#)(index) | Sets or gets the element at the specified index.   Parameter index  An integer index that is greater than or equal to 0 and less than the value returned by GetSize().   Return The array element currently at this index (`type`). |

## ``` error ```

| Element function | Description |
| --- | --- |
| GetId( ) | Returns a numeric value that specifies an error. |
| SetId(num) | Sets a numeric value that specifies an error.   Parameter num  A numeric value that specifies an error (integer). |
| GetDescription( ) | Returns a descriptive string associated with an error. |
| SetDescription(desc) | Sets a descriptive string associated with an error.   Parameter desc  A descriptive string associated with an error (string). |
| GetData( ) | Retrieves the data stored in the error object.   Return The data stored in the error object (array of variables). |
| SetData(data) | Sets the data to store in the error object.   Parameter data  The data to store in the error object (array of variables). |
| Raise(  [num]  [,desc]  [,helpFileName]) | Generates a run-time error that is traced automatically.   Parameter num  A numeric value that specifies the error (integer, must not be zero).    desc  A descriptive string associated with the error (string).    helpFileName  The name of the help file that describes the error (string).   Remark Use the Raise function without parameters to re-throw the current error. |
| Clear( ) | Clears all property settings of the err object. |

## ``` object ```

| Element function | Description |
| --- | --- |
| CreateObject(  progId  [, withEvents]) | Creates and returns a reference to an Automation object.   Parameter progId  The program identifier of the application providing the object (string).    withEvents  Specifies that the object is an object variable used to respond to events triggered by an Automation object (integer, hslTrue or hslFalse).   Return Non-zero if the function succeeds; otherwise zero (0).   Remarks  1. Two basic sets of registry entries for each automation    object fall under the CLSID key, the TypeLib key, and the ProgID key.    These entries are necessary for each separate object CLSID. 2. Before calling this function, release any reference    to an already created Automation object by a call to the [ReleaseObject](Data Element Functions#object)    function. 3. HSL does not support events having in/out    or out parameters (i.e., event    is ignored).    Example  ``` // declare objects object outlook; object mail; variable withEvents(hslTrue);  // create object outlook.CreateObject("Outlook.Application", withEvents);  // use objects mail = outlook.CreateItem(outlook.olMailItem); mail.To = "bandenmatten@hamilton.ch"; mail.Subject = "Subject of mail message"; mail.Body = "Body of mail message"; mail.Send();  // release objects (only needed in special situations -> see ReleaseObject function) mail.ReleaseObject(); outlook.ReleaseObject();  // define event handler function outlook_ItemSend(object item, variable cancel) {     // write code to handle event here } ``` |
| ReleaseObject( ) | Releases the reference to this Automation object.   Return Non-zero if the function succeeds; otherwise zero (0).   Remarks  * Objects in HSL are automatically released when   there is no longer any reference to them (e.g. when leaving a local scope). * Explicit calling of the ReleaseObject is needed   in special cases:    - Before a new instance is created on the same object by using the   [CreateObject](#object), [GetObject](#object)   or [GetObject2](#object) function.    - In case the object is declared at global scope, ReleaseObject should   be called during cleanup or dispose. |
| IsNull( ) | Returns true if the object is null (i.e., the object is not bound to an Automation object); otherwise false. |
| GetObject(  interfaceName,  obj)    GetObject2(  interfaceId,  obj) | Returns a reference to the specified interface on this object.   Parameter interfaceName  Name of the requested interface (string, e.g., "IEditDeckLayout6").    interfaceId  Identifier of the requested interface (string, e.g., "{FC399424-0445-45FA-BB89-0F43205BB602}").    obj  A reference to an object to retrieve the specified interface on this object.   Return Non-zero if the function succeeds; otherwise zero (0).   Remarks  1. Two basic sets of registry entries for each automation    object fall under the CLSID key, the TypeLib key, and the ProgID key.    These entries are necessary for each separate object CLSID. 2. Before calling this function, release any reference    to an already created Automation object by a call to the [ReleaseObject](Data Element Functions#object)    function.    Example  ``` // declare objects object pars; object parsPersist;  // create object pars.CreateObject("HXPARAMSLib.HxPars");  // get reference to IHxParsPersist interface pars.GetObject("IHxParsPersist", parsPersist);  // use object through IHxParsPersist interface // ...  // release objects (only needed in special situations -> see ReleaseObject function) pars.ReleaseObject(); parsPersist.ReleaseObject(); ``` |
| EnumNext(nextItem) | Retrieves the next item in the enumeration sequence.   Parameter nextItem  A reference to a variable or object to retrieve the next item in the enumeration sequence (variable or object).   Return 1 if a subsequent item exists in the enumeration sequence; otherwise 0.   Remarks To allow to enumerate the number of items of a specified type that an object maintains, HSL provides a set of enumeration functions.  To use these enumeration functions, the client asks an object that maintains a collection of items to create an enumerator object. By repeatedly calling the function EnumNext, the client gets successive references to each item in the collection.   Example  ``` object fso; object folder; object files; object enumerator; object item;  // create file system object fso.CreateObject("Scripting.FileSystemObject");  // get folder C:\Temp folder = fso.GetFolder("C:\\Temp");  // get files collection from folder C:\Temp files = folder.Files;  // get enumerator from files collection enumerator = files._NewEnum;  // iterate through files collection while (enumerator.EnumNext(item)) {     Trace(item.Name);     item.ReleaseObject(); } ``` |
| EnumReset() | Resets the enumeration sequence to the beginning. |
| OperatorAssignObj(obj) | The assignment (=) assigns another object to this object.   Parameter obj  The object that should be assigned to this object. |