An HSL library consists of three groups of files:

### HSL source files

 - [HSL source file(s)](#hsl-source-files) (mandatory; file extensions hsl, hs\_, sub)

 - [Help files](#help-files) (optional; file extensions cnt, hlp)

 - [Bitmap files](#bitmap-files) (optional; file extension bmp)

The structure of an HSL source file, for example MyLibrary.hsl, should look like this:
```csharp
//--------------------------------------------------------------------------------------------------------------------------------------

// Place a unique and predictable (internal) include guard around the contents of each HSL

// source file.

//--------------------------------------------------------------------------------------------------------------------------------------


#ifndef __MyLibrary_hsl__
#define __MyLibrary_hsl__ 1


//--------------------------------------------------------------------------------------------------------------------------------------

// To have full support of the HSL Method Editor for programming low level instrument steps,

// we declare a device in the develop version of the library. The name of the device must

// be the key name of an instrument registered in the System Registry (e.g. ML\_STAR,

// ML\_SWAP420).

// The declaration of the device must be deactivated in the release version of the library.

//--------------------------------------------------------------------------------------------------------------------------------------

//device ML_STAR;

//--------------------------------------------------------------------------------------------------------------------------------------

// The Parser constant HSL\_RUNTIME will always be defined at run-time, but not at edit-time.

// So parsing at edit-time can be sped up by using the predefined constant HSL\_RUNTIME

// as follows.

//

// Split the HSL library into two sections. The first section defines the public library functions

// with an empty implementation. The second section provides the implementation of all

// functions defined in the first section. The implementation being used at edit- and at

// run-time respectively is controlled by the predefined constant HSL\_RUNTIME.

//

// To have full support of the HSL Method Editor for syntax checking, we define

// the Parser constant HSL\_RUNTIME in the develop version of the library. The definition

// of the Parser constant HSL\_RUNTIME must be deactivated in the release version

// of the library.

//--------------------------------------------------------------------------------------------------------------------------------------

//#define HSL_RUNTIME 1

//--------------------------------------------------------------------------------------------------------------------------------------

// Section 1 : Interface of MyLibrary

//--------------------------------------------------------------------------------------------------------------------------------------

#ifndef HSL_RUNTIME // Parser constant, always defined at run-time, but not at edit-time.


//--------------------------------------------------------------------------------------------------------------------------------------

// The HSL language provides a single global namespace. This can cause problems with global name

// clashes. A namespace is a declarative region that attaches an additional identifier to any names

// declared inside it. The additional identifier makes it less likely that a name will conflict with names

// declared elsewhere in the program.

// Therefore, place a unique namespace around the contents of each HSL source file.

//--------------------------------------------------------------------------------------------------------------------------------------

namespace MyNamespace            // This will prevent clashing of variable and function names across libraries.
{
    function MyFunction( // Interface function definition with an empty implementation.
        device& ML_STAR,
        sequence& aSequence,
        variable& aVariable)
    {}
}
#endif // HSL_RUNTIME


//--------------------------------------------------------------------------------------------------------------------------------------

// Section 2 : Implementation of MyLibrary

//--------------------------------------------------------------------------------------------------------------------------------------


#ifdef HSL_RUNTIME               // Parser constant, always defined at run-time, but not at edit-time.
namespace MyNamespace            // This will prevent clashing of variable and function names across libraries.
{
    function MyFunction( // Interface function definition and implementation.
    device& ML_STAR,
    sequence& aSequence,
    variable& aVariable)
    {
        //...

        ML_STAR.Aspirate(); // Low level step reference.

        //...
    }
    
    static function HelperFunc1( // Static helper Function, not exported to the Method Editor.
        device& ML_STAR,
        sequence& aSequence,
        variable& aVariable)
    {
        //...

        ML_STAR.Aspirate(); // Low level step reference.

        //...
    }
}
#endif // HSL_RUNTIME
#endif // __MyLibrary_hsl__
```

### Help Files

To provide help for an HSL Library, create the following files:

 - a [topic file](#topic-file) using Microsoft Word for example (file extension rtf)

 - a [project file](#project-file) using Microsoft Help Workshop (file extension hpj)

 - a [contents file](#contents-file) using Microsoft Help Workshop (file extension cnt)
with a three-letter language string:

 - Deu  German

 - Enu  English

 - Esn  Spanish

 - Fra  French

 - Ita  Italian

### Topic File

The topic file (MyLibraryEnu.rtf in the example), written in a word processor or text editor that can handle rich text format, should resemble the template below. Each function exported from the HSL source file should have a topic ID (# footnote) and an index (K footnote) in the topic file. The topic ID and the index must be the (unqualified) name of the function exported from the HSL source file.

Topic file template:
```
# $ K
```
![](../image/HSLArrLib.bmp)
```
MyLibrary
```
MyLibrary, in the namespace MyNamespace, provides the following functions:

`[MyFunction](Writing Libraries#myfunction)`

| Function | Description |
| MyFunction(   device& ML\_STAR,   sequence& aSequence,   variable& aVariable) | MyFunction does ...      Parameter:  ML\_STAR  The pipetting device (a Microlab STAR).    aSequence  A sequence.    aSequence  A variable (integer, string, or float).    Return:  MyFunction returns ... |
```
# MyLibrary

$ MyLibrary

K MyLibrary

# MyFunction

K MyFunction
```
### Project File

The project file (MyLibraryEnu.hpj in the example), written in the Microsoft Help Workshop or a text editor, should resemble the template below.

Project file template:
```
[OPTIONS]

LCID=0x409 0x0 0x0 ; English (United States)

REPORT=Yes

CONTENTS=MyLibrary

TITLE=MyLibrary

HLP=MyLibraryEnu.hlp

[FILES]

MyLibraryEnu.rtf

[MAP]

[WINDOWS]

Main="",,28676,,,f2

[CONFIG]

BrowseButtons()
```
### Contents File

The contents file (MyLibraryEnu.cnt in the example), written in the Microsoft Help Workshop or a text editor, should resemble the template below.

Contents file template:
```
:Base MyLibraryEnu.hlp

1 My Library

2 Functions

3 MyFunction= MyFunction
```
Compiling the Help File

To get the help file MyLibraryEnu.hlp, the project file must be compiled in the Microsoft Help Workshop (refer to the Appendix).

### Bitmap files

Each library can have its own bitmap (width = 32 pixels, height = 32 pixels). The name of the library's bitmap file (MyLibrary.bmp in the example) must be the name of the library.

Each individual function inside a library can also have its own bitmap (width = 32 pixels, height = 32 pixels). The name of the functions bitmap file must be the name of the library followed by a period (.) and the name of the function (MyLibrary.MyFunction.bmp in the example).

Bitmap file template:

![](../image/HSLArrLib.bmp)

Release files

To use the library in the Method Editor, the following release files should be located in the HAMILTON Library directory:

 - MyLibrary.hsl

 - MyLibraryEnu.cnt

 - MyLibraryEnu.hlp

 - MyLibrary.bmp

 - MyLibrary.MyFunction.bmp

### Appendix

To create library help files, go to the  [Microsoft Technical Support web site](http://support.microsoft.com/download/support/mslfiles/hcwsetup.exe) and download and install Microsoft Help Workshop.

---

## Design Guidelines

### Function and Parameter Limits

- Limit sub-methods to a **maximum of 8 input/output parameters**
- Limit sub-method libraries to **20 functions maximum**
- Annotate sub-methods with descriptions including acceptable input ranges and expected output values

### Return Values

Sub-method libraries should include a return value to indicate success/failure:
- Use a **Boolean** value for simple success/fail indication
- Use an **error code** value for device command functions

### Naming Sub-Methods

- Use **Pascal case** (no spaces, capitalize each word)
- Use no more than **four words** to keep names concise
- Avoid underscores unless needed to control sort order in editors

```csharp
// Good examples
TransferSamples
InitializeDevice
ValidateBarcode

// Controlling sort order with underscore prefix
_01_Initialize
_02_LoadSamples
_03_Process
```

### Tracing Function Execution

All sub-methods should trace their start and end. Include this pattern in every sub-method:

**At the start of the sub-method:**
```csharp
Trace("========================================");
Trace("Starting: MyFunctionName");
Trace("========================================");
```

**At the end of the sub-method:**
```csharp
Trace("========================================");
Trace("Completed: MyFunctionName");
Trace("========================================");
```

### Library Usage Guidelines

- Use default libraries included with the software first
- Use Application Software (ASW) and Hamilton Standard Language (HSL) Extension libraries when additional functionality is needed
- Avoid personal or custom libraries; consult colleagues to add missing features to official libraries
- Avoid libraries that require separate installers when possible (complicates method sharing)
- Avoid libraries that deviate from Vector development environment (batch files, Python scripts, Excel VBA) unless absolutely necessary; document thoroughly if used


# Guide to Setting Up COM Libraries in Visual Studio

This topic is somewhat multilayered, as there are a few options, but I’ll guide you through the basic setup in Visual Studio:
---

## Step 1: Install .NET Components

In Visual Studio, ensure you have the .NET components installed and are running .NET Framework 4.8 or above. If you’re unsure what packages are installed, follow these steps:

1. Open Visual Studio and select **Continue without code**:
    
<img width="1035" height="702" alt="image" src="image/60856d54-229d-4d09-a4dd-344dfa5fd725.png" />


2. Go to **Tools → Get Tools and Features…**:
    
<img width="1035" height="634" alt="image" src="image/eddd20ec-956f-4039-8260-2d2e972d2e24.png" />

3. Ensure that **.NET desktop development** is installed, and install it if not:
    
<img width="1035" height="579" alt="image" src="image/dff7d005-28a6-4d1d-beed-a30ccc3f6369.png" />


---

## Step 2: Create a New Project

1. Open Visual Studio and create a new project:
    
<img width="1035" height="697" alt="image" src="image/d0be0170-17db-44b4-addf-05fe95940f90.png" />

2. Select the **.NET Class Library** template. Ensure you select **C#** if you intend to use it, rather than Visual Basic:
   
<img width="1035" height="688" alt="image" src="image/76e540f7-a3a0-486c-a870-66a6baa2ad38.png" />


3. Use a framework version of 4.8 or above to access features such as threading and efficiency improvements. Choose a **unique project name** to avoid conflicts. For instance, instead of "PlottingLibrary," use something like "HSLPlotLib":
   
<img width="1035" height="697" alt="image" src="image/3b2b0f75-d3d7-4a47-a72c-1bbc9f3666d3.png" />


**WARNING:** Ensure your project name is unique, and no copies with the same name exist on your local system. Subsequent steps may overwrite anything with the same name.

---

## Step 3: Add Example C# Code

Here’s an example of C# code that explicitly defines a GUID and ProgID. These identifiers must be unique to your system and will be used later in Venus.

```csharp
using System;
using System.Runtime.InteropServices;

namespace ExampleCOMLibrary
{
    // Explicitly assign a GUID and ProgID
    [Guid("12345678-ABCD-1234-EFAB-1234567890AB")]
    [ProgId("ExampleCOMLibrary.AlphabetConverter")]
    [ComVisible(true)]
    public class AlphabetConverter
    {
        // Public method exposed via COM to return a letter's position in the alphabet
        public int GetLetterPosition(string letter)
        {
            if (string.IsNullOrEmpty(letter) || letter.Length != 1 || !char.IsLetter(letter[0]))
            {
                throw new ArgumentException("Input must be a single letter.");
            }

            char uppercaseLetter = char.ToUpper(letter[0]);
            return uppercaseLetter - 'A' + 1;
        }
    }
}
 ```
Use an online GUID generator, like [https://www.guidgenerator.com](https://www.guidgenerator.com) to generate a unique GUID.

---

## Step 4: Build the Solution

1. Build the solution. By default, your `.dll` will be located in the `bin → Debug → net48` folder of your project.

2. If you use dependencies from NuGet, they’ll be listed here. Consider using the `ILMerge` and `ILMerge.MSBuild.Task` NuGet packages to create a single `.dll` with all dependencies included.

---

## Step 5: Register the DLL

We need to register the DLL in Windows so it can be used by multiple processes.

**WARNING:** Ensure your GUID and ProgID are unique and no duplicates exist on your local system. This will overwrite anything with the same name.

1. Use the **Global Assembly Cache (GAC)** for registration. This allows your object to be shared across processes.

2. Run `RegAsm.exe` (for 32-bit applications) from the following path:
    ```
    C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe
    ```

3. Register your DLL using the following command (run Command Prompt as Administrator):
    ```
    "C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe" /codebase "C:\Path\To\Your\DLL\PlotLibrary.dll"
    ```

Once registered, the code can be used immediately. If you update the `.dll`, you don’t need to re-register it as long as the file path remains unchanged.

**To Unregister:**
If needed, you can unregister the DLL using:

    
    "C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe" /codebase /unregister "C:\Path\To\Your\DLL\PlotLibrary.dll"
    

---

## Step 6: Call the COM Object from Venus

Define the COM object from the DLL in Venus. Below is an example HSL code snippet:

```hsl
namespace hslAlphabet
{
    // Object in Venus to define the COM object
    object comObject;

    // Function declaration
    function convertNumberToLetter(variable xyz) variable
    {
        variable strReturn;
        // Create an instance of the COM object
        comObject.CreateObject("ExampleCOMLibrary.AlphabetConverter");

        // Call the method and store the result
        strReturn = comObject.NumberToLetter(xyz);

        return(strReturn);
    }
}

namespace _Method
{ 
    method main() void
    {
        // Initialize xyz to 3
        variable xyz (3);

        // Trace outputs the result as a string
        Trace("The value of ", xyz, " is: ", hslAlphabet::convertNumberToLetter(xyz));  
    } 
}
```

**WARNING:** Venus will use system resources for any compiled code run from COM libraries. If your program is resource-intensive, consider using an intermediary COM object or alternatives such as data piping, shared memory, or REST APIs.

---

Let me know if you’d like further details about intermediary COM objects. Happy building, and as always, sandbox your code!