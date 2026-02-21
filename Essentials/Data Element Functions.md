# Data Element Functions

Objects in HSL can have **data elements** (values) and **element functions** (methods). This page describes how to access and call them.

---

## Data Elements

Objects of the type `device` have data elements in addition to pre-defined element functions.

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

The access consists of the device object name, followed by a period (`.`), followed by the sequence name.

**Rules:**
- The second name must be a data element of the first object's type
- A data element can only be accessed if the object declaration is accessible within the current scope

**Example:**
```csharp
device Ml_Star("SystemDeckLayout.lay", "ML_STAR", hslTrue);
sequence s;
s = Ml_Star.Plate1;    // access Plate1 sequence from device
```

---

## Element Function Calls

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

**Example:**
```csharp
string s;
s = "Hello World";
variable len;
len = s.GetLength();   // call GetLength() element function on string
```
