# Using Automation

When using Automation, components are integrated
in an HSL method in a way that appears seamless. Working with objects
through Automation is similar to working with objects in HSL itself in
that users set and retrieve the objects properties and apply its functions.

To use Automation in HSL:

1. refer to the components object library.
2. Create an instance of a class that defines an object in the components
   object library by using its [[CreateObject()|Reference/Built-In Element Functions#createobject]] function
   and assign it to an object variable.

   Example:

```csharp
   // declare objects
   object outlook;
   object mail;
   ```

```csharp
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
   using its [[ReleaseObject()|Reference/Built-In Element Functions#releaseobject]] function.  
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
* The created objects are automatically released in HSL when the last object reference runs out of scope. Explicit release is only needed in special situations (see [[ReleaseObject()|Reference/Built-In Element Functions#releaseobject]] function).

---

## Working with Events

HSL can automatically handle asynchronous notifications from Automation objects through events if the Automation server uses the connection point method for event notification. HSL makes it easy to develop methods that can handle these notifications. HSL reads the component type library and automatically connects to the default outgoing dispatch interface.

To intercept the events launched by an Automation component in HSL, perform these steps:

1.) Consult the components object library.

2.) Create an instance of a class that defines an object in the components object library by using its [[CreateObject()|Reference/Built-In Element Functions#createobject]] function and assign it to an object variable. Set the value of the parameter `withEvents` to `hslTrue`.

```csharp
// declare objects
variable withEvents(hslTrue);
object outlook;
```

```csharp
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