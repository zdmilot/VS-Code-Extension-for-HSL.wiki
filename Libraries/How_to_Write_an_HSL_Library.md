# How to Write an HSL Library

An HSL Library consits of three groups of files:

 - [HSL source file(s)](How_to_Write_an_HSL_Library.htm#HSL Source File(s)) (mandatory; file extensions hsl, hs\_)

 - [Help files](How_to_Write_an_HSL_Library.htm#Help Files) (optional; file extensions cnt, hlp)

 - [Bitmap files](How_to_Write_an_HSL_Library.htm#Bitmap files) (optional; file extension bmp)

### HSL Source File(s)

The structure of an HSL source file, for example MyLibrary.hsl, should look like this:

//--------------------------------------------------------------------------------------------------------------------------------------

// Place a unique and predictable (internal) include guard around the contents of each HSL

// source file.

//--------------------------------------------------------------------------------------------------------------------------------------

```csharp
#ifndef __MyLibrary_hsl__
#define __MyLibrary_hsl__ 1
```

//--------------------------------------------------------------------------------------------------------------------------------------

// To have full support of the HSL Method Editor for programming low level instrument steps,

// we declare a device in the develop version of the library. The name of the device must

// be the key name of an instrument registered in the System Registry (e.g. ML\_STAR,

// ML\_SWAP420).

// The declaration of the device must be deactivated in the release version of the library.

//--------------------------------------------------------------------------------------------------------------------------------------

```csharp
//device ML_STAR;
```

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

```csharp
//#define HSL_RUNTIME 1
```

//--------------------------------------------------------------------------------------------------------------------------------------

// Section 1 : Interface of MyLibrary

//--------------------------------------------------------------------------------------------------------------------------------------

```csharp
#ifndef HSL_RUNTIME // Parser constant, always defined at run-time, but not at edit-time.
```

//--------------------------------------------------------------------------------------------------------------------------------------

// The HSL language provides a single global namespace. This can cause problems with global name

// clashes. A namespace is a declarative region that attaches an additional identifier to any names

// declared inside it. The additional identifier makes it less likely that a name will conflict with names

// declared elsewhere in the program.

// Therefore, place a unique namespace around the contents of each HSL source file.

//--------------------------------------------------------------------------------------------------------------------------------------

```csharp
namespace MyNamespace            // This will prevent clashing of variable and function names across libraries.
{
    function MyFunction( // Interface function definition with an empty implementation.
        device& ML_STAR,
        sequence& aSequence,
        variable& aVariable)
    {}
}
```

```csharp
#endif // HSL_RUNTIME
```

//--------------------------------------------------------------------------------------------------------------------------------------

// Section 2 : Implementation of MyLibrary

//--------------------------------------------------------------------------------------------------------------------------------------

```csharp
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
```

```csharp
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

 - a [topic file](How_to_Write_an_HSL_Library.htm#Topic File) using Microsoft Word for example (file extension rtf)

 - a [project file](How_to_Write_an_HSL_Library.htm#Project File) using Microsoft Help Workshop (file extension hpj)

 - a [contents file](How_to_Write_an_HSL_Library.htm#Contents File) using Microsoft Help Workshop (file extension cnt)

Note: The name of all language-dependent files should end
with a three-letter laguage string:

 - Deu  German

 - Enu  English

 - Esn  Spanish

 - Fra  French

 - Ita  Italian

### Topic File

The topic file (MyLibraryEnu.rtf in the example), written in a word processor or text editor that can handle rich text format, should resemble the template below. Each function exported from the HSL source file should have a topic ID (# footnote) and an index (K footnote) in the topic file. The topic ID and the index must be the (unqualified) name of the function exported from the HSL source file.

Topic file template:

# $ K

![](../../../../HSLArrLib.bmp)

MyLibrary

MyLibrary, in the namespace MyNamespace, provides the following functions:

[[MyFunction|Libraries/How_to_Write_an_HSL_Library#MyFunction]]

| Function | Description |
| MyFunction(   device& ML\_STAR,   sequence& aSequence,   variable& aVariable) | MyFunction does ...      Parameter:  ML\_STAR  The pipetting device (a Microlab STAR).    aSequence  A sequence.    aSequence  A variable (integer, string, or float).    Return:  MyFunction returns ... |

# MyLibrary

$ MyLibrary

K MyLibrary

# MyFunction

K MyFunction

### Project File

The project file (MyLibraryEnu.hpj in the example), written in the Microsoft Help Workshop or a text editor, should resemble the template below.

Project file template:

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

### Contents File

The contents file (MyLibraryEnu.cnt in the example), written in the Microsoft Help Workshop or a text editor, should resemble the template below.

Contents file template:

:Base MyLibraryEnu.hlp

1 My Library

2 Functions

3 MyFunction= MyFunction

Compiling the Help File

To get the help file MyLibraryEnu.hlp, the project file must be compiled in the Microsoft Help Workshop (refer to the Appendix).

### Bitmap files

Each library can have its own bitmap (width = 32 pixels, height = 32 pixels). The name of the librarys bitmap file ( MyLibrary.bmp in the example) must be the name of the library.

Even each individual function inside a library can have its own bitmap (width = 32 pixels, height = 32 pixels). The name of the functions bitmap file must be the name of the library followed by a period (.) and the name of the function (MyLibrary.MyFunction.bmp in the example).

Bitmap file template:

![](../../../../HSLArrLib.bmp)

Release files

To use the library in the Method Editor, the following release files should be located in the HAMILTON Library directory:

 - MyLibrary.hsl

 - MyLibraryEnu.cnt

 - MyLibraryEnu.hlp

 - MyLibrary.bmp

 - MyLibrary.MyFunction.bmp

Appendix

To create library help files, go to the  [Microsoft Technical Support web site](http://support.microsoft.com/download/support/mslfiles/hcwsetup.exe) and download and install Microsoft Help Workshop.