# 01 — Installation & Setup

This guide walks you through installing the HSL Language Support extension and configuring your environment for HSL development in VS Code.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **VS Code** | Version 1.85.0 or later |
| **Hamilton VENUS** | Version 4 or later (required for checksum generation and COM object access) |
| **Operating System** | Windows (HSL and Hamilton VENUS are Windows-only) |

### Why is Hamilton VENUS Required?

The extension uses the Hamilton `HxSecurityCom` COM object to automatically generate file validation checksums when you save HSL files. This COM object is registered on your system when Hamilton VENUS is installed. Without it:

- **Syntax highlighting, code completion, diagnostics, and snippets will still work** — these features are entirely self-contained within the extension
- **Automatic checksum generation will not work** — you will see a warning message when saving files, and you will need to manually generate checksums using Hamilton's tools

You can download Hamilton VENUS 4 from:
- [Hamilton's official post on the Lab Automation Forum](https://labautomation.io/t/download-hamilton-method-manager-2/727)
- [Direct download link](https://download.hamiltonsupport.com/wl/?id=7kDYflsz630Vp9uLwYjGvCVb4Gp0i8sG)

---

## Installation

### From the VS Code Marketplace

1. Open VS Code
2. Go to the **Extensions** view (`Ctrl+Shift+X`)
3. Search for **"HSL Language Support"** or **"Hamilton"**
4. Find the extension by **ZacharyMilot** and click **Install**
5. Reload VS Code if prompted

### From VSIX File (Manual Install)

If you have a `.vsix` file (e.g., from a release download or local build):

1. Open VS Code
2. Go to the **Extensions** view (`Ctrl+Shift+X`)
3. Click the `...` menu (top-right of the Extensions view)
4. Select **"Install from VSIX..."**
5. Browse to the `.vsix` file and select it
6. Reload VS Code if prompted

### Building From Source

If you want to build the extension yourself from the source code:

1. Clone the repository:
   ```
   git clone https://github.com/zdmilot/VS-Code-Extension-for-HSL.git
   ```
2. Install dependencies:
   ```
   cd VS-Code-Extension-for-HSL
   npm install
   ```
3. Compile TypeScript:
   ```
   npm run compile
   ```
4. Press `F5` in VS Code to launch the Extension Development Host, or package the extension into a `.vsix` file using:
   ```
   npx vsce package
   ```

---

## Activation

The extension activates **automatically** whenever you open a file that VS Code identifies as an HSL file. This happens when:

- You open a file with the `.hsl` extension
- You open a file with the `.hs_` extension
- You open a file with the `.sub` extension
- You manually set the file language to "HSL" via the VS Code language mode selector (bottom-right of the status bar)

The activation event is defined in the extension manifest as `onLanguage:hsl`, meaning VS Code loads the extension the moment any HSL file is opened.

### What Happens on Activation

When the extension activates, the following occurs in order:

1. **Built-in completion items are built** — The static list of all built-in functions, element methods, and keywords is converted into VS Code `CompletionItem` objects
2. **Completion provider is registered** — An inline completion provider is registered for the `hsl` language, returning the built-in items on every completion request
3. **IntelliSense service is started** — The `HslIndexService` is instantiated and registered, which provides library-aware completions, hover documentation, and signature help
4. **Diagnostics are enabled** — The diagnostic provider begins monitoring open HSL documents for errors
5. **Global library index is built** — In the background, the extension recursively scans the Hamilton library directory to index all HSL library functions for cross-file IntelliSense

---

## Verifying the Installation

After installation, verify everything is working:

1. **Create a test file** — Create a new file called `test.hsl`
2. **Check syntax highlighting** — Type some HSL code (e.g., `variable x;`) and verify it is colored
3. **Check completions** — Type `Sin` and press `Ctrl+Space` — you should see the `Sin(x)` built-in function in the completion list
4. **Check diagnostics** — Type `x =+ 5;` and verify that an error underline appears
5. **Check snippets** — Type `hslfunc` and press `Tab` — a function template should be inserted
6. **Check checksum** — Save the file and verify no warning appears (requires Hamilton VENUS)

---

## Configuration

The extension provides one configurable setting:

### `hsl.libraryRoot`

- **Type:** `string`
- **Default:** `C:\Program Files (x86)\Hamilton\Library`
- **Description:** The root directory where the extension searches for HSL library files during indexing and `#include` resolution

This setting can be changed in VS Code's `settings.json`:

```json
{
  "hsl.libraryRoot": "D:\\Hamilton\\Library"
}
```

Most users will not need to change this setting, as the default matches the standard Hamilton VENUS installation path.

---

## Workspace Considerations

- The extension works in **any workspace** — files do not need to be in a specific project structure
- Library indexing is **global** — it scans the Hamilton library directory regardless of your workspace
- The global index is **cached** — subsequent activations are faster because previously parsed library files are read from a JSON cache stored in VS Code's global storage
- The cache is **invalidated per-file** based on modification timestamps — if a library file changes, it will be re-parsed on the next activation


# 02 — Configuration and Settings

This page documents all configurable settings, user preferences, and customization options available for the HSL VS Code extension.

---

## Extension Settings

The extension contributes one configurable setting via VS Code's settings system.

### `hsl.libraryRoot`

| Property | Value |
|----------|-------|
| **Setting ID** | `hsl.libraryRoot` |
| **Type** | `string` |
| **Default** | `C:\Program Files (x86)\Hamilton\Library` |
| **Scope** | User or Workspace |
| **Description** | The root directory of HSL library files to index for IntelliSense |

#### What It Controls

This setting determines the directory tree that the extension scans for HSL library files. All `.hsl` and `.hs_` files under this path are indexed, and their exported functions become available in auto-completion, hover docs, and signature help.

#### How to Set It

**Via Settings UI:**
1. Open Settings (`Ctrl+,`)
2. Search for `hsl.libraryRoot`
3. Enter the absolute path to your Hamilton library folder

**Via settings.json:**
```json
{
    "hsl.libraryRoot": "C:\\Program Files (x86)\\Hamilton\\Library"
}
```

**Workspace-level override:**
```json
// .vscode/settings.json
{
    "hsl.libraryRoot": "D:\\MyHamilton\\Library"
}
```

#### Path Format

- Use absolute Windows paths with double backslashes in JSON: `"C:\\Path\\To\\Library"`
- Or use forward slashes: `"C:/Path/To/Library"`
- Do not include a trailing slash
- The path must point to an existing directory

#### When to Change It

| Scenario | Recommended Value |
|----------|-------------------|
| Standard Hamilton installation | Leave as default |
| Custom installation path | Set to your Hamilton Library folder |
| Multiple Hamilton versions | Set per-workspace to the relevant Library path |
| Network library share | Set to the UNC path or mapped drive |

---

## Language Contribution Settings

These are not user-configurable settings but are declared by the extension in `package.json` and affect how VS Code handles HSL files.

### Language Registration

```json
{
    "id": "hsl",
    "aliases": ["HSL", "hsl"],
    "extensions": [".hsl", ".hs_", ".sub"],
    "configuration": "./language-configuration.json"
}
```

| Property | Effect |
|----------|--------|
| `id: "hsl"` | Internal identifier used by all providers |
| `aliases` | Names shown in the VS Code language picker |
| `extensions` | File extensions automatically associated with HSL |
| `configuration` | Points to the language configuration file for editor behaviors |

### Grammar Registration

```json
{
    "language": "hsl",
    "scopeName": "source.hsl",
    "path": "./syntaxes/hsl.tmLanguage.json"
}
```

Associates the TextMate grammar file with the HSL language for syntax highlighting.

### Snippet Registration

```json
{
    "language": "hsl",
    "path": "./snippets/hsl.code-snippets"
}
```

Loads the snippet definitions for HSL files.

---

## VS Code Settings That Affect HSL

While not specific to this extension, these VS Code settings interact with HSL language support:

### Editor Settings

| Setting | Recommended | Effect on HSL |
|---------|-------------|--------------|
| `editor.tabSize` | `4` | Indentation width for HSL code |
| `editor.insertSpaces` | `true` | Use spaces instead of tabs |
| `editor.autoClosingBrackets` | `"always"` | Auto-close `(`, `[`, `{` |
| `editor.autoClosingQuotes` | `"always"` | Auto-close `"` and `'` |
| `editor.suggestOnTriggerCharacters` | `true` | Enable completion on `:` character |
| `editor.quickSuggestions` | `true` | Show completions as you type |
| `editor.parameterHints.enabled` | `true` | Show signature help on `(` |
| `editor.hover.enabled` | `true` | Show hover documentation |
| `editor.bracketPairColorization.enabled` | `true` | Color nested brackets differently |

### File Association Overrides

If VS Code doesn't recognize your HSL files, you can manually associate them:

```json
{
    "files.associations": {
        "*.hsl": "hsl",
        "*.hs_": "hsl",
        "*.sub": "hsl",
        "*.custom_ext": "hsl"
    }
}
```

This is useful if your project uses non-standard file extensions for HSL code.

### Excluding Files from Indexing

If certain directories under the library root should not be indexed, you can use VS Code's file exclusion patterns:

```json
{
    "files.exclude": {
        "**/backup/**": true,
        "**/deprecated/**": true
    }
}
```

Note: The extension's own indexer does not currently honor `files.exclude` — it indexes all `.hsl` and `.hs_` files under the library root regardless.

---

## Configuration File Reference

### package.json (Extension Manifest)

Key fields relevant to configuration:

| Field | Value | Purpose |
|-------|-------|---------|
| `name` | `hsl` | Extension identifier |
| `displayName` | `HSL` | Name shown in marketplace |
| `version` | `1.8.3` | Current version |
| `engines.vscode` | `^1.85.0` | Minimum required VS Code version |
| `activationEvents` | `["onLanguage:hsl"]` | When to activate |
| `main` | `./out/extension.js` | Entry point |

### language-configuration.json

See section **05 - Language Configuration** below for full details.

### syntaxes/hsl.tmLanguage.json

See section **04 - Syntax Highlighting** above for full details.

### snippets/hsl.code-snippets

See section **08 - Code Snippets** below for full details.

---

## Runtime Configuration

Some aspects of the extension's behavior are determined at runtime and cannot be configured:

| Behavior | Value | Notes |
|----------|-------|-------|
| Checksum generation | Always on save | Cannot be disabled via settings |
| Diagnostic checks | All enabled | Individual checks cannot be toggled |
| Library indexing | Automatic on activation | Cannot be manually triggered |
| Cache location | VS Code global storage | Cannot be redirected |
| Completion trigger for methods | `:` character | Hard-coded in provider registration |
| Signature help triggers | `(` and `,` | Hard-coded in provider registration |


# 03 — Supported File Types

The HSL Language Support extension associates with three file extensions, each commonly used in the Hamilton VENUS ecosystem. When any of these file types is opened, the extension activates and provides all language features.

---

## File Extensions

| Extension | Language ID | Description |
|-----------|------------|-------------|
| `.hsl` | `hsl` | HSL source file — commonly used for declarations and/or headers, depending on library structure |
| `.hs_` | `hsl` | HSL source file — commonly used for implementation/source code, depending on library structure |
| `.sub` | `hsl` | HSL submethod file — used for sub-method definitions |

### Language Aliases

The extension registers the following language aliases, meaning you can use any of these names when manually selecting the file language in VS Code:

- **HSL**
- **Hamilton Standard Language**

---

## HSL File Structure Conventions

While the extension does not enforce any particular file naming convention, the Hamilton VENUS ecosystem has established patterns for organizing HSL code:

### `.hsl` Files — Header / Declaration Files

In many Hamilton libraries, `.hsl` files serve as the "header" file. They typically contain:

- **Function prototypes (declarations)** — forward declarations of functions ending with `;`
- **`#include` directives** — importing other library headers
- **`#ifndef` / `#define` include guards** — preventing double-inclusion
- **Namespace definitions** — wrapping library functions in a namespace

Example:
```
#ifndef __MyLibrary_hsl__
#define __MyLibrary_hsl__ 1

#include "HSLStrLib.hsl"

namespace MyLibrary
{
    function Initialize() void;
    function ProcessSamples(variable count) variable;
}

#endif
```

### `.hs_` Files — Implementation / Source Files

In many Hamilton libraries, `.hs_` files serve as the "source" or "implementation" file. They contain:

- **Function definitions** — the actual function bodies with `{ ... }`
- **Private helper functions** — internal utility functions marked `private`
- **Executable code** — the implementation logic

Example:
```
#include "MyLibrary.hsl"

namespace MyLibrary
{
    function Initialize() void
    {
        Trace("Initializing MyLibrary...");
    }

    function ProcessSamples(variable count) variable
    {
        variable i;
        for (i = 0; i < count; i++)
        {
            // process sample i
        }
        return count;
    }
}
```

### `.sub` Files — Submethod Files

Submethod files are HSL files used within Hamilton VENUS to define sub-methods — modular pieces of method logic that can be called from a main method. They follow the same HSL syntax but are typically smaller, focused units of functionality.

---

## How the Extension Identifies HSL Files

The extension uses VS Code's language contribution mechanism to associate file extensions with the `hsl` language ID. This is defined in the `contributes.languages` section of `package.json`:

```json
{
  "id": "hsl",
  "aliases": ["HSL", "Hamilton Standard Language"],
  "extensions": [".hsl", ".hs_", ".sub"],
  "configuration": "./language-configuration.json"
}
```

When VS Code opens a file matching one of these extensions, it:

1. Sets the file's language ID to `hsl`
2. Applies the language configuration (brackets, comments, folding)
3. Applies the TextMate grammar for syntax highlighting
4. Triggers the `onLanguage:hsl` activation event, which starts the extension

### Manually Setting the Language

If you have an HSL file with a non-standard extension, you can manually set its language:

1. Click the language indicator in the bottom-right corner of the VS Code status bar
2. Select **"HSL"** or **"Hamilton Standard Language"** from the list
3. All extension features will activate for that file

---

## File Encoding

HSL files are typically encoded in UTF-8 or Windows-1252 (ANSI). The extension reads files using UTF-8 encoding. If you encounter issues with special characters, ensure your files are saved in UTF-8 encoding.


# 04 — Syntax Highlighting

The extension provides comprehensive syntax highlighting for HSL through a TextMate grammar defined in `syntaxes/hsl.tmLanguage.json`. This grammar assigns **scopes** to different parts of your HSL code, which VS Code's theme engine then maps to colors.

---

## How Syntax Highlighting Works

VS Code uses **TextMate grammars** — a set of regular expression patterns that match portions of source code and assign them named scopes. Your VS Code color theme then maps these scope names to specific colors and styles (bold, italic, etc.).

The HSL grammar is identified by:
- **Language:** `hsl`
- **Scope Name:** `source.hsl`
- **Grammar File:** `syntaxes/hsl.tmLanguage.json`

---

## Highlighted Elements

### Comments

HSL supports two comment styles, both of which are recognized by the grammar:

| Comment Style | Syntax | Scope |
|---------------|--------|-------|
| Single-line comment | `// comment text` | `comment.line.double-slash.hsl` |
| Block comment | `/* comment text */` | `comment.block.hsl` |

Block comments can span multiple lines:
```
/* This is a
   multi-line
   block comment */
```

### Preprocessor Directives

HSL uses C-style preprocessor directives. The following are recognized:

| Directive | Purpose | Scope |
|-----------|---------|-------|
| `#include` | Include another HSL file | `keyword.control.preprocessor.hsl` |
| `#ifndef` | Conditional compilation (if not defined) | `keyword.control.preprocessor.hsl` |
| `#ifdef` | Conditional compilation (if defined) | `keyword.control.preprocessor.hsl` |
| `#endif` | End conditional compilation block | `keyword.control.preprocessor.hsl` |
| `#define` | Define a preprocessor symbol | `keyword.control.preprocessor.hsl` |
| `#pragma` | Compiler directive (e.g., `#pragma once`) | `keyword.control.preprocessor.hsl` |

### String Literals

Double-quoted strings are recognized, including escape sequences:

| Element | Example | Scope |
|---------|---------|-------|
| String literal | `"Hello, world!"` | `string.quoted.double.hsl` |
| Escape character | `\"`, `\\`, `\n` | `constant.character.escape.hsl` |

### Numeric Constants

Integer and floating-point numbers are highlighted:

| Element | Example | Scope |
|---------|---------|-------|
| Integer | `42`, `0`, `100` | `constant.numeric.hsl` |
| Float | `3.14`, `0.5` | `constant.numeric.hsl` |

### Keywords

The grammar recognizes several categories of keywords:

#### Scheduler Keywords
Scope: `keyword.scheduler.hsl`

These keywords are specific to the Hamilton scheduler system:

`activity`, `Activity`, `actionblock`, `ActionBlock`, `executoronly`, `oncancelaction`, `oncanceltask`, `resource`, `reschedule`, `schedule`, `scheduleronly`, `schedulerprompt`, `workflow`

#### Control Flow Keywords
Scope: `keyword.control.hsl`

Standard control flow statements:

`if`, `else`, `for`, `while`, `break`, `return`, `goto`, `abort`, `resume`, `loop`, `next`, `pause`, `onerror`, `lock`, `unlock`, `exit`, `quit`

#### Declaration Keywords
Scope: `keyword.declaration.hsl`

Keywords used to declare structures:

`namespace`, `function`, `method`, `struct`

#### Directive Keywords
Scope: `keyword.directive.hsl`

`debug`, `echo`

#### Other Keywords
Scope: `keyword.other.hsl`

`__filename__`, `error`

### Data Types and Storage

#### Storage Types
Scope: `storage.type.hsl`

HSL data types:

`variable`, `string`, `sequence`, `device`, `resource`, `dialog`, `object`, `timer`, `event`, `file`, `char`, `uchar`, `short`, `ushort`, `long`, `ulong`, `float`, `void`, `err`

#### Storage Modifiers
Scope: `storage.modifier.hsl`

Access and lifetime modifiers:

`private`, `static`, `const`, `global`, `synchronized`

### Constants

#### Boolean Constants
Scope: `constant.language.boolean.hsl`

`hslTrue`, `hslFalse`

#### HSL System Constants
Scope: `constant.language.hsl`

A comprehensive list of Hamilton-specific constants, organized by category:

**General:**
`hslInfinite`, `hslUseDefault`

**Type Identifiers:**
`hslInteger`, `hslFloat`, `hslString`, `hslDate`

**Dialog Button Types:**
`hslOKOnly`, `hslOKCancel`, `hslAbortRetryIgnore`, `hslYesNoCancel`, `hslYesNo`, `hslRetryCancel`, `hslCancelTryContinue`

**Dialog Return Values:**
`hslOK`, `hslCancel`, `hslAbort`, `hslRetry`, `hslIgnore`, `hslYes`, `hslNo`

**Dialog Icon Types:**
`hslError`, `hslQuestion`, `hslExclamation`, `hslInformation`

**Default Button:**
`hslDefButton1`, `hslDefButton2`, `hslDefButton3`

**File Open Modes:**
`hslRead`, `hslWrite`, `hslAppend`

**File Delimiters:**
`hslCSVDelimited`, `hslTabDelimited`, `hslFixedLength`, `hslAsciiText`

**File Seek Positions:**
`hslCurrent`, `hslFirst`, `hslLast`, `hslBegin`, `hslEnd`

**Window Styles:**
`hslHide`, `hslShow`, `hslShowMaximized`, `hslShowMinimized`

**Concurrency:**
`hslSynchronous`, `hslAsynchronous`

**Serial Communication Parity:**
`hslNoParity`, `hslOddParity`, `hslEvenParity`, `hslMarkParity`, `hslSpaceParity`

**Serial Communication Stop Bits:**
`hslOneStopBit`, `hslOne5StopBits`, `hslTwoStopBits`

**Serial Communication Handshaking:**
`hslNoHandshaking`, `hslXonXoff`, `hslRequestToSend`, `hslRequestToSendXonXoff`

**Serial Communication Data Mode:**
`hslBinaryMode`, `hslASCIIMode`

**Timer:**
`hslStoppable`, `hslNotStoppable`, `hslTimerExpired`, `hslTimerStopped`

**Sound:**
`hslSoundAlias`, `hslSoundFileName`

**Sequence:**
`hslByLabwareId`, `hslByPositionId`

**Colors:**
`hslWhite`, `hslBlack`, `hslDarkGray`, `hslGray`, `hslRed`, `hslDarkRed`, `hslYellow`, `hslDarkYellow`, `hslGreen`, `hslDarkGreen`, `hslCyan`, `hslDarkCyan`, `hslBlue`, `hslDarkBlue`, `hslMagenta`, `hslDarkMagenta`

**Scheduler:**
`hslSchedulingStart`, `hslLatestTaskStart`, `hslLatestTaskEnd`

**Runtime Mode:**
`HSL_RUNTIME`, `HSL_SCHEDULE`, `HSL_ACTION_METHOD`

### Operators

Scope: `keyword.operator.hsl`

The following operators are recognized:

| Category | Operators |
|----------|-----------|
| Comparison | `==`, `!=`, `<=`, `>=`, `<`, `>` |
| Assignment | `=` |
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `^` |
| Increment/Decrement | `++`, `--` |
| Logical | `&&`, `\|\|`, `!` |
| Bitwise | `&`, `\|` |
| Scope Resolution | `::` |
| Member Access | `.` |
| Runtime Parse | `<<` |

### Namespaces

Namespace declarations and qualified names are recognized:

| Element | Example | Scope |
|---------|---------|-------|
| Namespace declaration | `namespace MyLib` | `entity.name.namespace.hsl` |
| Qualified name prefix | `MyLib::` in `MyLib::Func()` | `entity.name.namespace.hsl` |
| Qualified name member | `Func` in `MyLib::Func()` | `entity.name.other.hsl` |

### Functions and Methods

| Element | Example | Scope |
|---------|---------|-------|
| Function declaration | `function MyFunc` | `entity.name.function.hsl` (via `meta.function.declaration.hsl`) |
| Method declaration | `method main` | `entity.name.function.hsl` (via `meta.method.declaration.hsl`) |
| Built-in function call | `Sin(x)` | `support.function.builtin.hsl` |
| Any function call | `MyFunc()` | `entity.name.function.call.hsl` |

### Built-in Functions Recognized by the Grammar

The grammar has explicit patterns for all system-defined built-in functions, ensuring they receive the `support.function.builtin.hsl` scope (which most themes color distinctly from user-defined functions). This includes all functions listed in the [HSL built-in functions reference](HSL Reference Guide.md#built-in-library-functions).

Additionally, commonly used element methods like `GetSize`, `SetSize`, `AddAsLast`, `GetAt`, `SetAt`, `ElementAt`, `InsertElementAt`, `RemoveElementAt`, `CreateObject`, and `ReleaseObject` are also highlighted as built-in functions.

### Array Declarations

Variables followed by `[]` (array syntax) receive the `variable.other.member.hsl` scope:

```
variable myArray[]
```

---

## Pattern Evaluation Order

The TextMate grammar evaluates patterns in the order they appear. The HSL grammar uses this ordering:

1. **Comments** — matched first to prevent keywords inside comments from being highlighted
2. **Preprocessor directives** — `#include`, `#define`, etc.
3. **Strings** — double-quoted string literals (with escape sequence support)
4. **Numbers** — integer and floating-point constants
5. **Keywords** — scheduler, control flow, types, modifiers, declarations, directives
6. **Types and constants** — boolean constants, HSL system constants, operators
7. **Namespaces** — namespace declarations and qualified names
8. **Function declarations** — `function` and `method` headers
9. **Function calls** — any identifier followed by `(` is treated as a function call

This ordering ensures that, for example, the word `function` inside a comment is colored as a comment (not as a keyword), and a keyword inside a string literal is colored as a string.

---

## Customizing Highlighting Colors

The colors you see are determined by your VS Code **color theme** (e.g., Dark+, Monokai, One Dark Pro). You can customize the colors for specific scopes in your `settings.json`:

```json
{
  "editor.tokenColorCustomizations": {
    "textMateRules": [
      {
        "scope": "keyword.scheduler.hsl",
        "settings": {
          "foreground": "#FF6600",
          "fontStyle": "bold"
        }
      },
      {
        "scope": "support.function.builtin.hsl",
        "settings": {
          "foreground": "#DCDCAA"
        }
      }
    ]
  }
}
```

This lets you differentiate HSL-specific elements (like scheduler keywords) from generic keywords if your theme does not already do this.


# 05 — Language Configuration

The file `language-configuration.json` defines editor behaviors that VS Code uses when editing HSL files. These settings control comment toggling, bracket matching, auto-closing, folding, and more.

---

## Overview

Language configuration is separate from syntax highlighting (which uses TextMate grammars). It tells VS Code **how to interact** with the language at a structural level — for example, what characters form a comment, what brackets should be auto-closed, and what markers define foldable regions.

---

## Comment Styles

HSL supports two comment styles:

### Line Comments

```
// This is a line comment
```

- **Prefix:** `//`
- **Toggle shortcut:** `Ctrl+/`
- VS Code inserts `// ` at the start of each selected line when toggling

### Block Comments

```
/* This is a
   block comment */
```

- **Open:** `/*`
- **Close:** `*/`
- **Toggle shortcut:** `Shift+Alt+A`
- Can span multiple lines
- Cannot be nested

**Configuration:**

```json
"comments": {
    "lineComment": "//",
    "blockComment": ["/*", "*/"]
}
```

---

## Bracket Matching

VS Code highlights matching brackets when the cursor is next to one. The following bracket pairs are defined:

| Open | Close | Usage |
|------|-------|-------|
| `{` | `}` | Code blocks, function bodies, struct bodies |
| `[` | `]` | Array indexing |
| `(` | `)` | Function calls, expressions, conditions |

**Configuration:**

```json
"brackets": [
    ["{", "}"],
    ["[", "]"],
    ["(", ")"]
]
```

These pairs are used for:
- **Bracket highlighting** — when cursor is next to a bracket, the matching bracket is highlighted
- **Bracket jumping** — `Ctrl+Shift+\` jumps to the matching bracket
- **Bracket colorization** — nested brackets can be colored differently (if enabled in VS Code settings)

---

## Auto-Closing Pairs

When you type an opening character, VS Code automatically inserts its closing counterpart:

| Open | Close | Context |
|------|-------|---------|
| `{` | `}` | Always |
| `[` | `]` | Always |
| `(` | `)` | Always |
| `"` | `"` | Not inside strings |
| `'` | `'` | Not inside strings |
| `/*` | `*/` | Not inside strings or comments |

**Configuration:**

```json
"autoClosingPairs": [
    { "open": "{", "close": "}" },
    { "open": "[", "close": "]" },
    { "open": "(", "close": ")" },
    { "open": "\"", "close": "\"", "notIn": ["string"] },
    { "open": "'", "close": "'", "notIn": ["string"] },
    { "open": "/*", "close": "*/", "notIn": ["string", "comment"] }
]
```

### The `notIn` Property

- `"notIn": ["string"]` — prevents auto-closing when the cursor is inside a string literal. This avoids inserting an extra quote when typing a quote character within a string.
- `"notIn": ["string", "comment"]` — prevents auto-closing inside strings and comments. This stops `/*` from auto-closing when you type it inside an existing comment or string.

---

## Folding Regions

HSL supports region-based code folding using preprocessor-style markers:

```hsl
// #region Initialization
variable x;
variable y;
// #endregion
```

**Configuration:**

```json
"folding": {
    "markers": {
        "start": "^\\s*//\\s*#region\\b",
        "end": "^\\s*//\\s*#endregion\\b"
    }
}
```

### How the Regex Works

| Pattern Part | Meaning |
|-------------|---------|
| `^` | Start of line |
| `\\s*` | Any leading whitespace (indentation) |
| `//` | Line comment prefix |
| `\\s*` | Whitespace between `//` and `#region` |
| `#region` or `#endregion` | The marker keyword |
| `\\b` | Word boundary (ensures `#region` is a complete word) |

### Additional Folding

VS Code also automatically folds:
- **Brace blocks** — `{ ... }` at any nesting level
- **Comment blocks** — consecutive line comments or block comments
- **Indentation-based** — if no explicit markers are found

The `#region`/`#endregion` markers provide explicit developer-controlled folding independent of code structure.

---

## Surrounding Pairs

Surrounding pairs define what characters wrap selected text when you type the opening character while text is selected:

| Open | Close |
|------|-------|
| `{` | `}` |
| `[` | `]` |
| `(` | `)` |
| `"` | `"` |
| `'` | `'` |

For example, if you select the text `myVariable` and type `(`, VS Code wraps it as `(myVariable)`.

**Configuration:**

```json
"surroundingPairs": [
    ["{", "}"],
    ["[", "]"],
    ["(", ")"],
    ["\"", "\""],
    ["'", "'"]
]
```

---

## Interaction with Other Features

| Feature | How Language Config Helps |
|---------|-------------------------|
| **Diagnostics** | The diagnostic engine uses comment/string definitions to build ignored ranges — areas where diagnostics should not fire |
| **Syntax Highlighting** | Bracket and comment information supplements the TextMate grammar |
| **Code Completion** | Auto-closing brackets ensures balanced syntax when accepting completions |
| **Snippets** | Tab stops inside snippets interact with auto-closing pairs |
| **Folding** | Complements indentation-based folding with explicit region markers |

---

## Keywords List

The language configuration also includes a `keywords` array listing all HSL reserved words. This list is used by VS Code for word-based features like word highlighting and bracket matching context. The keywords include:

`function`, `namespace`, `method`, `global`, `private`, `static`, `const`, `variable`, `object`, `timer`, `event`, `device`, `dialog`, `file`, `string`, `sequence`, `resource`, `block`, `struct`, `if`, `else`, `for`, `while`, `loop`, `break`, `next`, `return`, `goto`, `abort`, `onerror`, `resume`, `lock`, `unlock`, `pause`, `void`, `hsl_revision`

These are the same keywords that the TextMate grammar recognizes and highlights.


# 06 — Code Completion & IntelliSense

The extension provides rich code completion (IntelliSense) for HSL files. When you type code, the extension suggests relevant functions, methods, keywords, and library symbols, along with detailed documentation for each suggestion.

---

## Overview

The code completion system has three layers:

1. **Static built-in completions** — Built-in HSL functions, element methods, and keywords (always available)
2. **Visible symbol completions** — Functions discovered by following the `#include` chain from the current file
3. **Global library completions** — All functions discovered from the entire Hamilton library directory

---

## How Code Completion Works

### Layer 1: Static Built-in Completions

When the extension activates, it calls `buildCompletionItems()` in `builtins.ts` to convert all built-in function definitions, element method definitions, and keyword definitions into VS Code `CompletionItem` objects. These are stored in memory and returned on every completion request.

**What is included:**
- ~85 built-in functions (math, conversion, tracing, UI, file system, threading, scheduler, etc.)
- ~130 element methods (sequence, device, dialog, timer, event, resource, file, string, array, error, object methods)
- ~11 keywords (break, return, abort, onerror, resume, loop, next, lock, unlock, pause, goto)

**How they appear in the completion list:**

| Completion Kind | Icon | Example |
|----------------|------|---------|
| Built-in function | `Function` | `Sin(x)` — Sine of x |
| Element method | `Method` | `sequence.GetTotal()` — Returns the total number of positions |
| Keyword | `Keyword` | `break` — Exit the current loop |

Each completion item includes:
- **Label** — The function/method/keyword name
- **Detail** — Signature and short description (shown in the completion list)
- **Documentation** — Full markdown documentation (shown in the side panel)
- **Insert text** — A snippet with tab stops for parameters

### Layer 2: Visible Symbol Completions

When you trigger a completion, the `HslIndexService` builds a **visible symbol context** by:

1. Parsing the current document for function definitions
2. Finding all `#include` directives in the current document
3. Resolving each include to an absolute file path
4. Parsing each included file for function definitions
5. Recursively following `#include` chains in those files
6. Collecting all non-private function symbols

This gives you completions for every function that is "visible" from the current file through its include chain — exactly matching what the HSL runtime would see.

**How includes are resolved:**
- **Absolute paths** (e.g., `#include "C:\Program Files (x86)\Hamilton\Library\HSLStrLib.hsl"`) — used directly
- **Relative paths** (e.g., `#include "HSLStrLib.hsl"`) — resolved relative to the configured library root (default: `C:\Program Files (x86)\Hamilton\Library`)

**Symbol visibility rules:**
- Functions marked `private` are excluded from completion in other files
- Functions from included files are included regardless of namespace depth
- Circular includes are handled — each file is only parsed once per resolution chain

### Layer 3: Global Library Completions

In addition to the visible symbol chain, the extension maintains a **global index** of every HSL function in the entire Hamilton library directory. This allows you to discover functions in libraries you haven't yet included.

**How it works:**
1. On first activation, the extension recursively walks the library root directory
2. Every `.hsl` and `.hs_` file is parsed for function definitions
3. Results are cached to a JSON file in VS Code's global storage
4. On subsequent activations, unchanged files are read from the cache

**Global completions vs. visible completions:**
- Visible completions appear with a higher sort priority — they show up first
- Global completions appear lower in the list
- When you accept a global completion, the extension **automatically inserts a `#include` directive** for the file that defines that function

### Auto-Include Insertion

When you accept a completion item from the global index (a function not already visible through your include chain), the extension automatically adds the necessary `#include` directive to your file:

1. The extension checks if the file defining the function is already included
2. If not, it creates a `#include "..."` line
3. The include path style (absolute or relative) matches the style already used in your file:
   - If most of your existing includes use absolute paths, the new include uses an absolute path
   - If most use relative paths, the new include uses a relative path
4. The include is inserted at the best location in your file:
   - After `#pragma once` if present
   - After the last existing `#include` directive
   - After `#ifndef` / `#define` guards
   - At the top of the file if none of the above exist

---

## Completion Triggers

Completions are triggered in the following situations:

| Trigger | Description |
|---------|-------------|
| Typing | Standard VS Code auto-complete as you type |
| `Ctrl+Space` | Manual completion trigger |
| `::` | Typing `::` triggers completions filtered to namespace-qualified names |

---

## Completion Item Details

### Built-in Function Example

When you type `Sin` and see the completion:

- **Label:** `Sin`
- **Kind:** Function
- **Detail:** `Sin(x)  —  Sine of x`
- **Documentation:**
  ```
  Returns the sine of x.

  Parameter: x — angle in radians (integer or float).
  ```
- **Insert text:** `Sin(${1:x})` — inserts `Sin()` with the cursor positioned inside the parentheses, with `x` as a placeholder

### Element Method Example

When you type `sequence.Get` and see `sequence.GetTotal`:

- **Label:** `sequence.GetTotal`
- **Kind:** Method
- **Detail:** `sequence.GetTotal()  —  Returns the total number of positions in this sequence`
- **Documentation:**
  ```
  (sequence method)

  Returns the total number of positions in this sequence (integer).
  ```
- **Insert text:** `GetTotal()` — inserts just the method name and parentheses
- **Filter text:** `sequence.GetTotal GetTotal` — allows matching by either the full qualified name or just the method name

### Library Function Example

When you complete a function from a library:

- **Label:** `HSLStrLib::StrFillWithBlanks`
- **Kind:** Function
- **Detail:** `HSLStrLib::StrFillWithBlanks(variable& str, variable fieldWidth) : variable`
- **Sort text:** `0_HSLStrLib::StrFillWithBlanks` (visible) or `1_HSLStrLib::StrFillWithBlanks` (global)
- **Insert text:** `HSLStrLib::StrFillWithBlanks($0)` — inserts with cursor inside parentheses

---

## System vs. Library Symbol Priority

The extension enforces strict priority rules to prevent library-parsed symbols from overriding system-defined functions:

1. **System built-in functions** (e.g., `Sin`, `Cos`, `Trace`) — always take highest priority
2. **System element methods** (e.g., `CreateObject`, `ReleaseObject`, `Open`) — always take priority over library-parsed symbols with the same name
3. **Library symbols** — only used when no system function with the same name exists

This prevents issues where a library might define a wrapper function with a different parameter signature than the system function it wraps.

---

## Performance

- **Built-in completions** are pre-built at activation time and returned instantly
- **Visible symbol completions** are computed on each completion request by walking the include chain (fast for typical files with a few includes)
- **Global library completions** are built once and cached — the initial build may take a few seconds, but subsequent activations are near-instant
- The global index cache is stored at: `<VS Code global storage>/hsl-global-index-cache.json`
- Cache invalidation is per-file based on modification timestamps — only changed files are re-parsed


# 07 — Signature Help & Hover Documentation

The extension provides two forms of inline documentation: **signature help** (parameter hints shown as you type function arguments) and **hover documentation** (information shown when you hover over a function name).

---

## Signature Help

### What It Does

Signature help displays a tooltip above the cursor showing the function's full signature, parameter names, and documentation as you type inside function call parentheses. The currently active parameter is highlighted as you move through arguments separated by commas.

### When It Triggers

Signature help is triggered automatically when you type:

| Character | Effect |
|-----------|--------|
| `(` | Opens the signature help tooltip for the function being called |
| `,` | Advances to the next parameter in the active signature |

### What It Shows

The signature help tooltip contains:

1. **Function signature** — Full qualified name, parameters with types, and return type
   ```
   HSLStrLib::StrFillWithBlanks(variable& str, variable fieldWidth) variable
   ```
2. **Documentation** — The function's doc comment (if available)
3. **Active parameter highlighting** — The current parameter is highlighted as you type

### How Active Parameter Is Determined

When you type inside parentheses, the extension:

1. Scans backwards from the cursor position to find the opening `(`
2. Identifies the function name preceding the `(`
3. Counts commas between the `(` and cursor position, respecting nesting
4. The comma count determines which parameter is active (0-indexed)
5. The active parameter is clamped to the last parameter index (for variadic functions)

### Symbol Resolution for Signature Help

When looking up the function symbol, the extension checks (in order):

1. **System element methods** — If the call is a method call (preceded by `.`), system-defined element functions always take priority
2. **Visible symbols** — Functions found through the current file's `#include` chain
3. **Global symbols** — Functions from the global library index

### Example

When you type:
```
FormatTrace(
```

You see:
```
FormatTrace(source, action, status [, ...])
  Traces formatted strings with variable argument list.
```

As you type `"System", `:
```
FormatTrace(source, ▶action◀, status [, ...])
```
The `action` parameter is highlighted.

### Declaration Context Exclusion

Signature help does **not** trigger for:
- Lines starting with `variable` or `variable&` — these are variable declaration initializers, not function calls
- Example: `variable x(5);` will NOT trigger signature help for a function named `x`

---

## Hover Documentation

### What It Does

When you hover your mouse over a function name in your HSL code, the extension shows a tooltip with the function's documentation.

### What It Shows

The hover tooltip contains:

1. **Qualified name** — The fully qualified function name (e.g., `HSLStrLib::StrFillWithBlanks`)
2. **Signature** — Parameters with types, by-ref markers, and array markers
   ```
   StrFillWithBlanks(variable& str, variable fieldWidth) variable
   ```
3. **Doc comment** — Any documentation comment found above the function definition
4. **Defined in** — The file path where the function is defined

### Token Extraction

When the hover is triggered, the extension extracts the token at the cursor position by:

1. Scanning left from the cursor until hitting a non-identifier character (not `A-Za-z0-9_:`)
2. Scanning right from the cursor until hitting a non-identifier character
3. The resulting substring is the hover token

This means you can hover over any part of a qualified name like `HSLStrLib::StrFillWithBlanks` and get the documentation.

### Method Call Detection

The extension detects whether the hovered token is a method call (preceded by `.`) by:

1. Walking backwards from the start of the token
2. Skipping whitespace
3. Checking if the character before the whitespace is `.`

If it's a method call, system-defined element methods take priority for looking up the symbol.

### Symbol Resolution for Hover

The extension looks up symbols in the following order:

1. **System element methods** — If the hover is on a method call, check system element functions first
2. **System builtins** — Check if the name matches a system builtin
3. **Visible symbols** — Search through symbols visible from the current file's include chain, first by qualified name, then by simple name
4. **Global symbols** — Search the global library index, first by qualified name, then by simple name

### Hover Tooltip Format

The hover tooltip is rendered as Markdown:

```markdown
**HSLStrLib::StrFillWithBlanks**

`StrFillWithBlanks(variable& str, variable fieldWidth) variable`

Fills the string with blanks to reach the specified field width.

Defined in: C:\Program Files (x86)\Hamilton\Library\HSLStrLib.hs_
```

### What Hover Does NOT Show

- Hover does not work for **keywords** — only functions and methods
- Hover does not work for **variable names** — the extension does not perform variable tracking
- Hover does not work for **type names** — types like `variable`, `string`, etc. are not documented via hover

---

## System Element Method Priority

Both signature help and hover documentation enforce a strict rule: **system-defined element methods always take priority over library-parsed symbols**.

This is important because library files sometimes define wrapper functions with the same name as system functions (e.g., a library might define `Object::CreateObject(progId)` with fewer parameters than the real system function `object.CreateObject(progId [, withEvents])`). By always preferring the system definition, the extension ensures that hover and signature help shows the correct, complete signature.

The system-defined functions are divided into two sets:

1. **`SYSTEM_BUILTIN_NAME_SET`** — All built-in function names (e.g., `Sin`, `Cos`, `Trace`)
2. **`SYSTEM_ELEMENT_SYMBOL_MAP`** — All element method names indexed by lowercase method name (e.g., `createobject` → `[object.CreateObject(...)]`)

Both sets are constructed at module load time from the `BUILTIN_FUNCTIONS` and `ELEMENT_FUNCTIONS` arrays in `builtins.ts`.


# 08 — Code Snippets

The extension includes pre-built code snippets for common HSL patterns. Snippets are templates that expand when you type a short prefix and press `Tab`, inserting a multi-line code block with tab stops that let you fill in the variable parts.

---

## How to Use Snippets

1. Type the snippet prefix (e.g., `hslfunc`)
2. The snippet appears in the completion list — select it or press `Tab` if it's already highlighted
3. The template is inserted with tab stops — press `Tab` to move between placeholders
4. Fill in each placeholder and press `Tab` to move to the next
5. Press `Escape` to finish editing the snippet

Snippets are defined in `snippets/hsl.code-snippets` and are registered for the `hsl` language.

---

## Available Snippets

### `hslfunc` — HSL Function Template

Creates a complete function with parameters and return type. This is the most common starting point for writing a new HSL function.

**Prefix:** `hslfunc`

**Output:**
```
function Name(variable i_varInput) void
{
   // TODO
   return;
}
```

**Tab stops:**
1. `Name` — Function name
2. `variable i_varInput` — Parameter list
3. `void` — Return type
4. `// TODO` — Function body

---

### `hslmethod` — HSL Method Template

Creates a method entry point. In HSL, a `method` is the top-level entry point of a program (similar to `main()` in C).

**Prefix:** `hslmethod`

**Output:**
```
method main()
{
   // TODO
   return;
}
```

**Tab stops:**
1. `main` — Method name
2. `// TODO` — Method body

---

### `hslns` — Namespace Block

Creates a namespace wrapper for encapsulating library functions.

**Prefix:** `hslns`

**Output:**
```
namespace Name
{
   // content
}
```

**Tab stops:**
1. `Name` — Namespace name
2. `// content` — Namespace body

---

### `hslguard` — Include Guard

Creates a standard `#ifndef`/`#define`/`#endif` include guard pattern. This prevents header files from being included multiple times.

**Prefix:** `hslguard`

**Output:**
```
#ifndef __LibraryName_hsl__
#define __LibraryName_hsl__ 1

// library content

#endif
```

**Tab stops:**
1. `LibraryName` — The guard symbol name (used in both `#ifndef` and `#define`)
2. Final cursor position inside the guard

**Why this matters:** In HSL, unlike C++, there is no `#pragma once` equivalent that is universally supported. Include guards are the standard pattern to prevent duplicate symbol definitions when a header is included from multiple files.

---

### `for` — For Loop

Creates a standard counting for loop.

**Prefix:** `for`

**Output:**
```
for (i = 0; i < count; i++)
{
   // TODO
}
```

**Tab stops:**
1. `i` — Loop variable name (used in all three positions)
2. `0` — Initial value
3. `count` — Loop bound
4. `// TODO` — Loop body

---

### `while` — While Loop

Creates a while loop that repeats while a condition is non-zero.

**Prefix:** `while`

**Output:**
```
while (condition)
{
   // TODO
}
```

**Tab stops:**
1. `condition` — Loop condition
2. `// TODO` — Loop body

---

### `loop` — Loop Statement

Creates an HSL `loop` statement that executes exactly N times. The `loop` construct is unique to HSL — it has no direct equivalent in C/C++.

**Prefix:** `loop`

**Output:**
```
loop (count)
{
   // TODO
}
```

**Tab stops:**
1. `count` — Number of iterations (use 0 for infinite)
2. `// TODO` — Loop body

**Note:** Use `break` to exit a `loop` early.

---

### `ifelse` — If/Else Conditional

Creates an if/else conditional statement.

**Prefix:** `ifelse`

**Output:**
```
if (condition)
{
   // true branch
}
else
{
   // false branch
}
```

**Tab stops:**
1. `condition` — The condition to evaluate
2. `// true branch` — Code for the true case
3. `// false branch` — Code for the false case

---

### `onerror` — Error Handler Pattern

Creates a complete error handling pattern with `onerror goto`, a label, and error handling code.

**Prefix:** `onerror`

**Output:**
```
onerror goto ErrorHandler;
// code that might error
return;

ErrorHandler:
{
   err.Clear();
   abort;
}
```

**Tab stops:**
1. `ErrorHandler` — Label name (used in both the `goto` and the label definition)
2. `// code that might error` — Protected code
3. `err.Clear();` — Error clearing code
4. `abort;` — Recovery action

**Why this matters:** HSL uses a `goto`-based error handling model (not try/catch). The `onerror goto <label>` directive tells the runtime to jump to the specified label when an error occurs. The `err` object provides error details.

---

### `raise` — Error Raising

Creates an `err.Raise()` call to generate a runtime error.

**Prefix:** `raise`

**Output:**
```
err.Raise(1, "message");
```

**Tab stops:**
1. `1` — Error number
2. `message` — Error description

---

### `trace` — Trace Output

Creates a `Trace()` call for debugging output.

**Prefix:** `trace`

**Output:**
```
Trace(var);
```

**Tab stops:**
1. `var` — Value to trace

---

### `struct` — Struct Definition

Creates a structure (named data type) definition.

**Prefix:** `struct`

**Output:**
```
struct
{
   variable member1;
} structName;
```

**Tab stops:**
1. `variable member1;` — Structure members
2. `structName` — Name of the struct instance

---

### `hslevents` — CreateObject with Event Support

Creates an Automation object with event support, including the `withEvents` variable declaration.

**Prefix:** `hslevents`

**Output:**
```
// declare event-enabled variable
variable withEvents(hslTrue);
object myObject;

// create Automation object with event support
myObject.CreateObject("ProgId", withEvents);
```

**Tab stops:**
1. `myObject` — Object variable name (used in both the declaration and the CreateObject call)
2. `ProgId` — COM program identifier

**Why this matters:** In HSL, to receive events from a COM Automation object, you must declare a variable with `hslTrue` and pass it as the second argument to `CreateObject`. Event handlers are then defined as functions named `objectName_EventName`.

---

### `hsleventhandler` — Event Handler Function

Creates an event handler function that responds to events from a COM Automation object.

**Prefix:** `hsleventhandler`

**Output:**
```
function objectName_EventName(parameters)
{
   // handle event
}
```

**Tab stops:**
1. `objectName` — The name of the object variable
2. `EventName` — The name of the event
3. `parameters` — Event parameters
4. `// handle event` — Event handler body

---

### `hslfork` — Fork/Join Parallel Execution

Creates a complete Fork/Join parallel execution pattern including error handling.

**Prefix:** `hslfork`

**Output:**
```
variable handle;
variable handles[];

handle = Fork("FunctionName");
if (0 == handle)
   err.Raise(0, "Failed to fork FunctionName");
handles.AddAsLast(handle);

// wait for all threads to complete
variable rc;
rc = Join(handles, 120);
if (0 == rc)
   err.Raise(1, "Failed to join handles");
```

**Tab stops:**
1. `handle` — Thread handle variable
2. `handles` — Handle array variable
3. `FunctionName` — Function to execute in a new thread
4. `rc` — Return code variable
5. `120` — Join timeout in seconds

**Why this matters:** HSL supports multi-threaded execution through `Fork()` and `Join()`. `Fork()` creates a new thread running the specified function, and `Join()` waits for one or more threads to complete.

---

### `hsllock` — Lock/Unlock Critical Section

Creates a lock/unlock pattern for uninterruptible execution with error handling.

**Prefix:** `hsllock`

**Output:**
```
lock;
onerror goto LockError;
// critical section
onerror goto 0;
unlock;

LockError:
{
   unlock;
   // handle error
}
```

**Tab stops:**
1. `LockError` — Error handler label
2. `// critical section` — Protected code
3. `// handle error` — Error handling code

**Why this matters:** In HSL, `lock` and `unlock` provide a mechanism for uninterruptible execution, similar to a mutex. The error handler pattern ensures the lock is always released, even if an error occurs inside the critical section.

---

### `break` — Break Statement

Creates a simple `break;` statement.

**Prefix:** `break`

**Output:**
```
break;
```

---

## Snippet Storage Location

Snippets are defined in a JSON file:
```
snippets/hsl.code-snippets
```

The snippet file is registered in `package.json` under `contributes.snippets`:
```json
{
  "language": "hsl",
  "path": "./snippets/hsl.code-snippets"
}
```

---

## Snippet Format

Each snippet follows VS Code's snippet JSON format:

```json
{
  "Snippet Name": {
    "prefix": "trigger text",
    "body": [
      "line 1",
      "line 2 with ${1:placeholder}",
      "line 3"
    ],
    "description": "Description shown in the completion list"
  }
}
```

- **`prefix`** — The text you type to trigger the snippet
- **`body`** — Array of lines that make up the template; `${1:placeholder}` are tab stops
- **`description`** — Shown in the completion list when the snippet is suggested

### Tab Stop Syntax

| Syntax | Meaning |
|--------|---------|
| `$1`, `$2`, etc. | Tab stops — press Tab to move between them |
| `${1:placeholder}` | Tab stop with default text |
| `$0` | Final cursor position after all tab stops |
| `${1:text}` used multiple times | Linked — editing one updates all instances |


# 09 — Diagnostics & Error Checking

The extension provides real-time diagnostic analysis of your HSL code. As you type, the extension scans for common issues and reports them as errors or warnings directly in the editor with red and yellow underlines.

---

## Overview

The diagnostics system is implemented in `diagnostics.ts` and performs the following checks:

1. **Invalid operator detection** — `=+` and `=-` patterns
2. **Variable declaration placement** — declarations must be at the top of their code block
3. **Function call arity validation** — argument count checking against known signatures
4. **Method call arity validation** — argument count checking for element method calls
5. **Format argument validation** — specific checks for `GetTime()` and `GetDate()` arguments
6. **Function declaration/definition pairing** — ensuring prototypes have implementations and vice versa
7. **Unresolved include warnings** — flagging `#include` directives that cannot be resolved

---

## When Diagnostics Run

Diagnostics are refreshed in the following situations:

| Event | Action |
|-------|--------|
| Extension activates | Runs on the currently active editor's document (if it's an HSL file) |
| Document opens | Runs when an HSL file is opened |
| Document changes | Runs on every text change (as you type) |
| Document saves | Runs and also triggers checksum generation |
| Document closes | Clears diagnostics for the closed file |

---

## Diagnostic #1: Invalid Operator Detection

### What It Detects

HSL does **not** have compound assignment operators like `+=` or `-=`. However, developers familiar with other languages often write `=+` or `=-` by mistake. The extension detects these patterns and flags them.

### Patterns Matched

| Pattern | Regex | Error Code |
|---------|-------|------------|
| `=+` (but not `+=`, `=++`, `==`) | `(?<![+\-!=<>])=\+(?!\+\|=)` | `invalid-equals-plus` |
| `=-` (but not `-=`, `=--`, `==`) | `(?<![+\-!=<>])=-(?!-\|=)` | `invalid-equals-minus` |

### How the Regex Works

The regex uses lookbehind and lookahead assertions to avoid false positives:

- **Lookbehind `(?<![+\-!=<>])`** — The `=` must NOT be preceded by `+`, `-`, `!`, `=`, `<`, or `>`. This prevents matching inside `+=`, `-=`, `!=`, `==`, `<=`, `>=`.
- **Lookahead for `+`: `\+(?!\+|=)`** — The `+` must NOT be followed by another `+` (which would make `=++`, a valid assign-pre-increment) or `=` (which would make `+=`).
- **Lookahead for `-`: `-(?!-|=)`** — The `-` must NOT be followed by another `-` (which would make `=--`, a valid assign-pre-decrement) or `=` (which would make `-=`).

### Error Messages

| Pattern | Error Message |
|---------|---------------|
| `=+` | `'=+' is not valid HSL. Did you mean '= +' (assign positive value) or '= ++' (assign pre-increment)? Note: HSL does not have compound assignment operators like '+='` |
| `=-` | `'=-' is not valid HSL. Did you mean '= -' (assign negative value) or '= --' (assign pre-decrement)? Note: HSL does not have compound assignment operators like '-='` |

### Severity

**Error** — These patterns are always wrong in HSL and will cause compilation failures.

### String and Comment Exclusion

The extension builds a set of "ignored ranges" covering all string literals and comments in the document. Any `=+` or `=-` occurrence inside a string or comment is skipped. This is done using the `getIgnoredRanges()` function, which uses a single regex to match `//` line comments, `/* */` block comments, and `"..."` string literals.

---

## Diagnostic #2: Variable Declaration Placement

### What It Detects

In HSL, all variable declarations within a code block must appear **at the top** of that block, before any executable statements. This is a fundamental HSL language rule that differs from languages like C99 or JavaScript where declarations can appear anywhere.

### What Constitutes a "Code Block"

A code block is any of the following:

| Block Type | Example |
|-----------|---------|
| **File scope** | The top level of an HSL file |
| **Function body** | `function MyFunc() void { ... }` |
| **Method body** | `method main() { ... }` |
| **Namespace body** | `namespace MyLib { ... }` |
| **Struct body** | `struct { ... }` |
| **Any `{ }` block** | `if (...) { ... }`, `for (...) { ... }`, etc. |

### What Constitutes a "Declaration"

The extension recognizes variable declarations as lines matching this pattern:

```
[optional modifiers] <type keyword> <identifier>
```

Where:
- **Optional modifiers:** `private`, `static`, `const`, `global`, `synchronized`
- **Type keywords:** `variable`, `string`, `sequence`, `device`, `resource`, `dialog`, `object`, `timer`, `event`, `file`, `char`, `short`, `long`, `float`

### Rules

1. Declarations at the top of a code block (before any executable code) are valid
2. Declarations after executable code in the same block are invalid
3. `#include` directives and preprocessor lines do not count as executable code
4. Namespace headers do not count as executable code in their enclosing scope
5. Function/method definitions DO count as executable code in their enclosing scope
6. Empty lines and comments are ignored
7. Each nested `{ }` opens a new code block with its own declaration section

### Special Case: Namespace Include Preambles

A common HSL pattern wraps `#include` directives in namespace blocks:

```
namespace _Method { #include "MyLib.hsl" }
```

The extension recognizes these "include preamble namespaces" and excludes them from the declaration placement check. A namespace block is treated as a preamble if it contains only `#include` directives and no other executable code.

### Error Message

```
Variable declarations must appear at the top of the <scope>, before any executable code.
In HSL, variables must be declared at the beginning of each code block.
```

Where `<scope>` is "function scope", "namespace scope", "code block", etc.

### Error Code

`declaration-not-at-top`

### Severity

**Error** — This will cause HSL compilation to fail.

### Example

```
function MyFunc() void
{
    variable x;        // ✅ Valid — at the top
    variable y;        // ✅ Valid — still at the top

    x = 5;             // Executable code — declarations can no longer appear

    variable z;        // ❌ ERROR — declaration after executable code

    if (x > 0)
    {
        variable a;    // ✅ Valid — top of a new code block
        a = x + 1;
        variable b;    // ❌ ERROR — declaration after executable code in this block
    }
}
```

---

## Diagnostic #3: Function Call Arity Validation

### What It Detects

The extension checks that function calls pass the correct number of arguments based on the function's known signature.

### How It Works

1. **Build arity rules** — For every known function (built-in, element method, local, and library), the extension computes the minimum and maximum number of arguments and whether the function is variadic (accepts unlimited arguments via `...`)
2. **Mask string/comment content** — The document text is processed to blank out string contents and comments, preventing false matches inside literals
3. **Find function calls** — A regex `\b[A-Za-z_]\w*(?:::[A-Za-z_]\w*)*\s*\(` finds all function call sites
4. **Count top-level arguments** — For each call, the extension finds the matching closing parenthesis and counts the comma-separated arguments, respecting nesting (parentheses, brackets, braces) and string/comment boundaries
5. **Validate against arity rules** — The argument count is compared against the function's arity rule

### Arity Rule Parsing

Function signatures use bracket notation for optional parameters:

| Signature | Min Args | Max Args | Variadic |
|-----------|----------|----------|----------|
| `(x)` | 1 | 1 | No |
| `(x, y)` | 2 | 2 | No |
| `(x [,y])` | 1 | 2 | No |
| `(x [,y] [,z])` | 1 | 3 | No |
| `([...])` | 0 | ∞ | Yes |
| `(source, action, status [, ...])` | 3 | ∞ | Yes |

### Sources of Arity Rules (in priority order)

1. **Built-in functions** — Parsed from `BUILTIN_FUNCTIONS` in `builtins.ts`
2. **Element methods** — Parsed from `ELEMENT_FUNCTIONS` in `builtins.ts`
3. **Local functions** — Extracted from `function` declarations in the current document
4. **Library functions** — Extracted from the `HslIndexService`'s visible symbol context

### Exclusions

The following are NOT flagged:

- **Declaration contexts** — Lines starting with `function`, `method`, `namespace`, or `variable` are recognized as declarations, not function calls
- **Method calls** (`.Method()`) — These are handled by Diagnostic #4 instead
- **Unknown functions** — If the function is not in any known arity map, it is silently skipped
- **Calls where element methods accept the count** — If a function named `CreateObject` is called with a different argument count than a library definition, but the system element method `object.CreateObject()` accepts that count, the call is allowed

### Error Message

```
Function '<name>' expects <expected>, but <actual> argument(s) were provided.
```

Where `<expected>` is formatted as:
- `exactly 1 argument`
- `exactly 3 arguments`
- `2 to 4 arguments`
- `3 or more arguments`
- `zero or more arguments`

### Error Code

`invalid-function-arity`

### Severity

**Error**

---

## Diagnostic #4: Method Call Arity Validation

### What It Detects

The extension checks method calls (calls made with the `.Method()` syntax) against the known element method signatures.

### How It Differs From Diagnostic #3

- Method calls are detected via the pattern `identifier.Method(`
- The extension cannot determine the **type** of the receiver object — it only knows the method name
- Because of this type uncertainty, multiple arity rules may exist for the same method name (e.g., `Open` exists for both `file` and other objects with different parameter counts)
- The call is flagged only if **no** known arity rule for any object type matches the argument count

### Fallback to Library Rules

If no element method arity rule matches but a library-parsed function with the same name does match, the call is allowed. This handles cases where user-defined classes may define methods with the same name.

### Error Message

```
Method '<name>' expects <expected>, but <actual> argument(s) were provided.
Note: the receiver's object type could not be determined; this may be a false positive
if the object defines its own '<name>' method.
```

### Error Code

`invalid-method-arity`

### Severity

**Warning** — Because the receiver type is unknown, this may be a false positive.

---

## Diagnostic #5: Format Argument Validation

### What It Detects

The `GetTime()` and `GetDate()` functions require a **string** format argument (e.g., `"%H:%M:%S"`). Passing a numeric value or boolean is always wrong. The extension checks if the argument is "obviously" not a string literal.

### What Counts as "Obviously Non-String"

| Value | Non-String? | Example |
|-------|-------------|---------|
| Numeric literal | Yes | `GetTime(42)` |
| `hslTrue` / `hslFalse` | Yes | `GetDate(hslTrue)` |
| String literal | No | `GetTime("%H:%M")` |
| Variable | No (could be a string) | `GetTime(myFormat)` |

### Error Code

`invalid-format-argument`

### Severity

**Error**

---

## Diagnostic #6: Function Declaration/Definition Pairing

### What It Detects

In HSL, functions must have both a **declaration** (prototype) and a **definition** (implementation). The extension scans the current file and flags:

1. **Missing definition** — A function prototype (`function Name(...) type;`) exists but no implementation (`function Name(...) type { ... }`)
2. **Missing declaration** — A function implementation exists but no prototype
3. **Duplicate definitions** — Two or more implementations of the same function

### How Functions Are Matched

Functions are matched by a **signature key** composed of:

- **Modifiers** — `private`, `static` (normalized)
- **Namespace prefix** — Fully qualified namespace path
- **Function name** — Case-insensitive
- **Parameter types** — Normalized to type names only (names and defaults stripped)
- **Return type** — Case-insensitive

Two function headers match if and only if all five components are identical.

### Parameter Normalization

The extension normalizes parameter lists by extracting only the type information:

| Raw Parameters | Normalized |
|---------------|-----------|
| `variable i_count` | `variable` |
| `variable& o_result` | `variable&` |
| `variable arr[]` | `variable[]` |
| `string name, variable count` | `string,variable` |
| `void` | (empty) |

### Error Codes

| Error Code | Description |
|------------|-------------|
| `missing-function-definition` | Prototype exists, no implementation |
| `missing-function-declaration` | Implementation exists, no prototype |
| `duplicate-function-definition` | Multiple implementations of the same function |

### Severity

**Error** for all three cases.

### Scope

This check operates on a **single file** only. It does not check across files (e.g., a declaration in a `.hsl` header paired with a definition in a `.hs_` source file). Cross-file pairing is a VENUS compiler responsibility.

---

## Diagnostic #7: Unresolved Include Warnings

### What It Detects

When the `HslIndexService` processes completion requests, it also checks all `#include` directives in the current file and flags any that cannot be resolved to an actual file on disk.

### Resolution Logic

1. **Absolute paths** — Checked for existence directly
2. **Relative paths** — Resolved relative to the library root (`hsl.libraryRoot` setting) and checked for existence

### Error Message

```
Unable to resolve include target "<target>" from library root "<root>".
```

### Source

`hsl-intellisense` (separate diagnostic collection from the main `hsl` diagnostics)

### Severity

**Warning** — The included file might be on a different machine or network path not accessible from the current environment.

---

## How Ignored Ranges Work

Many diagnostics need to skip patterns found inside strings and comments. The extension builds an "ignored ranges" array by scanning the full document text with a single regex:

```regex
\/\/[^\n]*|\/\*[\s\S]*?\*\/|"(?:[^"\\]|\\.)*"
```

This matches:
- `//` line comments (everything until end of line)
- `/* */` block comments (everything between the delimiters, including newlines)
- `"..."` string literals (everything between quotes, including escaped characters like `\"`)

Each match produces an `OffsetRange` with `start` and `end` offsets. Before reporting any diagnostic, the extension checks whether the offending pattern falls within any ignored range.

### Arity-Specific Masking

For arity checking, a more nuanced masking is used:
- **Comments** — Entire content is blanked out (replaced with spaces, preserving newlines)
- **Strings** — Only the **content** between the quotes is blanked out; the quote characters themselves are preserved. This ensures that the string is still recognized as a single argument in comma counting.

---

## Block Marker Auto-Correction on Save

For `.hsl` **method files** (not libraries), the save event handler also triggers automatic block marker correction before the checksum is generated. This is implemented in `medGenerator.ts` via the `correctBlockMarkersOnSave()` function.

### What It Does

1. **Renumbers block marker rows** — ensures all step opening markers have sequential row numbers (1, 2, 3, ...), fixing any gaps caused by manual step insertion or deletion
2. **Syncs the `.med` file** — rebuilds the companion binary `.med` file from the corrected `.hsl` content, keeping the Method Editor's visual flowchart in sync

### Three-Layer Safety Guard

Block marker correction is **only** applied when all three conditions are met:

| Guard | Check | Purpose |
|-------|-------|---------|
| **1. Extension check** | File ends in `.hsl` | Skips `.sub`, `.hs_`, and other file types |
| **2. Content check** | File already contains step block markers | Skips library files (which never have markers) |
| **3. Companion check** | A `.med` or `.smt` file exists alongside | Skips orphaned/standalone files |

This ensures library files like `ArrayTable.hsl` and `HSLStrLib.hsl` are never modified. See [[Hamilton HSL Block Marker Specification & SDK]] for full details on block markers, CLSID registry, and the `.med` format.

### On-Save Sequencing

```
Save Event
  ├─ correctBlockMarkersOnSave()     ← renumber rows + rebuild .med
  │    ├─ Guard 1: Is .hsl file?
  │    ├─ Guard 2: Has step markers?
  │    ├─ Guard 3: Has .med/.smt?
  │    ├─ renumberBlockMarkers()     ← fix row numbers
  │    └─ syncMedFromHsl()           ← update .med binary
  └─ SetFileValidation()            ← CRC-32 checksum update (COM)
```

---

## Checksum Generation on Save

In addition to diagnostics and block marker correction, the save event handler triggers Hamilton checksum generation:

1. When an HSL file is saved, the extension invokes the 32-bit PowerShell (`SysWOW64\WindowsPowerShell`)
2. A PowerShell command creates the Hamilton `HxSecurityCom` COM object
3. The `SetFileValidation` method is called on the saved file with comment delimiter `//`
4. This appends or updates the checksum at the end of the file

See section **11 - Automatic Checksum Generation** for full details.


# 10 — Library Indexing and Discovery

The extension provides IntelliSense for not just built-in functions but also for user-written and library-provided functions across the entire Hamilton library tree. This page explains how the library indexing system works.

---

## Overview

The Hamilton ecosystem stores reusable HSL code in a central Library folder. Each HSL file in this folder can define functions and namespaces that other files `#include`. The extension's **Library Indexing** system:

1. **Discovers** all `.hsl` and `.hs_` files under the library root
2. **Parses** each file to extract function signatures, namespaces, and documentation
3. **Caches** the results to disk for fast startup
4. **Resolves** `#include` chains to determine which symbols are visible in any given file

All of this is implemented in `src/hslIntellisense.ts` via the `HslIndexService` class.

---

## The Library Root

The library root is the directory tree the extension indexes. It defaults to:

```
C:\Program Files (x86)\Hamilton\Library
```

This can be overridden via the VS Code setting:

```json
{
    "hsl.libraryRoot": "D:\\MyHamilton\\Library"
}
```

The setting accepts an absolute path. If the path does not exist, the extension logs a warning and provides no library completions.

---

## How Indexing Works

### Step 1: Walking the File Tree

The `walkHslFiles(dir)` function recursively traverses the library root:

```
walkHslFiles("C:\\Program Files (x86)\\Hamilton\\Library")
  → finds all *.hsl and *.hs_ files
  → returns array of absolute file paths
```

It uses Node.js `fs.readdirSync` with `recursive: true` and filters by extension (`.hsl` or `.hs_`).

### Step 2: Parsing Each File

For each discovered file, `parseFunctionsAndNamespaces(filePath, text)` extracts:

| Symbol Type | What Is Extracted |
|-------------|-------------------|
| **Functions** | Name, parameters (with types and defaults), return type, documentation comment |
| **Namespaces** | Namespace blocks and their contained functions |
| **Include Paths** | `#include` directives for dependency resolution |

#### Sanitization

Before parsing, the source text is **sanitized** by `sanitizeForParsing(text)`:

- String literals (both `"..."` and `'...'`) are replaced with spaces
- Line comments (`// ...`) are preserved as-is for doc extraction
- Block comments (`/* ... */`) are replaced with spaces

This prevents false matches on function-like patterns inside strings or comments.

#### Function Extraction Regex

The parser uses a regex pattern to find function declarations:

```
function <name> ( <params> ) [<returnType>] {
```

It captures:
- **Function name** — including namespace-qualified names (e.g., `MyLib::Init`)
- **Parameter list** — comma-separated, with optional type annotations and default values
- **Return type** — the token after `)` if present (e.g., `variable`, `void`)
- **Documentation** — the comment block immediately above the function declaration

#### Namespace Extraction

Namespace blocks are detected with:

```
namespace <name> { ... }
```

Functions inside namespaces are stored with their fully qualified name: `Namespace::FunctionName`.

### Step 3: Building the Global Index

The `ensureGlobalIndex()` method orchestrates the full indexing process:

1. Check if a valid cache exists (see Caching below)
2. If no cache, call `walkHslFiles()` to get all file paths
3. For each file, read its content and call `parseFunctionsAndNamespaces()`
4. Store results in the `globalIndex` map: `Map<filePath, ParsedFile>`
5. Write cache to disk

The `ParsedFile` structure for each file contains:

| Field | Type | Description |
|-------|------|-------------|
| `functions` | `FunctionSymbol[]` | All functions defined in the file |
| `namespaces` | `string[]` | All namespace names |
| `includes` | `string[]` | Resolved `#include` paths |
| `mtime` | `number` | File modification time (for cache validation) |

### Step 4: Cache Management

To avoid re-indexing on every VS Code startup, the extension caches the global index:

- **Cache location:** Stored in the VS Code global storage path as a JSON file
- **Cache key:** Based on the library root path
- **Invalidation:** The cache is invalidated when:
  - Any file's modification time (`mtime`) has changed
  - The library root setting changes
  - The cache file is missing or corrupt

On a fresh install or after cache invalidation, indexing can take several seconds for large library trees (thousands of files). A progress notification is shown during this process.

---

## Include Resolution

When you open an HSL file, the extension needs to know which library symbols are visible. This is determined by following the `#include` chain.

### How `#include` Works in HSL

```hsl
#include "HSLTrcLib.hsl"
#include "C:\\Program Files (x86)\\Hamilton\\Library\\HSLStrLib.hsl"
```

Includes can be:
- **Relative** — resolved relative to the current file's directory
- **Absolute** — a full Windows path
- **Library-relative** — resolved relative to the library root

### The Resolution Algorithm

`getVisibleSymbolContext(document)` performs these steps:

1. **Parse the current file** to find all `#include` directives
2. **Resolve each include path** to an absolute file path
3. **Look up each resolved path** in the global index
4. **Recursively follow** includes from included files (transitive closure)
5. **Collect all function symbols** from the current file and all reachable files
6. **Deduplicate** — if the same function name appears in multiple files, all definitions are kept but system builtins always take priority

The result is a `SymbolContext` containing all functions visible at the cursor position.

### Include Path Resolution Rules

The extension tries multiple strategies to resolve an include path:

1. **Absolute path** — if the path starts with a drive letter, use it directly
2. **Relative to current file** — join with the directory of the file being edited
3. **Relative to library root** — join with the configured library root
4. **Basename search** — if no direct match, search the global index for a file with the same basename

This flexible resolution handles the variety of include styles used in Hamilton projects.

---

## Symbol Priority

When multiple sources define symbols with the same name, the extension uses a priority system:

| Priority | Source | Example |
|----------|--------|---------|
| 1 (Highest) | System built-in functions | `Abs()`, `Trace()` |
| 2 | System element methods | `sequence.GetTotal()` |
| 3 | Current file functions | Functions defined in the active editor |
| 4 | Included library functions | Functions from `#include`'d files |
| 5 (Lowest) | Global index functions | All other library functions |

The `SYSTEM_BUILTIN_NAME_SET` and `SYSTEM_ELEMENT_SYMBOL_MAP` are used to ensure system definitions always override library-parsed definitions. This prevents a library file from "shadowing" a built-in function with an incorrect signature.

---

## Auto-Include Insertion

When you accept a completion item for a function that comes from the global index (not already included), the extension can automatically insert the `#include` directive:

### How It Works

1. User types a function name and sees it in the completion list
2. The completion item is tagged with its source file path
3. On acceptance, the extension checks if the source file is already in the current file's include chain
4. If not, it inserts a `#include` directive at the top of the file

### Include Style Matching

The extension detects the include style already in use in the file:

- If existing includes use **absolute paths**, the new include uses an absolute path
- If existing includes use **relative paths** (e.g., `"HSLStrLib.hsl"`), the new include uses a relative path
- If no existing includes, it defaults to an absolute path

### Example

Before accepting completion:
```hsl
#include "HSLTrcLib.hsl"

method Main() {
    // user types StrF|
}
```

After accepting `StrFillLeft` from `HSLStrLib.hsl`:
```hsl
#include "HSLTrcLib.hsl"
#include "HSLStrLib.hsl"

method Main() {
    StrFillLeft(
}
```

---

## The Parse Cache

Beyond the global index cache, the extension also maintains a **per-file parse cache** to avoid re-parsing files that haven't changed:

| Cache | Scope | Invalidation | Purpose |
|-------|-------|--------------|---------|
| Global Index Cache | Entire library tree | File mtime changes | Avoid re-indexing library on startup |
| Per-File Parse Cache | Individual files | File content changes | Avoid re-parsing unchanged includes |

The per-file cache stores the parsed `FunctionSymbol[]` for each file path, keyed by a hash of the file content. When a file is included, the extension checks if it has already been parsed with the same content; if so, the cached result is used.

---

## Performance Considerations

| Scenario | Impact | Mitigation |
|----------|--------|------------|
| Large library (10,000+ files) | Initial indexing may take 10-30 seconds | Progress indicator shown; results cached |
| Many `#include` chains (deep) | Recursive resolution could be slow | Results cached per-file; transitive closure computed once |
| File saved externally | Index may be stale | Re-index triggered on file change events |
| Library root change | Full re-index required | Automatic on setting change |

---

## Data Flow Diagram

```
┌──────────────┐
│ Library Root  │
│ (file system) │
└──────┬───────┘
       │ walkHslFiles()
       ▼
┌──────────────────┐
│ File Path List    │
│ [*.hsl, *.hs_]   │
└──────┬───────────┘
       │ read + parseFunctionsAndNamespaces()
       ▼
┌──────────────────┐
│ Global Index      │
│ Map<path, parsed> │
└──────┬───────────┘
       │ ensureGlobalIndex() + cache
       ▼
┌──────────────────┐
│ Cached JSON       │
│ (global storage)  │
└──────────────────┘

On file open/edit:

┌──────────────────┐
│ Current Document  │
└──────┬───────────┘
       │ getVisibleSymbolContext()
       ▼
┌──────────────────┐     ┌──────────────┐
│ Parse #includes   │────►│ Global Index  │
│ Resolve paths     │     │ (lookup)      │
└──────┬───────────┘     └──────────────┘
       │ collect symbols
       ▼
┌──────────────────┐
│ SymbolContext     │
│ (visible funcs)   │
└──────┬───────────┘
       │
       ▼
  Completion / Hover / Signature Help
```

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| No library completions appear | Library root not configured or not found | Set `hsl.libraryRoot` to the correct path |
| Stale completions after library update | Cache not invalidated | Reload VS Code window (`Ctrl+Shift+P` → "Reload Window") |
| Slow startup with progress bar | First-time indexing of large library | Normal; subsequent startups use the cache |
| Missing function from a specific library | File not parsed or include not resolved | Ensure the file is in the library root and uses standard HSL syntax |


# 11 — Automatic Checksum Generation

Hamilton instruments require that all HSL files pass a security validation (checksum) before they can be executed. This extension automatically generates the required checksum every time you save an HSL file, eliminating the need to run a separate tool.

---

## Why Checksums Exist

Hamilton's runtime environment enforces file integrity via a COM-based security system. Each `.hsl` and `.hs_` file must contain a valid checksum embedded in the file. If the checksum is missing or invalid, the Hamilton software will refuse to load or execute the file.

This serves two purposes:
1. **Integrity verification** — ensures the file has not been modified outside of authorized editors
2. **Audit compliance** — supports GxP/regulatory requirements in pharmaceutical and clinical lab environments

---

## How the Extension Handles It

### Trigger

The checksum is generated **automatically on every file save** for files with language ID `hsl` (extensions `.hsl`, `.hs_`, `.sub`).

### Mechanism

The checksum generation is implemented in the `refreshDiagnostics()` function in `src/diagnostics.ts`. When a file save event is detected:

1. The file path is extracted from the saved document
2. A PowerShell command is constructed to invoke the Hamilton security COM object
3. The command is executed in a hidden terminal

### The PowerShell Command

```powershell
C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "& { $obj = New-Object -ComObject 'Hamilton.HxSecurityCom'; $obj.SetFileValidation('<filePath>') }"
```

#### Why SysWOW64?

The Hamilton COM object (`Hamilton.HxSecurityCom`) is a **32-bit COM component**. On 64-bit Windows:

- VS Code runs as a 64-bit process
- The default PowerShell is 64-bit and cannot load 32-bit COM objects
- `SysWOW64` contains the 32-bit version of PowerShell
- Using the explicit `SysWOW64` path ensures the 32-bit COM object loads correctly

#### Command Breakdown

| Part | Purpose |
|------|---------|
| `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe` | 32-bit PowerShell executable |
| `-NoProfile` | Skips loading the user's PowerShell profile (faster startup) |
| `-ExecutionPolicy Bypass` | Allows the inline script to run without execution policy restrictions |
| `-Command "& { ... }"` | Executes the script block inline |
| `New-Object -ComObject 'Hamilton.HxSecurityCom'` | Creates an instance of the Hamilton security COM object |
| `$obj.SetFileValidation('<filePath>')` | Calls the checksum generation method with the saved file's path |

### Execution Context

The PowerShell command runs via VS Code's `vscode.commands.executeCommand('workbench.action.terminal.sendSequence', ...)` mechanism. This:

- Sends the command to the active terminal
- Does not open a new visible terminal window
- Runs asynchronously (does not block the editor)

---

## The .NET Utility (Alternative)

The repository also includes a .NET utility in `dotnet/AddCheckSum/` that performs the same operation as a standalone executable.

### Source: Program.cs

```csharp
using HxSecurityComLib;

namespace AddCheckSum
{
    class Program
    {
        static void Main(string[] args)
        {
            String filepath = args[0];
            HxSecurityCom securityCom = new HxSecurityCom();
            securityCom.SetFileValidation(filepath);
        }
    }
}
```

### How It Works

1. Takes a file path as a command-line argument
2. Creates an instance of `HxSecurityCom` via COM interop
3. Calls `SetFileValidation()` to generate and embed the checksum

### When to Use It

This utility is provided as an alternative for scenarios where:
- You need to add checksums in bulk from the command line
- You're integrating checksum generation into a CI/CD pipeline
- The PowerShell-based approach doesn't work in your environment

### Building the Utility

The utility is a .NET Framework project:

```
dotnet/AddCheckSum/AddCheckSum.csproj
```

It requires:
- .NET Framework (version specified in project file)
- Hamilton software installed (for the `HxSecurityComLib` COM reference)
- Build with Visual Studio or `msbuild`

---

## Prerequisites

For the automatic checksum to work, the following must be true:

| Requirement | Details |
|-------------|---------|
| **Hamilton software installed** | The `Hamilton.HxSecurityCom` COM object must be registered on the system |
| **Windows OS** | COM objects are Windows-specific |
| **32-bit COM registration** | The COM object must be registered in the 32-bit registry hive |
| **PowerShell available** | The 32-bit PowerShell must exist at the `SysWOW64` path |

### What Happens If Hamilton Is Not Installed

If the COM object is not available:
- The PowerShell command will fail silently
- No checksum is embedded in the file
- The file will fail Hamilton's security validation when loaded on an instrument
- The extension continues to function normally for all other features

---

## Checksum and the Edit Workflow

```
┌─────────────────┐
│ User edits file  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ User saves file  │  (Ctrl+S)
│ onDidSave event  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│ refreshDiagnostics() called     │
│ with TextDocumentChangeReason   │
└────────┬────────────────────────┘
         │
    ┌────┴────┐
    │ Is save │
    │ event?  │
    └────┬────┘
     yes │
         ▼
┌─────────────────────────────────┐
│ correctBlockMarkersOnSave()     │
│ (method .hsl files only)        │
│ → Renumber step rows            │
│ → Rebuild .med binary           │
└────────┬────────────────────────┘
         │
         ▼
┌─────────────────────────────────┐
│ Execute 32-bit PowerShell       │
│ → New-Object Hamilton.HxSecCom  │
│ → SetFileValidation(path)       │
└────────┬────────────────────────┘
         │
         ▼
┌─────────────────────────────────┐
│ Checksum embedded in file       │
│ File is now valid for Hamilton  │
└─────────────────────────────────┘
```

---

## CRC-32 Algorithm Details

The checksum used by Hamilton is a standard **CRC-32** with the following parameters:

| Parameter | Value |
|-----------|-------|
| Polynomial | `0xEDB88320` (reflected/LSB-first) |
| Initial value | `0xFFFFFFFF` |
| Final XOR | `0xFFFFFFFF` |
| Encoding | **latin1** (ISO 8859-1) — not UTF-8 |

### Why latin1?

Using UTF-8 encoding produces incorrect checksums for files containing non-ASCII bytes (e.g., `0xa8` which appears in some Hamilton files). The Hamilton COM object reads files as raw byte streams in the latin1/Windows-1252 encoding family.

### Checksum Footer Format

```
// $$author=NAME$$valid=N$$time=YYYY-MM-DD HH:MM$$checksum=XXXXXXXX$$length=NNN$$
```

The CRC-32 input data is: all file content before the checksum line, concatenated with the checksum line prefix up to and including `checksum=`.

### Validation

The extension's native CRC-32 implementation (in `blockMarkers.ts`) has been validated against **244+ Hamilton-shipped files**. For a complete specification, see [[Hamilton HSL Block Marker Specification & SDK#CRC-32 Checksum]].

---

## Security Considerations

- The COM object modifies the file on disk (writes the checksum into it)
- The extension does not validate whether the checksum was successfully generated
- No user credentials or sensitive data are transmitted
- The COM call is local only — no network communication

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "Cannot create COM object" error in terminal | Hamilton software not installed | Install Hamilton VANTAGE/STAR software |
| Checksum not generated on save | Extension not activated or file not recognized as HSL | Check file extension is `.hsl`, `.hs_`, or `.sub` |
| "Access denied" on 32-bit PowerShell | Restrictive execution policy or permissions | Run VS Code as administrator or adjust execution policy |
| File rejected by Hamilton runtime | Checksum generation failed silently | Run the checksum manually using the .NET utility or Hamilton Method Editor |


# 12 — Keywords Reference

HSL defines a set of language-level keywords that are not functions but control flow and execution directives. The extension provides auto-completion and documentation for all of them.

---

## Keyword List

### `break`

**Category:** Control Flow

Exits the innermost enclosing `loop`, `for`, or `while` block immediately.

```hsl
loop (10) {
    if (condition) break;
}
```

---

### `return`

**Category:** Control Flow

Exits the current function and optionally returns a value to the caller.

```hsl
function MyFunc() variable {
    return (42);
}
```

---

### `abort`

**Category:** Control Flow

Terminates the current task. If called from the main task, terminates the entire method.

```hsl
if (fatalError) abort;
```

---

### `onerror`

**Category:** Error Handling

Defines an error handler block. When a runtime error occurs, execution jumps to the `onerror` block in the current scope.

```hsl
onerror goto ErrorHandler;
// ... code ...
ErrorHandler: {
    // handle error
    resume next;
}
```

---

### `resume`

**Category:** Error Handling

Used within an `onerror` handler to specify how execution should continue:

- `resume next;` — continues from the statement after the one that caused the error
- Can also be used to re-try the failing operation

```hsl
onerror goto Handler;
// ...
Handler: {
    err.Clear();
    resume next;
}
```

---

### `loop`

**Category:** Iteration

Repeats a block of statements a specified number of times (or indefinitely with `loop (0)`).

```hsl
loop (5) {
    // executes 5 times
}
```

---

### `next`

**Category:** Iteration

Skips the remaining statements in the current loop iteration and jumps to the next iteration.

```hsl
loop (10) {
    if (skipCondition) next;
    // process
}
```

---

### `lock`

**Category:** Concurrency

Acquires an exclusive lock on a named or global lock object. Blocks if the lock is already held by another task.

```hsl
lock ("myLock") {
    // critical section
}
```

---

### `unlock`

**Category:** Concurrency

Releases a previously acquired lock. Typically used when the `lock` block syntax is not used.

```hsl
unlock ("myLock");
```

---

### `pause`

**Category:** Execution Control

Pauses execution of the current task. Execution can be resumed from the Hamilton runtime environment.

```hsl
pause;
```

---

### `goto`

**Category:** Control Flow

Transfers execution to a labeled statement. Used primarily in error handling patterns.

```hsl
onerror goto ErrorLabel;
// ...
ErrorLabel: {
    // handler
}
```

---

## How These Are Provided by the Extension

Keywords are defined in the `KEYWORDS` array in `src/builtins.ts`. Each entry has:

| Property | Type | Description |
|----------|------|-------------|
| `label` | `string` | The keyword text |
| `detail` | `string` | Category label shown in completion list |
| `documentation` | `string` | Longer description shown in hover |

They are registered as `CompletionItemKind.Keyword` and appear in the auto-completion list with distinct keyword icons, separate from functions and methods.

---

## Diagnostics Interaction

Keywords do not have arity checks since they are not function calls. However, some interact with diagnostics:

- `onerror` and `resume` affect how the extension tracks error handling scope
- `break` and `next` are valid only inside loop constructs
- `return` may appear in function bodies

The extension does not currently validate keyword placement or scope legality — those errors are caught by the Hamilton compiler at build time.


# 13 — Built-in Functions Reference

This is a complete reference of all HSL built-in functions provided by the extension for auto-completion, signature help, and hover documentation. These are system-level functions available in any HSL program without requiring `#include` directives.

---

## Trigonometric Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `Sin` | `(x)` | Returns the sine of x (x in radians, integer or float) |
| `Cos` | `(x)` | Returns the cosine of x (x in radians, integer or float) |
| `Tan` | `(x)` | Returns the tangent of x (x in radians, integer or float) |
| `ASin` | `(x)` | Returns the arcsine of x (x must be in [-1, 1]; undefined otherwise) |
| `ACos` | `(x)` | Returns the arccosine of x (x must be in [-1, 1]; undefined otherwise) |
| `ATan` | `(x)` | Returns the arctangent of x |

---

## Math Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `Exp` | `(x)` | Returns e raised to the power x |
| `Log` | `(x)` | Returns the natural logarithm ln(x); x must be > 0 |
| `Log10` | `(x)` | Returns the base-10 logarithm log10(x); x must be > 0 |
| `Ceiling` | `(x [,returnFloat])` | Returns the smallest integer not smaller than x. If `returnFloat` is non-zero, returns float type |
| `Floor` | `(x [,returnFloat])` | Returns the largest integer not larger than x. If `returnFloat` is non-zero, returns float type |

---

## Conversion Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `IStr` | `(inum)` | Converts integer `inum` to its string representation |
| `FStr` | `(fnum [,languageSpecific] [,precision])` | Converts float `fnum` to string. `languageSpecific`: use locale decimal symbol. `precision`: significant digits (default 7) |
| `IVal` | `(istr)` | **(Obsolete — use IVal2)** Converts string to integer. Returns 0 if unconvertible |
| `IVal2` | `(istr)` | Converts string to integer; generates runtime error on failure |
| `FVal` | `(fstr)` | **(Obsolete — use FVal2)** Converts string to float. Returns 0 if unconvertible |
| `FVal2` | `(fstr)` | Converts string to float; generates runtime error on failure |

---

## Tracing Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `Trace` | `([...])` | Traces variable argument list (integers, floats, strings) to the Hamilton trace output |
| `FormatTrace` | `(source, action, status [, ...])` | Traces formatted strings. Status: 1=start, 2=complete, 3=error, 4=progress, 5=completeWithError |

---

## UI Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `InputBox` | `(prompt, title, type [,default] [,timeout])` | Displays an input dialog. Types: hslInteger, hslFloat, hslString. Returns the entered value |
| `MessageBox` | `(message, title [, type] [,timeout])` | Displays a message box. Returns button ID (hslOK, hslCancel, etc.) |

---

## Process & Threading Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `Shell` | `(pathname, windowstyle, concurrency [,eventObj] [,exitCode])` | Runs an executable program. Window styles: hslHide, hslShow, etc. Returns non-zero on success |
| `Fork` | `(entryPoint)` | Creates a new thread running `entryPoint` function. Returns thread handle (0 on failure) |
| `Join` | `(handles, timeout)` | Waits for threads to complete. Returns non-zero on success, 0 on timeout |

---

## Type Inspection

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetType` | `(var)` | Returns type of variable's value: "i" (integer), "f" (float), "s" (string), "" (no type) |

---

## Date / Time Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetTime` | `(format)` | Returns formatted current time. Codes: %H, %I, %M, %p, %S, %X. Default: "%H:%M:%S" |
| `GetDate` | `(format)` | Returns formatted current date. Codes: %a, %A, %b, %B, %d, %m, %x, %y, %Y. Default: "%Y-%m-%d" |

---

## File / Path Info Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetMethodFileName` | `()` | Returns path of the topmost HSL source file (usually the method file) |
| `GetFileName` | `()` | Returns path of the current HSL source file |
| `GetFunctionName` | `()` | Returns name of the currently executing function |
| `GetLineNumber` | `()` | Returns current line number of the HSL source |
| `GetRowNumber` | `()` | Returns current row number ("0" if no row info) |
| `GetColumnNumber` | `()` | Returns current column number ("0" if no column info) |

---

## System Path Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetBinPath` | `()` | Returns the Vector binary path (e.g., `C:\Program Files\HAMILTON\Bin`) |
| `GetConfigPath` | `()` | Returns the Vector configuration path |
| `GetLabwarePath` | `()` | Returns the Vector labware path |
| `GetLibraryPath` | `()` | Returns the Vector library path |
| `GetMethodsPath` | `()` | Returns the Vector methods path (deck layouts and methods) |
| `GetLogFilesPath` | `()` | Returns the Vector log files path |
| `GetSystemPath` | `()` | Returns the Vector system path |

---

## System Info Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetLanguage` | `()` | Returns the Vector language (three-letter ISO 639 code) |
| `GetIVDSystem` | `()` | Returns IVD System installed flag (0 or 1) |
| `GetUniqueRunId` | `()` | Returns unique ID of the current run |
| `GetHWnd` | `()` | Returns the application's main window handle |

---

## File Search

| Function | Signature | Description |
|----------|-----------|-------------|
| `SearchPath` | `(fileName)` | Searches for a file in current dir, Methods, Library, and PATH. Returns found path or empty string |

---

## Sequence Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `AlignSequences` | `(maxOnly [, ...])` | Aligns max positions of sequences. Takes variable sequence-multiplicity pairs |

---

## User Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetUserName` | `()` | Returns the name of the currently logged-on user |

---

## Checksum Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `AddCheckSum` | `(fileName, commentDelimiter)` | Computes and appends checksum to a file. Returns non-zero on success |
| `VerifyCheckSum` | `(fileName)` | Verifies the checksum of a file. Returns non-zero if valid |


# 14 — Instrument Step Parameter Hover Tooltips

## Overview

When you hover over a device step call in HSL code, the extension reads the companion `.stp` binary file and displays the step's full pipetting parameters as a rich Markdown tooltip. This surfaces information that is otherwise hidden in the binary `.stp` file and only visible through the Hamilton Method Editor's GUI.

## What It Does

Given an HSL line like:

```hsl
arrRetValues = ML_STAR._827392A0_B7E8_4472_9ED3_B45B71B5D27A("89a59053_b35c_4f52_8b2411eb1cf98914"); // Head96Aspirate
```

Hovering over the device step call shows a tooltip with:

- **Step Type** (e.g., Head96Aspirate)
- **Sequence** and counting mode
- **Liquid Class** name
- **Volume** (aspirate or dispense)
- **Mix** settings (volume × cycles)
- **Submerge Depth** (mm)
- **LLD** mode and sensitivity
- **Liquid Following** on/off
- **Retract Distance** (mm)
- **Dispense Mode** (Jet / Surface Empty / Drain Tip)
- **Eject Position** (for TipEject steps)
- **Channel Count** (for TipPickUp steps)

## How It Works

### Step 1: Line Pattern Matching

The extension matches device step calls using this regex:

```
(\w+)\._([0-9A-Fa-f]{8}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{12})\s*\(\s*"([0-9a-f_]+)"\s*\)
```

This captures: (1) the device variable, (2) the CLSID, and (3) the step instance GUID.

### Step 2: CLSID → Step Type

The CLSID is looked up in a static map of 15 known Hamilton step types (Initialize, Aspirate, Dispense, TipPickUp, TipEject, LoadCarrier, UnloadCarrier, MoveAutoLoad, GetLastLiquidLevel, Head96TipPickUp, Head96Aspirate, Head96Dispense, Head96TipEject, EasyHead96Aspirate, EasyHead96Dispense).

### Step 3: .stp File Discovery

The extension finds the `.stp` file by replacing the `.hsl` extension with `.stp`. If no direct match exists, it scans the same directory for any `.stp` file.

### Step 4: Binary Parsing

The `.stp` file is parsed using a TypeScript port of the `hxcfgfile_codec.py` binary decoder. The parser reads the HxCfgFile v3 container format and extracts all HxPars sections as arrays of token strings.

### Step 5: Parameter Extraction

The token stream for the matching step instance GUID is walked to extract:
- Named string fields (e.g., `1StepName`, `1LiquidName`, `1SequenceObject`)
- Numeric field IDs (e.g., `5-534183924` → Aspirate Volume = 150 µL)
- Nested parameter groups (96-head flat or single-channel per-channel)

### Step 6: Tooltip Rendering

The extracted parameters are formatted as a Markdown tooltip with human-readable labels, unit annotations, and enum value translations (e.g., LLD Mode `5` → "Capacitive").

## Supported Step Types

| Step Type | Parameters Shown |
|---|---|
| Aspirate / Head96Aspirate / EasyHead96Aspirate | Volume, liquid class, mix, submerge depth, LLD, liquid following, retract |
| Dispense / Head96Dispense / EasyHead96Dispense | Volume, liquid class, dispense mode, mix, submerge depth, LLD, liquid following, retract |
| TipPickUp / Head96TipPickUp | Active channel count, sequence counting |
| TipEject / Head96TipEject | Eject position (default / pick-up / waste) |
| Initialize | Basic initialization message |

## Performance

- **STP file cache**: Parsed binary data is cached in memory, keyed by file path and modification time. If the `.stp` file hasn't changed, subsequent hovers are instant.
- **Lazy activation**: The hover provider only parses the `.stp` file when a hover is triggered — no upfront file scanning at extension startup.

## Source

The implementation is in `src/stpHoverProvider.ts`. For full technical details, see the [Instrument Step Markers](https://github.com/zdmilot/VS-Code-Extension-for-HSL/tree/main/Instrument%20Step%20Markers) documentation directory, particularly the [TypeScript Implementation](https://github.com/zdmilot/VS-Code-Extension-for-HSL/blob/main/Instrument%20Step%20Markers/05-TypeScript-Implementation.md) guide.

---

## Abort Handler Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `RegisterAbortHandler` | `(abortHandler)` | Registers an HSL function to be called before method abort |
| `UnregisterAbortHandler` | `(abortHandler)` | Unregisters a previously registered abort handler |

---

## Database / Object Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetVectorDbTrackerObject` | `()` | Returns the Vector Database Tracker object |
| `GetRecordsetObject` | `()` | Returns the current recordset object |
| `GetSequenceObject` | `()` | Returns the sequence object |
| `GetExecutorObject` | `()` | Returns the executor object |

---

## Simulation Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetSimulationMode` | `()` | Returns 0 (simulation off) or 1 (full simulation) |
| `GetTimeScaleFactor` | `()` | Returns current time scale factor (float, default 1.0) |
| `SetTimeScaleFactor` | `(timeScaleFactor)` | Sets the time scale factor (must be > 0) |

---

## Null Handling Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `IsDBNull` | `(value)` | Returns non-zero if the variable is VT_NULL |
| `SetDBNull` | `(value)` | Sets the variable's value to VT_NULL |

---

## Serial Communication Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetCommState` | `(port)` | Retrieves serial port configuration |
| `SetCommState` | `(port, cfgFile)` | Configures a serial port from configuration |
| `GetCommTimeouts` | `(port)` | Retrieves serial port timeout parameters |
| `SetCommTimeouts` | `(port, cfgFile)` | Sets serial port timeout parameters |

---

## Translation Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `Translate` | `(text)` | Returns translated text if available for the current language; otherwise returns original |

---

## Device Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetDeviceRef` | `(systemDeckLayoutName, instrumentDeckName)` | Returns a reference to a global device. Overload: `GetDeviceRef(instrumentKeyName)` |

---

## Barcode Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetBarcodeJoker` | `(barcodeJokerKey)` | Returns the barcode joker value for a given key |

---

## Workflow Activation Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `RegisterMethod` | `(someMethod, someMethodViewName, someMethodId [,...])` | Registers a method for workflow activation |
| `ActivateAt` | `(YYYY, MM, DD, hh, mm, ss, someMethodId, someTaskViewName, someTaskId [,inheritCancel])` | Activates a method at an absolute time |
| `ActivateDelay` | `(somePeriod, anotherTaskId, someMethodId, someTaskViewName, someTaskId [,inheritCancel])` | Activates a method relative to another task's start |
| `ActivateAfter` | `(somePeriod, anotherTaskId, someMethodId, someTaskViewName, someTaskId [,inheritCancel])` | Activates a method after another task completes |
| `ActivateBefore` | `(somePeriod, anotherTaskId, someMethodId, someTaskViewName, someTaskId [,inheritCancel])` | Activates a method that must complete before another task starts |

---

## Scheduler Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetTaskIds` | `(taskStatus, taskIdArray)` | Retrieves task identifiers by status (0=all, 1–8=specific statuses) |
| `GetCurrentTaskId` | `()` | Returns current task identifier (0 if no current task) |
| `GetCurrentTaskViewName` | `()` | Returns view name of current task |
| `GetTaskViewName` | `(taskId)` | Returns view name of a specific task |
| `GetMethodViewName` | `(taskId)` | Returns method view name for a task |
| `GetCurrentActivityViewName` | `()` | Returns view name of current activity |
| `GetCurrentActivityDuration` | `()` | Returns ideal duration of current activity in seconds |
| `GetCurrentActivityPlannedDuration` | `()` | Returns planned duration of current activity |
| `GetCancelledActivityViewName` | `(taskId)` | Returns view name of a cancelled activity |
| `GetWorkflowFileName` | `()` | Returns the workflow source file path |
| `TaskIsCancelable` | `(taskId)` | Returns whether a task is cancelable |
| `CancelTask` | `(taskId)` | Cancels a task (0 = cancel all cancelable) |
| `TaskIsUnschedulable` | `(taskId)` | Returns whether a task is unschedulable |
| `UnscheduleTask` | `(taskId, removeTask)` | Unschedules a task, optionally removing it |
| `GetTaskStatus` | `(taskId)` | Returns task status code (1–8) |
| `GetTaskCancelReason` | `(taskId)` | Returns cancel reason code (0–7) |
| `ValidateTaskResources` | `(taskId)` | Validates that all task resources are enabled |
| `GetMethodProperties` | `(methodId, isVisible)` | Gets visibility of a registered method |
| `SetMethodProperties` | `(methodId, isVisible)` | Sets visibility of a registered method |
| `SetTaskProperties` | `(taskId, isUnschedulable, isCancelable)` | Sets task properties |
| `SetTaskViewName` | `(taskId, taskViewName)` | Sets task view name |
| `EnableReschedule` | `()` | Enables the reschedule statement |
| `DisableReschedule` | `()` | Disables the reschedule statement |
| `RescheduleIsEnabled` | `()` | Returns whether reschedule is enabled |
| `GetSchedulerSettings` | `(9 out params)` | Retrieves all Scheduler control settings |
| `SetSchedulerSettings` | `(9 in params)` | Sets all Scheduler control settings |
| `GetSchedulerSettings2` | `(2 out params)` | Gets activity logging settings |
| `SetSchedulerSettings2` | `(2 in params)` | Sets activity logging settings |
| `GetRunState` | `()` | Returns run state: 1=scheduling, 2=executing |
| `SetTaskDescription` | `(taskId, description)` | Sets task description |
| `SetCurrentActivityDescription` | `(description)` | Sets current activity description |
| `GetEstimatedActivityDuration` | `(activityGUID, statisticIndex)` | Gets estimated duration (0=min, 1=max, 2=avg, 3=last) |
| `ResetActivityDurationLog` | `(activityGUID, recordsAffected)` | Resets logged activity data |
| `PreActivity` | `(someFunctionName [, ...])` | Defines a preprocessing activity |
| `PostActivity` | `(someFunctionName [, ...])` | Defines a postprocessing activity |


# 14 — Element Methods Reference

Element methods are functions called on HSL object types using the dot syntax (e.g., `mySequence.GetTotal()`). They are analogous to methods on objects in object-oriented languages. The extension provides auto-completion, hover documentation, and arity checking for all system-defined element methods.

---

## What Are Element Methods?

In HSL, certain data types are objects that support method calls:

| Object Type | Variable Declaration | Example Method Call |
|-------------|---------------------|---------------------|
| `sequence` | `sequence mySeq;` | `mySeq.GetTotal()` |
| `device` | `device myDev;` | `myDev.AddLabware(...)` |
| `dialog` | `dialog myDlg;` | `myDlg.ShowInput()` |
| `timer` | `timer myTimer;` | `myTimer.SetTimer(10)` |
| `event` | `event myEvent;` | `myEvent.SetEvent()` |
| `resource` | `resource myRes;` | `myRes.GetMaxCount()` |
| `file` | `file myFile;` | `myFile.Open(...)` |
| `string` | `string myStr;` | `myStr.GetLength()` |
| `array` | `variable arr[];` | `arr.GetSize()` |
| `error` | `err` (global) | `err.Raise(1, "msg")` |
| `object` | `object myObj;` | `myObj.CreateObject(...)` |

---

## Sequence Methods

Methods for manipulating position sequences on Hamilton instruments.

| Method | Signature | Description |
|--------|-----------|-------------|
| `GetTotal` | `()` | Returns total number of positions |
| `GetCount` | `()` | Returns current total number of positions |
| `SetCount` | `(count)` | Sets current total number of positions |
| `GetCurrentPosition` | `()` | Returns current position (1-based) |
| `SetCurrentPosition` | `(currentPosition)` | Sets current position (1-based) |
| `GetNext` | `()` | Returns next position and advances; returns 0 when exhausted |
| `GetMax` | `()` | Returns maximum number of positions |
| `SetMax` | `(max)` | Sets maximum number of positions |
| `Increment` | `(step)` | Moves current position by step (can be negative) |
| `CopySequence` | `(seqObj)` | Copies another sequence to this one |
| `OperatorAssignSeq` | `(seqObj)` | Assignment operator — copies another sequence |
| `RemoveAt` | `(position)` | Removes position at 1-based index |
| `DeleteLabware` | `(labwareId)` | Removes all positions with the specified labware ID |
| `InsertAt` | `(position, labwareId, positionId)` | Inserts a new position at a 1-based index |
| `Add` | `(labwareId, positionId)` | Appends a new position to the end |
| `LookupPosition` | `(labId, posId, start, forward)` | Searches for a position; returns 1-based index or 0 |
| `GetLabwareId` | `()` | Returns labware ID at current position |
| `GetPositionId` | `()` | Returns position ID at current position |
| `GetUsedPositions` | `()` | Returns number of positions processed by last step |
| `SetUsedPositions` | `(usedPositions)` | Sets number of used positions |
| `Edit` | `(deviceContext, title, prompt, timeout, initFromCfg, first, last, editable, cfgFile)` | Opens graphical sequence editor |
| `Edit2` | `(deviceContext, title, prompt, timeout, sound, initFromCfg, editedSequence, editable, cfgFile)` | Opens sequence editor with deck layout visualization |
| `ReadFromFile` | `(deviceContext, indexesOnly, cfgFile)` | Initializes sequence from a file |
| `WriteToFile` | `(deviceContext, indexesOnly, cfgFile)` | Writes sequence data to a file |
| `GetName` | `()` | Returns the sequence name |
| `GetLabwareIds` | `(labIds)` | Returns unique labware names in the sequence |
| `GetPositionCountForCurrLabware` | `()` | Returns position count for labware at current position |
| `EqualsToSequence` | `(seqObj)` | Checks equality with another sequence |
| `SetSequenceProperty` | `(position, propertyName, propertyValue)` | Sets a named property for a position |
| `SetSequencePropertyRange` | `(fromPosition, toPosition, propertyName, propertyValue)` | Sets property for a range of positions |
| `GetSequenceProperty` | `(position, propertyName)` | Gets a named property for a position |
| `RemoveSequenceProperty` | `(position, propertyName)` | Removes a named property |
| `RemoveAllSequenceProperties` | `(position)` | Removes all properties for a position |

---

## Device Methods

Methods for interacting with the instrument deck layout.

| Method | Signature | Description |
|--------|-----------|-------------|
| `GetSequence` | `(seqId)` | Returns a copy of a deck sequence by name |
| `GetSequenceRef` | `(seqId, seqObj)` | Gets a reference to a deck sequence |
| `ResetSequence` | `(seqId)` | Reloads original deck sequence from layout file |
| `CopyResetSequence` | `(seqId, seqObj)` | Reloads a copy of original sequence |
| `AddLabware` | `(labId, cfgFile, position [,preloadedLabIdBase])` | Adds labware to deck using coordinates |
| `RemoveLabware` | `(labwareId)` | Removes labware from deck |
| `AddContainerToRack` | `(rackId, posId, cfgFile, offset)` | Replaces container on a rack |
| `AddLabwareToTemplate` | `(labwareId, configFile, templateId, siteId)` | Adds labware to a template site |
| `RemoveLabwareFromTemplate` | `(labwareId, templateId)` | Removes labware from a template |
| `IsValidLabwareForCurrentDeckLayout` | `(labwareId)` | Checks labware validity for current layout |
| `GetLabwarePosition` | `(labId, position [,posId])` | Gets labware position in deck coordinates |
| `GetLabwarePositionEx` | `(labId, position [,posId])` | Gets extended position information |
| `GetTemplateLabwareNames` | `(templateNames, labwareNames)` | Returns labware names with template associations |
| `GetPositionsLabwareNames` | `(sequenceObj, labwareName, templateSites, labwareNames, positionNames)` | Returns position-labware associations |
| `GetLabwareData` | `(labId, propertyKeys, propertyValues)` | Returns labware property values |
| `GetBarcodeData` | `(labwareId, positionId)` | Returns barcode data for a position |
| `SetBarcodeData` | `(labwareId, positionId, barcodeData)` | Sets barcode data for a position |
| `GetUniqueBarcode` | `(labwareId, positionId)` | Returns unique barcode for a position |
| `SetUniqueBarcode` | `(labwareId, positionId, barcode)` | Sets unique barcode for a position |
| `ComputeContainerVolume` | `(labId, posId, height, deckCoordinates [,connectedContainers])` | Calculates container volume at a given height |
| `AddSequence` | `(sequenceObj, initFromCfg, first, last, editable, cfgFile)` | Adds a sequence for editing |
| `AddSequence2` | `(editedSequence, baseSequence, editable)` | Adds a sequence for editing (newer API) |
| `EditSequences` | `(title, prompt, timeout [,sound])` | Displays the Edit Sequence Dialog |
| `RemoveSequences` | `()` | Removes all editable sequences |
| `GetInstrumentName` | `()` | Returns the instrument name |
| `GetInstrumentViewName` | `()` | Returns the instrument view name |
| `GetDeckLayoutFileName` | `()` | Returns the deck layout file name |
| `GetCfgValueWithKey` | `(key)` | Returns a configuration value by key |
| `GetReleaseVersion` | `()` | Returns release version |
| `OperatorAssignDev` | `(devObj)` | Assignment operator for devices |
| `IsNullDevice` | `()` | Returns true if device is null |
| `GetDeckLayoutObject` | `([iid])` | Gets the deck layout object |
| `GetCommandObject` | `()` | Returns the command object |
| `GetChildCommandObjects` | `(instrumentNames, childCommands)` | Gets child command objects |
| `GetChildInstrumentInfo` | `(instrumentNames, instrumentViewNames, instrumentReleaseVersions)` | Gets child instrument information |

---

## Dialog Methods

Methods for user interface dialogs.

| Method | Signature | Description |
|--------|-----------|-------------|
| `GetInputSize` | `()` | Returns number of input fields |
| `SetInputSize` | `(count)` | Sets number of input fields |
| `SetInputField` | `(index, prompt, type [,default] [,minimum] [,maximum])` | Configures an input field |
| `GetInputField` | `(index)` | Gets the value of an input field |
| `ShowInput` | `([title] [,timeout] [,type])` | Shows the input dialog; returns hslOK or hslCancel |
| `SetOutput` | `(text)` | Sets output text |
| `ShowOutput` | `([title] [,type] [,timeout])` | Shows the output dialog; returns button ID |
| `PlaySound` | `(sound)` | Plays a sound file or system sound |
| `InitCustomDialog` | `(dialogName)` | Initializes a custom dialog by name |
| `ShowCustomDialog` | `([timeout])` | Displays a custom dialog |
| `GetCustomDialogProperty` | `(propertyName)` | Gets a custom dialog property |
| `SetCustomDialogProperty` | `(propertyName, propertyValue)` | Sets a custom dialog property |
| `GetCustomDialogArrayProperty` | `(propertyName, arrayRef)` | Gets an array property from custom dialog |
| `SetCustomDialogArrayProperty` | `(propertyName, arrayRef)` | Sets an array property in custom dialog |

---

## Timer Methods

Methods for time-based operations.

| Method | Signature | Description |
|--------|-----------|-------------|
| `SetTimer` | `(dueTime [,scale])` | Activates timer for specified interval (seconds) |
| `SetAbsTimer` | `(YYYY, MM, DD, hh, mm, ss)` | Activates timer for absolute time |
| `WaitTimer` | `([show] [,isStoppable])` | Waits for timer to expire |
| `GetElapsedTime` | `()` | Returns elapsed time in seconds (millisecond resolution) |
| `RestartTimer` | `()` | Restarts the timer |
| `StopTimer` | `()` | Stops the timer |
| `SetTimerViewName` | `(name)` | Sets the timer display name |
| `GetTimerViewName` | `()` | Gets the timer display name |

---

## Event Methods

Methods for inter-thread signaling.

| Method | Signature | Description |
|--------|-----------|-------------|
| `SetEvent` | `()` | Sets the event to signaled state |
| `WaitEvent` | `(timeout)` | Waits for the event; returns non-zero if signaled, 0 on timeout |

---

## Resource Methods

Methods for managing shared instrument resources.

| Method | Signature | Description |
|--------|-----------|-------------|
| `GetMaxCount` | `()` | Returns maximum number of resource units |
| `GetEnabledCount` | `()` | Returns number of enabled units |
| `GetAvailable` | `()` | Returns number of available units |
| `Disable` | `(unit [,cancelTaskOnDemand])` | Disables a resource unit |
| `Enable` | `(unit)` | Enables a resource unit |
| `GetViewName` | `()` | Returns the resource view name |
| `IsEnabled` | `(unit)` | Checks if a unit is enabled |
| `DisableAll` | `([cancelTaskOnDemand])` | Disables all units |
| `EnableAll` | `()` | Enables all units |
| `EqualsToResource` | `(res)` | Checks equality with another resource |
| `SetDistribution` | `(distribution [,distributionOption])` | Sets unit distribution strategy |

---

## File Methods

Methods for file I/O and serial communications.

| Method | Signature | Description |
|--------|-----------|-------------|
| `Open` | `(fileName, openMode [, ...COM params])` | Opens a file, data source, or COM port |
| `SetDelimiter` | `(delimiter)` | Sets file delimiter (CSV, tab, fixed, ASCII) |
| `SetExtendedProperties` | `(connectionString)` | Sets provider-specific connection properties |
| `ReadString` | `()` | Reads next record as a string |
| `WriteString` | `(str)` | Writes a string to the file |
| `Seek` | `(numRows [,start] [,criteria])` | Repositions cursor in a file |
| `Eof` | `()` | Tests for end-of-file |
| `Close` | `()` | Closes the file |
| `AddField` | `(fieldNo, variableObj, type, width)` | Adds a field to the record definition |
| `RemoveFields` | `()` | Removes all fields from record definition |
| `ReadRecord` | `()` | Reads the next record |
| `WriteRecord` | `()` | Writes a new record |
| `UpdateRecord` | `()` | Updates the current record |

---

## String Methods

Methods for string manipulation.

| Method | Signature | Description |
|--------|-----------|-------------|
| `SpanExcluding` | `(str)` | Extracts characters before the first occurrence of any char in `str` |
| `Find` | `(str)` | Returns 0-based index of first match, or -1 |
| `Left` | `(count)` | Extracts leftmost `count` characters |
| `Mid` | `(first, count)` | Extracts substring from position `first` |
| `Right` | `(count)` | Extracts rightmost `count` characters |
| `GetLength` | `()` | Returns string length |
| `MakeUpper` | `()` | Converts to uppercase |
| `MakeLower` | `()` | Converts to lowercase |
| `Compare` | `(str)` | Compares strings (0=equal, <0=less, >0=greater) |
| `OperatorAssignStr` | `(str)` | Assignment operator for strings |

---

## Array Methods

Methods for dynamic array manipulation.

| Method | Signature | Description |
|--------|-----------|-------------|
| `GetSize` | `()` | Returns size of the array |
| `SetSize` | `(newSize)` | Sets array size |
| `SetAt` | `(index, newElement)` | Sets value at index (no growth) |
| `InsertElementAt` | `(index, newElement)` | Inserts element at index |
| `RemoveElementAt` | `(index)` | Removes element at index |
| `GetAt` | `(index)` | Returns value at index |
| `ElementAt` | `(index)` | Returns reference to element at index |
| `AddAsLast` | `(newElement)` | Appends element, growing array by 1 |
| `OperatorAssignArr` | `(arr)` | Assignment operator for arrays |

---

## Error Methods

Methods on the global `err` object for error handling.

| Method | Signature | Description |
|--------|-----------|-------------|
| `GetId` | `()` | Returns the error number |
| `SetId` | `(num)` | Sets the error number |
| `GetDescription` | `()` | Returns the error description string |
| `SetDescription` | `(desc)` | Sets the error description |
| `GetData` | `()` | Returns data stored in the error object |
| `SetData` | `(data)` | Sets data in the error object |
| `Raise` | `([num] [, desc] [, helpFileName])` | Generates a runtime error. Call with no args to re-throw |
| `Clear` | `()` | Clears all error properties |

---

## Object Methods

Methods for COM Automation object interaction.

| Method | Signature | Description |
|--------|-----------|-------------|
| `CreateObject` | `(progId [, withEvents])` | Creates a COM Automation object. Pass `hslTrue` for event support |
| `ReleaseObject` | `()` | Releases the COM object reference |
| `IsNull` | `()` | Returns true if not bound to any object |
| `GetObject` | `(interfaceName, obj)` | Gets an interface by name |
| `GetObject2` | `(interfaceId, obj)` | Gets an interface by GUID |
| `EnumNext` | `(nextItem)` | Gets next item in enumeration (1=more, 0=done) |
| `EnumReset` | `()` | Resets enumeration to beginning |
| `OperatorAssignObj` | `(obj)` | Assignment operator for objects |


# 15 — Architecture and Internal Design

This page provides a comprehensive overview of the extension's internal architecture, module structure, data flow, and design decisions. It is intended for developers who want to understand, maintain, or extend the extension.

---

## Project Structure

```
VS-Code-Extension-for-HSL/
├── package.json                    # Extension manifest
├── language-configuration.json     # Editor behaviors for HSL
├── library_functions.json          # (Legacy/reference) library function data
├── tsconfig.json                   # TypeScript compiler configuration
├── src/
│   ├── extension.ts                # Entry point: activate/deactivate
│   ├── builtins.ts                 # Built-in functions, element methods, keywords
│   ├── diagnostics.ts              # Real-time error checking, checksum, on-save handler
│   ├── hslIntellisense.ts          # Library indexing, completion, hover, signature help
│   ├── blockMarkers.ts             # Block marker parsing, generation, CLSID registry, CRC-32
│   ├── medGenerator.ts             # .med file generation, HxCfgFilConverter, on-save correction
│   ├── methodCommands.ts           # Method Editor commands (create method, add step, etc.)
│   └── activityDataTemplate.b64    # Pre-extracted ActivityData blob for .med generation
├── syntaxes/
│   └── hsl.tmLanguage.json         # TextMate grammar for syntax highlighting
├── snippets/
│   └── hsl.code-snippets           # Code snippet definitions
├── solutionToBlockMarkers/
│   ├── README.md                   # Block marker specification & SDK documentation
│   ├── block_marker_generator.py   # Python reference implementation of block marker generation
│   └── verify_block_markers.py     # Python verification suite against Hamilton method files
└── dotnet/
    └── AddCheckSum/                # .NET utility for checksum generation
        ├── AddCheckSum.csproj
        ├── Program.cs
        └── Properties/
            └── AssemblyInfo.cs
```

---

## Module Responsibilities

### extension.ts — Entry Point

**Size:** ~44 lines  
**Purpose:** Registers all extension components with VS Code.

The `activate()` function is called by VS Code when the first HSL file is opened (activation event: `onLanguage:hsl`). It:

1. Calls `buildCompletionItems()` from `builtins.ts` to create completion item objects for all built-in symbols
2. Registers a `CompletionItemProvider` for the `hsl` language that returns those built-in completion items
3. Calls `registerHslIntelliSense()` from `hslIntellisense.ts` to register library-aware providers
4. Calls `createHslDiagnostics()` from `diagnostics.ts` to set up real-time diagnostics

The `deactivate()` function is empty — no cleanup is required.

### builtins.ts — Static Symbol Definitions

**Size:** ~2,469 lines  
**Purpose:** Defines all system-level HSL symbols.

This file is purely declarative — it contains no logic beyond the `buildCompletionItems()` factory function. It defines:

| Export | Type | Count | Description |
|--------|------|-------|-------------|
| `BUILTIN_FUNCTIONS` | `BuiltinFunction[]` | ~85 | Top-level functions like `Abs()`, `Trace()` |
| `ELEMENT_FUNCTIONS` | `ElementFunction[]` | ~130 | Methods on typed objects like `sequence.GetTotal()` |
| `KEYWORDS` | `KeywordEntry[]` | 11 | Language keywords like `break`, `return` |
| `buildCompletionItems()` | `Function` | — | Creates `CompletionItem[]` from the above arrays |

**Interfaces:**

```typescript
interface BuiltinFunction {
    label: string;           // Function name
    detail: string;          // Category (e.g., "Math", "Tracing")
    documentation: string;   // Full description
    parameters: string;      // Signature display (e.g., "(value)")
    paramCount: number | number[];  // Expected argument count(s)
}

interface ElementFunction {
    label: string;           // Method name
    objectType: string;      // Parent type (e.g., "sequence", "file")
    detail: string;          // Description
    documentation: string;   // Full description
    parameters: string;      // Signature display
    paramCount: number | number[];  // Expected argument count(s)
}

interface KeywordEntry {
    label: string;           // Keyword text
    detail: string;          // Category
    documentation: string;   // Description
}
```

**Design Decision:** Keeping all built-in definitions in a single file makes them easy to update when Hamilton releases new runtime versions. The data is static and loaded once at activation.

### diagnostics.ts — Error Checking Engine

**Size:** ~1,518 lines  
**Purpose:** Real-time diagnostic analysis, on-save block marker correction, and checksum generation.

#### Key Function: `createHslDiagnostics(context)`

Creates a `DiagnosticCollection` and registers three event handlers:

| Event | Handler | Purpose |
|-------|---------|---------|
| `onDidOpenTextDocument` | `refreshDiagnostics()` | Analyze file when opened |
| `onDidChangeTextDocument` | `refreshDiagnostics()` | Re-analyze on every edit |
| `onDidSaveTextDocument` | `refreshDiagnostics()` | Re-analyze + correct block markers + generate checksum |

#### The `refreshDiagnostics()` Pipeline

```
Document Text
     │
     ▼
getIgnoredRanges()          ─── Find all string/comment regions to skip
     │
     ▼
checkInvalidEqualsPlus()    ─── Check for =+ (should be +=)
checkInvalidEqualsMinus()   ─── Check for =- (should be -=)
     │
     ▼
checkVariableDeclarationPlacement()  ─── Declarations must be at top of scope
     │
     ▼
checkFunctionCallArity()    ─── Validate argument counts for function calls
checkMethodCallArity()      ─── Validate argument counts for method calls
checkFormatArguments()      ─── Validate format string argument counts
     │
     ▼
checkFunctionDeclarationDefinitionPairing()  ─── Match declarations to definitions
     │
     ▼
Set diagnostics on document
     │
     ▼ (if save event)
await correctBlockMarkersOnSave()     ← renumber rows, rebuild .med (method files only)
Execute checksum PowerShell command   ← CRC-32 via Hamilton COM object
```

#### Ignored Ranges System

The `getIgnoredRanges(text)` function is critical infrastructure. It scans the entire document and returns an array of character ranges that are inside:

- String literals (`"..."` and `'...'`)
- Line comments (`// ...`)
- Block comments (`/* ... */`)

Every diagnostic check consults these ranges before reporting a finding. If a match falls within an ignored range, it is silently skipped. This prevents false positives like flagging `=+` inside a string `"=+"`.

#### Arity Checking System

The arity (argument count) checker is the most complex diagnostic:

1. **`buildArityMaskedText(text)`** — creates a copy of the text where all content inside nested brackets/parentheses is replaced with spaces. This flattens nested calls so that `Foo(Bar(1, 2), 3)` becomes `Foo(              )` for outer analysis.

2. **Regex matching** — finds all function call patterns: `Name(args)` or `obj.Method(args)`

3. **Argument counting** — splits the argument text by commas, respecting nesting depth

4. **Validation** — compares the actual count against the expected count(s) from `BUILTIN_FUNCTIONS` or `ELEMENT_FUNCTIONS`. The `paramCount` field can be a single number or an array of valid counts (for overloaded functions).

### hslIntellisense.ts — Library Intelligence

**Size:** ~1,081 lines  
**Purpose:** Library-aware code completion, hover, and signature help.

#### Key Class: `HslIndexService`

A singleton service that manages:

| Responsibility | Data Structure | Description |
|----------------|---------------|-------------|
| Global index | `Map<string, ParsedFile>` | All parsed library files |
| Parse cache | `Map<string, FunctionSymbol[]>` | Per-file parse results |
| Include resolution | Recursive algorithm | Follows `#include` chains |

#### Registered Providers

| Provider | Trigger | What It Does |
|----------|---------|--------------|
| `CompletionItemProvider` | `:` character, general typing | Returns matching symbols from visible context + global index |
| `HoverProvider` | Mouse hover | Shows function signature and documentation |
| `SignatureHelpProvider` | `(` and `,` characters | Shows parameter list with active parameter highlighted |

#### Symbol Resolution Flow

```
User types "StrFi|"
     │
     ▼
CompletionItemProvider.provideCompletionItems()
     │
     ├──► getVisibleSymbolContext(document)
     │         │
     │         ├──► Parse current file for functions
     │         ├──► Follow #include chain
     │         ├──► Collect all reachable symbols
     │         └──► Return SymbolContext
     │
     ├──► Filter symbols matching prefix "StrFi"
     │
     ├──► Add system builtins matching prefix
     │
     └──► Return CompletionItem[] with:
              - label: "StrFillLeft"
              - detail: signature
              - documentation: description
              - additionalTextEdits: auto-include if needed
```

### blockMarkers.ts — Block Marker Engine

**Size:** ~1,714 lines  
**Purpose:** Core block marker parsing, generation, CLSID registry, GUID utilities, CRC-32 checksum, and step builders.

This module is the result of a complete reverse-engineering of Hamilton's block marker format. It provides the data structures and algorithms needed to read, generate, and modify block markers in `.hsl` method files.

#### Key Exports

| Export | Type | Description |
|--------|------|-------------|
| `STEP_CLSID` | `const object` | Registry of 46 known compound step CLSIDs |
| `ML_STAR_CLSID` | `const object` | Registry of 7 ML_STAR device-specific CLSIDs |
| `TRIPLE_BRACE_CLSIDS` | `Set<string>` | CLSIDs that use `{{{` (SingleLibFunction, SubmethodCall, Return) |
| `generateInstanceGuid()` | `Function` | Creates a UUID v4 in Hamilton underscore format |
| `hamiltonGuidToStandard()` | `Function` | Converts Hamilton GUID → standard UUID format |
| `standardGuidToHamilton()` | `Function` | Converts standard UUID → Hamilton GUID format |
| `parseBlockMarkers()` | `Function` | Parses all block markers from `.hsl` content |
| `hasStepBlockMarkers()` | `Function` | Checks if content contains step markers (safety guard) |
| `renumberBlockMarkers()` | `Function` | Renumbers step rows sequentially (1, 2, 3, ...) |
| `makeStepOpenMarker()` | `Function` | Generates a step opening marker line |
| `makeCloseMarker()` | `Function` | Generates a closing marker line `// }} ""` |
| `makeStructuralOpenMarker()` | `Function` | Generates a structural opening marker |
| `makeInlineStructuralMarker()` | `Function` | Generates an inline structural marker (single line) |
| `isTripleBraceClsid()` | `Function` | Checks if a CLSID requires triple-brace |
| `generateHslMethod()` | `Function` | Generates a complete `.hsl` method scaffold |
| `finalizeHslFile()` | `Function` | Adds checksum line to finalize an HSL file |
| `computeHslChecksum()` | `Function` | Native CRC-32 implementation (latin1 encoding) |
| `generateChecksumLine()` | `Function` | Creates the `// $$author=...$$checksum=...$$` line |

#### Step Builder Functions

Helper functions that generate both the block marker and the HSL code for common step types:

| Builder | Step Type | Generates |
|---------|-----------|-----------|
| `commentStep()` | Comment | `MECC::TraceComment(Translate("..."))` |
| `assignmentStep()` | Assignment | `variable = expression` |
| `forLoopStep()` | Loop (For) | `for(...)` with open/close blocks |
| `whileLoopStep()` | Loop (While) | `while(...)` with open/close blocks |
| `ifElseStep()` | If/Then/Else | `if/else` with 2-3 blocks sharing one GUID |
| `submethodCallStep()` | Submethod Call | `_Method::SubName()` |
| `libraryFunctionStep()` | Library Function | Smart Step wrapper |
| `shellStep()` | Shell | `Shell(...)` command execution |
| `abortStep()` | Abort | `MECC::AbortMethod()` |
| `breakStep()` | Break | `break` within loops |
| `returnStep()` | Return | `return()` from submethods |

#### Interfaces

```typescript
interface StepBlockMarker {
    kind: "step";
    row: number;              // 1-based visual position
    column: number;           // Always 1 for single-process
    sublevel: number;         // 0 for top-level steps
    instanceGuid: string;     // Hamilton underscore format
    stepClsid: string;        // COM Class ID
    tripleBrace: boolean;     // Scope-creating?
    codeLines: string[];      // HSL code between markers
}

interface StructuralBlockMarker {
    kind: "structural";
    blockType: number;        // 2 = framework, 5 = function boundary
    sectionName: string;      // e.g. "main", "LibraryInsertLine"
    qualifier: string;        // e.g. "Begin", "End", ""
    tripleBrace: boolean;
    codeLines: string[];
}
```

For the full specification, see [[Hamilton HSL Block Marker Specification & SDK]].

### medGenerator.ts — Method Editor Data Generator

**Size:** ~972 lines  
**Purpose:** `.med` file generation, `HxCfgFilConverter.exe` integration, `.hsl`→`.med` synchronization, and on-save block marker correction.

This module handles the binary companion file that the Hamilton Method Editor needs to display a method as a visual flowchart.

#### Key Exports

| Export | Type | Description |
|--------|------|-------------|
| `syncMedFromHsl()` | `Function` | Rebuilds `.med` from parsed `.hsl` block markers |
| `convertMedToText()` | `Function` | Converts binary `.med` to text via `HxCfgFilConverter.exe /t` |
| `convertMedToBinary()` | `Function` | Converts text `.med` to binary via `HxCfgFilConverter.exe /b` |
| `extractActivityDataFromMed()` | `Function` | Extracts the base64 ActivityData blob from a `.med` file |
| `correctBlockMarkersOnSave()` | `Function` | Three-guard on-save correction (renumber + sync) |

#### How `.med` Syncing Works

```
.hsl file content
     │
     ├── parseBlockMarkers()        → StepBlockMarker[], StructuralBlockMarker[]
     ├── extract device declarations → device names and layout references
     ├── extract submethod info      → parameter types, names, directions
     │
     ▼
Build .med text format (HxCfgFile v3 sections):
     ├── ActivityData section       ← fixed template blob (activityDataTemplate.b64)
     ├── Step DataDef sections      ← one per instance GUID, sorted alphabetically
     ├── HxMetEdData section        ← editor version, component flags, devices
     ├── HxMetEd_MainDefinition     ← main function parameters
     ├── HxMetEd_Outlining          ← (empty)
     └── HxMetEd_Submethods         ← submethod definitions and parameters
     │
     ▼
Write text .med to disk
     │
     ▼
HxCfgFilConverter.exe /b            → convert to binary (in-place)
```

#### Step DataDef Field IDs

| Field ID | Purpose |
|----------|---------|
| `-533921779` | HSL source code for the step block |
| `-533921780` | Display text shown in Method Editor GUI |
| `-533921781` | Step type name (e.g., "Comment", "Assignment") |
| `-533921782` | Icon bitmap filename |

### methodCommands.ts — Method Editor Commands

**Size:** ~350 lines  
**Purpose:** VS Code commands for creating methods, adding steps, and managing `.hsl`/`.sub`/`.med` file groups.

Registers commands accessible from the command palette for method file operations.

---

## Data Flow Overview

```
                    ┌──────────────┐
                    │  VS Code     │
                    │  Activation  │
                    └──────┬───────┘
                           │ onLanguage:hsl
                           ▼
                    ┌──────────────┐
                    │ extension.ts │
                    │  activate()  │
                    └──┬───┬───┬───┘
                       │   │   │
          ┌────────────┘   │   └────────────┐
          ▼                ▼                ▼
   ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐
   │ builtins.ts  │  │diagnostics.ts│  │hslIntellisense.ts│
   │              │  │              │  │                  │
   │ Static data: │  │ Event-driven:│  │ Index-driven:    │
   │ • Functions  │  │ • On open    │  │ • Walk library   │
   │ • Methods    │  │ • On edit    │  │ • Parse files    │
   │ • Keywords   │  │ • On save    │  │ • Cache results  │
   │              │  │   ↓          │  │ • Resolve deps   │
   │ Returns:     │  │ medGenerator │  │                  │
   │ CompItems[]  │  │   ↓          │  │ Registers:       │
   └──────────────┘  │ blockMarkers │  │ • Completion     │
                     │              │  │ • Hover          │
                     │ Produces:    │  │ • Signature      │
                     │ Diagnostics[]│  └──────────────────┘
                     │ .med sync    │
                     └──────────────┘
```

---

## Key Design Decisions

### 1. Three-Layer Completion Architecture

The extension uses three distinct layers for code completion:

| Layer | Source | Registration | Trigger |
|-------|--------|-------------|---------|
| **Built-in** | `builtins.ts` | `extension.ts` via `registerCompletionItemProvider` | General typing |
| **Library** | `hslIntellisense.ts` | Self-registered in `registerHslIntelliSense()` | General typing + `:` |
| **Snippets** | `hsl.code-snippets` | VS Code automatic (via `package.json` contribution) | Prefix typing |

**Why three layers?** Each serves different data:
- Built-ins are static and always available
- Library symbols require indexing and include resolution
- Snippets are template-based, not function-based

### 2. Regex-Based Parsing (No AST)

The extension parses HSL source code using regular expressions rather than building a full Abstract Syntax Tree. This is a deliberate trade-off:

| Aspect | Regex Approach | AST Approach |
|--------|---------------|--------------|
| **Implementation** | Simple, ~200 lines | Complex, requires parser generator |
| **Speed** | Very fast | Slower for large files |
| **Accuracy** | ~95% (may miss edge cases) | ~100% |
| **Maintenance** | Easy to add new patterns | Requires grammar maintenance |
| **Error tolerance** | Works on incomplete/invalid code | May fail on syntax errors |

For a language support extension (not a compiler), the regex approach provides sufficient accuracy with much simpler implementation.

### 3. Sanitize-Then-Parse Pattern

Throughout the codebase, text is sanitized before pattern matching:

```
Raw Source → sanitizeForParsing() → Safe Text → Regex Matching
```

Sanitization replaces strings and comments with spaces (preserving character positions). This ensures:
- No false matches inside string literals
- No false matches inside comments
- Character offsets remain valid for error position reporting

### 4. Dual Checksum Strategy

The extension uses two complementary approaches for file checksum generation:

**Primary — COM-Based via PowerShell:**
The Hamilton `HxSecurityCom` COM object is invoked via 32-bit PowerShell on every save. This ensures the checksum format always matches what Hamilton expects and provides automatic compatibility with Hamilton software updates.

**Secondary — Native CRC-32 Implementation:**
The `computeHslChecksum()` function in `blockMarkers.ts` implements the CRC-32 algorithm natively in TypeScript. This is used for:
- `.med` file checksum generation (where the COM object is not needed)
- Scenarios where the COM object is unavailable
- Validation and testing

The native implementation was validated against 244+ Hamilton-shipped files using latin1 (ISO 8859-1) encoding — a critical detail discovered during reverse-engineering, as UTF-8 produces incorrect results for files containing non-ASCII bytes.

### 5. Block Marker Reverse-Engineering

The block marker system was fully reverse-engineered to enable VS Code–based method editing without losing compatibility with the Hamilton Method Editor. Key design decisions:

- **Safety-first approach** — three independent guards prevent accidental modification of library files
- **Idempotent renumbering** — row renumbering produces the same output when run multiple times
- **GUID preservation** — step instance GUIDs are never regenerated during correction, only row numbers change
- **Fixed ActivityData template** — the visual flowchart blob is identical between empty and complex methods, so a pre-extracted template is used instead of generating it
- **Alphabetical GUID sorting** — `.med` step sections are sorted alphabetically by instance GUID, matching Hamilton's own ordering

The full specification is documented in [[Hamilton HSL Block Marker Specification & SDK]].

### 6. File-System Caching for Global Index

The global index is cached as JSON in VS Code's global storage directory. This provides:
- Persistent cache across VS Code sessions
- Fast startup after initial indexing
- Automatic invalidation based on file modification times

---

## Extension Lifecycle

```
1. User opens .hsl file
       │
2. VS Code fires onLanguage:hsl
       │
3. activate() runs:
   ├── buildCompletionItems() → static completion items ready
   ├── registerHslIntelliSense() → begins async library indexing
   └── createHslDiagnostics() → event handlers registered
       │
4. Library indexing (async):
   ├── Check for cached index
   ├── If cached and valid → load from JSON
   ├── If not → walk file tree, parse all files, save cache
   └── Global index ready
       │
5. User interacts with editor:
   ├── Typing → completion providers fire
   ├── Hover → hover provider fires
   ├── Type ( → signature help fires
   ├── Edit → diagnostics refresh
   └── Save → block marker correction (method .hsl only)
            → diagnostics refresh
            → CRC-32 checksum generation (all .hsl/.hs_/.sub)
       │
6. VS Code closes → deactivate() (no-op)
```

---

## TypeScript Compilation

The extension is written in TypeScript and compiled to JavaScript:

**tsconfig.json settings:**

| Setting | Value | Purpose |
|---------|-------|---------|
| `target` | ES2020+ | Modern JavaScript output |
| `module` | CommonJS | Node.js module system (required by VS Code) |
| `outDir` | `out` | Compiled JS output directory |
| `sourceMap` | true | Debug support |
| `strict` | true | Full TypeScript type checking |

**Build command:**

```bash
npm run compile
# or
tsc -p .
```

The compiled output in `out/` is what VS Code actually loads. The `main` field in `package.json` points to `./out/extension.js`.

---

## Dependency Graph

```
extension.ts
   │
   ├── imports from builtins.ts
   │     └── BUILTIN_FUNCTIONS, ELEMENT_FUNCTIONS, KEYWORDS, buildCompletionItems
   │
   ├── imports from diagnostics.ts
   │     └── createHslDiagnostics
   │         ├── uses BUILTIN_FUNCTIONS, ELEMENT_FUNCTIONS from builtins.ts
   │         └── imports correctBlockMarkersOnSave from medGenerator.ts
   │
   └── imports from hslIntellisense.ts
         └── registerHslIntelliSense
             └── uses BUILTIN_FUNCTIONS, ELEMENT_FUNCTIONS from builtins.ts

medGenerator.ts
   │
   └── imports from blockMarkers.ts
         └── parseBlockMarkers, STEP_CLSID, TRIPLE_BRACE_CLSIDS,
             generateInstanceGuid, computeHslChecksum, hasStepBlockMarkers,
             renumberBlockMarkers, StepBlockMarker, StructuralBlockMarker

blockMarkers.ts
   │
   └── imports from crypto (Node.js built-in)
         └── randomUUID for GUID generation
```

The module graph has two independent subtrees:
- **IntelliSense path:** `extension.ts` → `hslIntellisense.ts` → `builtins.ts`
- **Block marker path:** `diagnostics.ts` → `medGenerator.ts` → `blockMarkers.ts`

Both subtrees use `builtins.ts` for symbol data, but block marker modules (`blockMarkers.ts`, `medGenerator.ts`) are completely independent of IntelliSense modules.

---

## Error Handling Strategy

The extension follows a fail-safe philosophy:

- **Missing library root:** Logs warning, provides no library completions, all other features work
- **Parse errors:** Silently skips unparseable constructs, provides results from successfully parsed parts
- **COM object unavailable:** Checksum generation fails silently, editor continues normally
- **Block marker correction failure:** Caught in try/catch, does not prevent checksum generation
- **HxCfgFilConverter.exe missing:** `.med` sync fails silently, `.hsl` editing still works
- **Cache corruption:** Rebuilds index from scratch
- **File access errors:** Caught and logged, does not crash the extension

No feature failure in one subsystem affects the others.


# 16 — Troubleshooting and FAQ

This page addresses common issues, frequently asked questions, and known limitations of the HSL VS Code extension.

---

## Common Issues

### Extension Not Activating

**Symptoms:** No syntax highlighting, no completions, no diagnostics.

**Possible Causes:**

| Cause | Solution |
|-------|----------|
| File not recognized as HSL | Check file extension is `.hsl`, `.hs_`, or `.sub`. Check the language indicator in the VS Code status bar (bottom-right). |
| Extension not installed | Open Extensions panel (`Ctrl+Shift+X`) and search for "HSL". Install if not present. |
| Extension disabled | Check Extensions panel for "HSL" — it should show as enabled. |
| VS Code version too old | Extension requires VS Code `^1.85.0`. Update VS Code if needed. |

**Manual language assignment:** Click the language indicator in the status bar and select "HSL" from the list.

---

### No Auto-Completion Suggestions

**Symptoms:** Typing does not show completion popup.

**Possible Causes:**

| Cause | Solution |
|-------|----------|
| VS Code suggestions disabled | Set `editor.quickSuggestions` to `true` in settings |
| Trigger characters disabled | Set `editor.suggestOnTriggerCharacters` to `true` |
| Extension not activated | See "Extension Not Activating" above |
| Typing inside a string or comment | Completions are intentionally suppressed inside strings and comments |

---

### No Library Completions (Only Built-ins)

**Symptoms:** Built-in functions like `Trace()` appear, but library functions do not.

**Possible Causes:**

| Cause | Solution |
|-------|----------|
| Library root not set correctly | Check `hsl.libraryRoot` in settings. Default is `C:\Program Files (x86)\Hamilton\Library`. |
| Library root path does not exist | Verify the path exists on disk |
| Index still building | On first activation, indexing may take several seconds. Look for a progress notification. |
| Index cache corrupted | Reload the VS Code window (`Ctrl+Shift+P` → "Reload Window") to rebuild the cache |

---

### Checksum Not Generated on Save

**Symptoms:** Saved files are rejected by Hamilton software with a security validation error.

**Possible Causes:**

| Cause | Solution |
|-------|----------|
| Hamilton software not installed | Install Hamilton VANTAGE, STAR, or Nimbus software |
| COM object not registered | The `Hamilton.HxSecurityCom` COM object must be registered in the 32-bit registry |
| 32-bit PowerShell not available | Verify `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe` exists |
| PowerShell execution policy | Try running VS Code as administrator, or set execution policy to allow scripts |
| File not recognized as HSL | Only files with language ID `hsl` trigger checksum generation |

**Manual checksum workaround:** Use the .NET utility from the repository:
```
dotnet\AddCheckSum\bin\Debug\AddCheckSum.exe "path\to\file.hsl"
```

---

### False Diagnostic Errors

**Symptoms:** Red/yellow squiggles appear on valid code.

**Possible Causes:**

| Cause | Solution |
|-------|----------|
| Complex nested expressions | The regex-based parser may not handle deeply nested constructs. The code will still compile correctly. |
| Unusual string formatting | Format string validation may report false positives for unconventional patterns. |
| Non-standard function signatures | If a function has variable arguments, the arity checker may flag valid calls. |

**Note:** Diagnostics from this extension are advisory. The Hamilton compiler is the authoritative validator. If the code compiles and runs correctly in the Hamilton environment, diagnostic warnings can be safely ignored.

---

### Slow Startup or "Indexing Library" Progress Bar

**Symptoms:** VS Code appears slow when opening the first HSL file, with a progress notification.

**Explanation:** This is normal on first activation. The extension needs to scan and parse all HSL files in the library root. For large libraries (thousands of files), this can take 10-30 seconds.

**Mitigations:**
- The index is cached to disk — subsequent startups are fast
- Keep the library root pointed at the minimal necessary directory
- Avoid including non-Hamilton files in the library root

---

### Hover Documentation Not Showing

**Symptoms:** Hovering over a function name shows nothing.

**Possible Causes:**

| Cause | Solution |
|-------|----------|
| Hover disabled | Set `editor.hover.enabled` to `true` |
| Function not in index | The function may not be in the built-in list or the library index |
| Cursor position wrong | Hover must be exactly on the function name, not on whitespace or parameters |

---

### Signature Help Not Appearing

**Symptoms:** Typing `(` after a function name does not show parameter hints.

**Possible Causes:**

| Cause | Solution |
|-------|----------|
| Parameter hints disabled | Set `editor.parameterHints.enabled` to `true` |
| Function not recognized | The function must be in the built-in list or the library index |
| Inside a string or comment | Signature help doesn't trigger in non-code regions |

---

## Frequently Asked Questions

### Q: What Hamilton systems does this extension support?

**A:** The extension supports all Hamilton systems that use the HSL programming language:
- Hamilton VANTAGE
- Hamilton Microlab STAR
- Hamilton Microlab STARlet
- Hamilton STAR-V (Verification)
- Hamilton Nimbus

The extension provides language support (editing, completion, diagnostics) — it does not directly control instruments.

---

### Q: Does this extension replace the Hamilton Method Editor?

**A:** No. This extension provides a modern code editing experience in VS Code but does not replace the Hamilton Method Editor. Key differences:

| Feature | VS Code + HSL Extension | Hamilton Method Editor |
|---------|------------------------|----------------------|
| Code editing | Full-featured with IntelliSense | Basic editor |
| Graphical method design | Not available | Full support |
| Deck layout editing | Not available | Full support |
| Compilation | Not available | Full support |
| Simulation | Not available | Full support |
| Instrument control | Not available | Full support |

The extension is best used alongside the Hamilton Method Editor — write code in VS Code for the superior editing experience, then compile and run in the Hamilton environment.

---

### Q: Can I disable specific diagnostic checks?

**A:** Currently, no. All diagnostic checks run together and cannot be individually toggled. This is a known limitation. If a specific diagnostic produces too many false positives, you can:
- Ignore the warnings (they don't prevent compilation)
- Structure your code to avoid the flagged patterns

---

### Q: Does the extension work on macOS or Linux?

**A:** Partially. Syntax highlighting, code completion, and most IntelliSense features work on any platform. However:
- **Checksum generation** requires Windows (COM object dependency)
- **Library indexing** requires the Hamilton Library folder, which is only available on Windows with Hamilton software installed
- **File paths** in `#include` directives use Windows path separators

For full functionality, use Windows with Hamilton software installed.

---

### Q: How do I add my own functions to the completion list?

**A:** You don't need to — the extension automatically discovers functions from:
1. The file you're currently editing
2. All files reachable via `#include` directives
3. All files in the library root

Simply write your functions in `.hsl` files under the library root, and they'll appear in completions.

---

### Q: Why does the extension use 32-bit PowerShell?

**A:** The Hamilton `HxSecurityCom` COM object is a 32-bit component. On 64-bit Windows, the default PowerShell is 64-bit and cannot load 32-bit COM objects. The extension explicitly uses the 32-bit PowerShell located at `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe` to ensure compatibility.

---

### Q: What is the `=+` / `=-` diagnostic about?

**A:** In HSL (and C-like languages), the compound assignment operators are `+=` and `-=`. Writing `=+` or `=-` is likely a typo — it means "assign positive/negative value" rather than "add to / subtract from". The diagnostic warns about this common mistake:

```hsl
// Likely a bug:
x =+ 5;   // Assigns +5 to x (same as x = 5)

// Probably intended:
x += 5;   // Adds 5 to x
```

---

### Q: How are `#include` paths resolved?

**A:** The extension tries multiple strategies in order:
1. **Absolute path** — used as-is if starts with a drive letter
2. **Relative to current file** — joined with the directory of the file being edited
3. **Relative to library root** — joined with `hsl.libraryRoot`
4. **Basename search** — searches the global index for a file with the same name

---

### Q: What happens when I save a file?

**A:** On save, up to three things happen in sequence:
1. **Block marker correction** (method `.hsl` files only) — step rows are renumbered sequentially and the companion `.med` file is rebuilt. This only applies to method files that already contain block markers and have a companion `.med`/`.smt` file. Library files are never modified.
2. **Diagnostics refresh** — all diagnostic checks run on the saved content
3. **Checksum generation** — the Hamilton COM object is invoked to embed a security checksum in the file

All three happen automatically and do not require user interaction. See [[Hamilton HSL Block Marker Specification & SDK]] for details on block marker correction.

---

### Q: Will the extension modify my library files?

**A:** No. The block marker correction system has a three-layer safety guard that prevents any modification to library files:
1. Only `.hsl` files are processed (not `.sub`, `.hs_`, etc.)
2. The file must already contain step block markers (libraries never have them)
3. A companion `.med` or `.smt` file must exist alongside the `.hsl` file

This was validated against 244+ Hamilton-shipped files, including 195+ library files — none were affected.

---

## Known Limitations

These are documented limitations of the current version:

| Limitation | Description |
|------------|-------------|
| **No go-to-definition** | The extension does not support "Go to Definition" or "Find All References" |
| **No rename refactoring** | Symbol renaming is not supported |
| **No formatting** | Code formatting / auto-indent is not provided |
| **No debugging** | No debug adapter for HSL |
| **No compilation** | Cannot compile HSL from VS Code — use the Hamilton Method Editor |
| **Regex-based parsing** | May miss edge cases in complex code; not a full parser |
| **No workspace symbol search** | `Ctrl+T` workspace symbol search is not supported |
| **Checksum Windows-only** | Automatic checksum generation requires Windows with Hamilton software |
| **Single library root** | Only one library root directory is supported at a time |
| **No multi-root workspace** | Extension does not support VS Code multi-root workspaces for library resolution |
| **Block marker correction requires HxCfgFilConverter** | `.med` file rebuilding depends on `HxCfgFilConverter.exe` from the Hamilton installation |
| **Unknown device CLSIDs** | Some device-specific CLSIDs (e.g., newer ML_STAR commands) may not be in the built-in registry |

---

## Reporting Issues

If you encounter a bug or have a feature request:

1. Check this troubleshooting guide first
2. Check the [VS Code Output panel](command:workbench.action.output.toggleOutput) for error messages (select "HSL" from the output channel dropdown if available)
3. Open an issue on the GitHub repository with:
   - VS Code version
   - Extension version
   - Steps to reproduce
   - Expected vs. actual behavior
   - Relevant HSL code snippet (if applicable)


