This dictionary provides definitions for acronyms, technical terms, and abbreviations used throughout the HSL/VENUS documentation.

---

## Core Product & Platform Names

| Term / Acronym | Expands To | Meaning (HSL / VENUS context) |
| -------------- | ---------- | ----------------------------- |
| **HSL** | Hamilton Standard Language | The underlying programming language used by Hamilton's ecosystem; you can also embed HSL code blocks directly inside a VENUS method. |
| **VENUS** | (Product name) | Hamilton software used to build methods; applies across platforms like STAR, NIMBUS, and VANTAGE. |
| **Vector** | (Product name) | The underlying "Vector" environment referenced by the VENUS programming docs (assumed familiarity). |
| **ML** | Microlab | "Microlab" appears in device/resource naming like `ML_STAR` (Microlab STAR). |
| **STAR** | Microlab STAR | Hamilton liquid handler platform referred to in VENUS docs; device examples include `ML_STAR`. |
| **NIMBUS** | (Product name) | Hamilton platform covered by VENUS programming guidelines. |
| **VANTAGE** | Microlab VANTAGE | Hamilton platform covered by VENUS programming guidelines. |
| **INSTINCT V** | (Product name) | Separate software for Microlab VANTAGE referenced as not directly addressed by the VENUS practices doc. |
| **ASW** | Application Software | Hamilton term referenced by the practices doc (e.g., ASW programming guidelines; ASW dialogs). |
| **IVD** | In Vitro Diagnostics | System flag in registry indicating IVD-mode operation. |

---

## COM / Automation Terms

| Term / Acronym | Expands To | Meaning (HSL / VENUS context) |
| -------------- | ---------- | ----------------------------- |
| **COM** | Component Object Model | Windows component model often used for Automation; HSL can create/use Automation objects (COM Automation style). |
| **OLE** | Object Linking and Embedding | Microsoft tech built on COM concepts; supports linking vs embedding objects/doc content. |
| **COM/OLE Interop** | COM Interop | .NET ↔ COM bridging via wrappers/proxies so managed and unmanaged code can communicate. |
| **RCW** | Runtime Callable Wrapper | Managed proxy that lets .NET call a COM object; handles marshaling calls. |
| **CCW** | COM Callable Wrapper | Native/COM-facing proxy that lets COM clients call into a managed .NET object. |
| **CLR** | Common Language Runtime | .NET runtime that provides RCW/CCW plumbing for COM interop scenarios. |
| **PIA** | Primary Interop Assembly | Official interop assembly for COM types; can be generated/recognized by tooling. |
| **Tlbimp.exe** | Type Library Importer | Tool that converts a COM type library into a .NET interop assembly. |
| **oleview.exe** | OLE/COM Object Viewer | Windows SDK tool to inspect installed COM objects, interfaces, and type libraries. |
| **CLSID** | Class ID | Registry identifier for a COM class; referenced in HSL Automation docs (CLSID/TypeLib/ProgID keys). |
| **TypeLib** | Type Library | COM metadata describing interfaces/types; referenced in HSL Automation docs. |
| **ProgID** | Programmatic ID | Human-readable COM identifier (e.g., `"Outlook.Application"`). |
| **GUID** | Globally Unique Identifier | Used to identify COM interfaces (example shows `{...}` interfaceId strings). |
| **IDispatch** | Dispatch Interface | HSL event hookup reads type libraries and connects to an outgoing dispatch interface for Automation events. |
| **IUnknown** | Unknown Interface | The base COM interface from which all other COM interfaces derive. |
| **VARIANT** | Variant Data Type | COM universal data type that can hold different types of values. |
| **SAFEARRAY** | Safe Array | COM array type used for passing arrays between COM components safely. |
| **VT_*** | Variant Types | Automation variant type identifiers (e.g., VT_BSTR for strings, VT_DISPATCH for objects, VT_BOOL for booleans). |
| **Automation** | COM Automation | HSL can integrate Automation components using `CreateObject()` and then set properties/call methods like native objects. |
| **CreateObject()** | (HSL function) | Creates an Automation object instance (optionally `withEvents`). |
| **ReleaseObject()** | (HSL function) | Explicitly releases an Automation object reference (only needed in special cases). |
| **withEvents** | (Parameter name) | When `hslTrue`, enables event interception for Automation objects (with restrictions). |

---

## Scheduler & Workflow Terms

| Term / Acronym | Expands To | Meaning (HSL / VENUS context) |
| -------------- | ---------- | ----------------------------- |
| **Scheduler** | (Subsystem) | Arranges methods according to timing and precedence constraints. |
| **Executor** | (Subsystem) | Executes scheduled activities; referenced alongside Scheduler in workflow definitions. |
| **Workflow** | (Scheduler term) | A set of HSL methods with precedence relations defining order of execution. |
| **Task** | (Scheduler term) | An instance of a method compiled by the Scheduler; shown as a line in a task-oriented Gantt chart. |
| **Activity** | (Scheduler term) | An HSL block with a processing specification that the Scheduler and Executor runs. |
| **Pre-Activity** | (Scheduler term) | Preprocessing steps performed before the main activity. |
| **Post-Activity** | (Scheduler term) | Postprocessing steps performed after the main activity. |
| **Resource** | (Scheduler term) | Something needed to perform activities (e.g., a liquid handler, pipette channel). |
| **Unit** | (Scheduler term) | A resource's service unit(s); dedicated vs parallel units for scheduling decisions. |
| **Gantt Chart** | (Visualization) | Visual representation of the schedule; can be task-oriented or resource-oriented. |
| **Task Graph** | (Data structure) | Graph where nodes represent tasks and arcs represent precedence relations. |
| **Activity Graph** | (Data structure) | Graph where nodes represent activities and arcs represent precedence. |
| **RGB** | Red, Green, Blue | Color space used for defining activity colors in the scheduler. |
| **Processing Specification** | (Scheduler term) | The timing/resource metadata attached to an activity (duration, required resources, constraints). |
| **scheduleronly** | (HSL statement) | Block processed for scheduling/planning logic, but not executed as normal runtime code by the Executor. |
| **executoronly** | (HSL statement) | Block processed for execution logic, separated from scheduler-only planning logic. |
| **actionblock** | (HSL statement) | Scheduler-aware timed block that represents elapsed time without requiring resources. |
| **oncancelaction** | (HSL statement) | Cancel-handler block associated with an `actionblock`. |
| **ControlPolicy** | (Scheduler setting) | Controls whether activities may start earlier than originally planned. |
| **ErrorPolicy** | (Scheduler setting) | Controls scheduler behavior after unhandled errors (e.g., cancel-handler execution behavior). |
| **BranchingMode** | (Scheduler setting) | Controls branching strategy for scheduler optimization (depth-first vs breadth-first). |
| **ControlCycleTime** | (Scheduler setting) | Millisecond interval between scheduler control cycles. |
| **taskPreActivationTime** | (Scheduler setting) | Lead time before task activation, used by scheduler control flow. |
| **MaxActivityDurationFactor** | (Scheduler setting) | Multiplier used to compute default maximum planned activity duration. |
| **SearchingIntervalFactor** | (Scheduler setting) | Multiplier controlling incremental time interval used while searching schedules. |

---

## Task States

| Term | Meaning |
| ---- | ------- |
| **notScheduled** | Task has not been scheduled yet. |
| **notSchedulable** | Task cannot be scheduled (constraint violations, missing resources, etc.). |
| **scheduled** | Task is scheduled and waiting to run. |
| **running** | Task is currently being executed. |
| **processed** | Task has completed execution. |
| **cancelling** | Task is in the process of being cancelled. |
| **cancelled** | Task was cancelled before completion. |
| **unscheduled** | Task was removed from the schedule. |

---

## Serial Communications Terms

| Term / Acronym | Expands To | Meaning (HSL / VENUS context) |
| -------------- | ---------- | ----------------------------- |
| **RS-232** | Recommended Standard 232 | Serial communications standard referenced directly in HSL docs. |
| **COM port** | Communications Port | In RS-232 context, means the serial port (not "Component Object Model"). |
| **ACK** | Acknowledge | Flow control character; ASCII 006. |
| **NAK** | Negative Acknowledge | Flow control character; ASCII 021. |
| **STX** | Start of Text | Data formatting character; ASCII 002. |
| **ETX** | End of Text | Data formatting character; ASCII 003. |
| **ASCII** | American Standard Code for Information Interchange | Character encoding standard used in communications; characters referenced by numeric code. |
| **RTS** | Request To Send | Serial handshaking signal. |
| **CTS** | Clear To Send | Serial handshaking signal (response to RTS). |
| **DTR** | Data Terminal Ready | Serial control signal indicating terminal is ready. |
| **DSR** | Data Set Ready | Serial control signal indicating modem/device is ready. |
| **XON** | Transmit On | Software flow control; ASCII 017. |
| **XOFF** | Transmit Off | Software flow control; ASCII 019. |
| **CR** | Carriage Return | Line delimiter character; ASCII 013. |
| **LF** | Line Feed | Line delimiter character; ASCII 010. |

---

## Database & File Formats

| Term / Acronym | Expands To | Meaning (HSL / VENUS context) |
| -------------- | ---------- | ----------------------------- |
| **SQL** | Structured Query Language | Database query language; HSL examples show usage (SELECT/INSERT) against data sources. |
| **ISAM** | Indexed Sequential Access Method | Database access method mentioned as limitation in HSL SQL examples. |
| **Jet** | Microsoft Jet Database Engine | Database engine mentioned in HSL SQL examples. |
| **CSV** | Comma-Separated Values | File delimiter format; HSL constant `hslCSV`. |
| **XLS** | Excel Workbook (legacy) | Excel file format; examples show opening Excel-like sources. |
| **MDB** | Microsoft Access Database | Access database format; mentioned as `FundamentalSQL.mdb` (Jet DB). |
| **RTF** | Rich Text Format | The "topic file" format when creating HSL library help files. |
| **HPJ** | Help Project | Help Workshop project file extension for HSL library help. |
| **CNT** | Help Contents | Help contents file extension for HSL library help. |
| **HLP** | WinHelp Help File | Output compiled help file extension. |
| **BMP** | Bitmap Image | 32×32 bitmap icons can be supplied for a library's graphical representation. |
| **LAY** | Layout File | Deck layout file extension used for instrument deck definitions. |

---

## HSL Data Types

| Term | Meaning |
| ---- | ------- |
| **variable** | Loosely-typed variable that can hold integer, float, string, or boolean values. |
| **sequence** | Collection of labware positions used for pipetting operations. |
| **string** | Character sequence data type. |
| **device** | Represents an instrument and its deck layout. |
| **dialog** | Input/output dialog box for user interaction. |
| **object** | COM automation object reference. |
| **timer** | Time management object. |
| **event** | Synchronization object for concurrent operations. |
| **file** | File handling object. |
| **error** | Error object containing error information. |
| **char** | Storage type for structures only (character). |
| **short** | Storage type for structures only (16-bit integer). |
| **long** | Storage type for structures only (32-bit integer). |
| **float** | Storage type for structures only (floating-point). |

---

## Programming Concepts

| Term / Acronym | Expands To | Meaning (HSL / VENUS context) |
| -------------- | ---------- | ----------------------------- |
| **BNF** | Backus-Naur Form | Grammar notation used to define HSL syntax. |
| **GUI** | Graphical User Interface | Used in VENUS context (e.g., dashboards/launchers) and as "GUI processes" in HSL APIs. |
| **HSL Method Editor** | (Tool name) | The editor/analyzer environment where include guards + `HSL_RUNTIME` patterns help speed edit-time parsing. |
| **Preprocessor** | (Compiler stage) | "Macro" stage before compilation; used for `#include` and include-guards in HSL libraries. |
| **`#include`** | (Preprocessor directive) | Includes another HSL file/library into the source (commonly at the top). |
| **`__filename__`** | (Preprocessor token) | Expands to the current file name, used with `#include __filename__ <ext>` patterns. |
| **`#pragma once`** | (Preprocessor directive) | Includes a file only once per namespace during analysis/parse/execute flow. |
| **`#pragma global`** | (Preprocessor directive) | Includes a file once globally (outside namespaces), enabling shared/global library behavior. |
| **Include Guard** | (Pattern) | Prevents including the same library multiple times (avoids redefinition errors). |
| **`#ifndef / #define / #endif`** | (Preprocessor directives) | Common include-guard syntax used in HSL libraries. |
| **HSL_RUNTIME** | (Parser constant) | Defined at **run-time** (not edit-time); used to split "header/stub" vs "runtime implementation" blocks for libraries. |
| **Namespace** | (Declarative region) | Region that provides scope for identifiers; used to organize library functions. |
| **Translation Unit** | (Compile concept) | Single HSL source file processed by the parser/compiler. |
| **Lexer** | (Compiler stage) | Tokenizer that breaks source code into tokens. |
| **Parser** | (Compiler stage) | Syntax analyzer that builds a parse tree from tokens. |
| **Analyzer** | (Tool) | Code analysis tool that checks for errors and provides diagnostics. |
| **Symbol Table** | (Compiler/runtime structure) | Internal table that stores identifiers (variables, functions, members) and their bindings. |
| **Block Marker** | (Control directive) | Special source marker (for generated code regions/light parse behavior) used by Analyzer tooling. |
| **Light Parse** | (Analyzer mode) | Faster partial analysis mode where some marked blocks may be skipped or forced for analysis. |
| **HxRun / HXRUN.EXE** | (Runtime executable) | Hamilton runtime executable used to execute HSL methods from file paths. |
| **IHxExecute::SetInput()** | (Execution API) | Interface call used to provide input file context to the Executor. |
| **L-value** | Left-value | Expression that can appear on the left-hand side of an assignment (assignable location). |
| **R-value** | Right-value | Expression that can appear on the right-hand side of an assignment (value). |

---

## HSL Keywords & Specifiers

| Term | Meaning |
| ---- | ------- |
| **synchronized** | Function declaration specifier ensuring thread-safe execution. |
| **private** | Access specifier restricting visibility to the declaring namespace/library. |
| **static** | Storage specifier indicating the variable persists across function calls. |
| **global** | Scope specifier indicating variable is accessible globally. |
| **const** | Constant specifier indicating the value cannot be changed. |
| **Fork** | Creates a new parallel thread of execution. |
| **Join** | Waits for a parallel thread to complete. |
| **Trace** | Debug output function for logging. |
| **onerror** | Error handler directive for catching errors. |
| **resume next** | (Error handling statement) | Continues execution after an error (either directly or from within an error handler flow). |
| **oncanceltask** | Task cancel handler directive. |
| **lock / unlock** | (Synchronization statements) | Enter/leave critical execution regions to avoid interruption during sensitive operations. |
| **abort** | Statement to terminate execution immediately. |

---

## Predefined Constants

| Term | Meaning |
| ---- | ------- |
| **hslTrue / hslFalse** | Boolean constants (true/false). |
| **hslInfinite** | Infinite timeout value. |
| **hslSchedulingStart** | Relates method to scheduling start time. |
| **hslLatestTaskStart** | Relates to latest task start time. |
| **hslLatestTaskEnd** | Relates to latest task end time. |
| **hslUseDefault** | Use system default values. |
| **HSL_SCHEDULE** | Auto-defined constant for workflow definitions. |
| **HSL_ACTION_METHOD** | Auto-defined constant for methods with actions. |
| **hslSynchronous / hslAsynchronous** | Execution concurrency mode constants. |
| **hslInteger / hslFloat / hslString** | Type identifier constants. |
| **hslRead / hslWrite / hslAppend** | File open-mode constants (read, write, append). |
| **hslCSVDelimited / hslTabDelimited / hslFixedLength / hslAsciiText** | File delimiter constants for parsing text/record data sources. |
| **hslOKOnly / hslOKCancel / hslAbortRetryIgnore / hslYesNo / hslYesNoCancel / hslRetryCancel** | Message box button-layout constants. |
| **hslError / hslQuestion / hslExclamation / hslInformation** | Message box icon-style constants. |
| **hslDefButton1 / hslDefButton2 / hslDefButton3** | Message box default-button selection constants. |
| **hslCancelTryContinue** | Error handling constant for cancel-try-continue recovery behavior. |

---

## Error Types

| Term | Meaning |
| ---- | ------- |
| **Syntax Error** | Error detected during translation/compile-time (invalid code structure). |
| **Scheduling Error** | Error detected during the scheduling phase (constraint violations, etc.). |
| **Runtime Error** | Error detected during execution (exceptions, failed operations). |
| **Execution Error** | Same as runtime error. |

---

## GUI & User Interface

| Term / Acronym | Expands To | Meaning (HSL / VENUS context) |
| -------------- | ---------- | ----------------------------- |
| **MessageBox** | (Function) | Function to display a message dialog to the user. |
| **InputBox** | (Function) | Function to display an input dialog to get user input. |
| **LCID** | Locale Identifier | Locale identifier in help projects (e.g., `LCID=0x409` for US English). |

---

## Environment & System

| Term / Acronym | Expands To | Meaning (HSL / VENUS context) |
| -------------- | ---------- | ----------------------------- |
| **PATH** | (Environment variable) | HSL runtime file search uses locations listed in the system PATH environment variable. |
| **ANSI C** | American National Standards Institute C | HSL documentation references "ANSI C standard" behavior for numeric constants (note: HSL omits unsigned constants). |
| **NTRs** | *(not expanded in docs)* | Mentioned in VENUS practices; not fully defined in documentation. |

---

## Help System Language Codes

| Code | Language |
| ---- | -------- |
| **Deu** | German |
| **Enu** | English (US) |
| **Esn** | Spanish |
| **Fra** | French |
| **Ita** | Italian |

---

## References

[1]: https://learn.microsoft.com/en-us/dotnet/framework/interop/ "COM Interop - Microsoft Learn"
[2]: https://learn.microsoft.com/en-us/windows/win32/com/ole-background "OLE Background - Microsoft Learn"
[3]: https://learn.microsoft.com/en-us/dotnet/standard/native-interop/com-callable-wrapper "COM Callable Wrapper - Microsoft Learn"
[4]: https://learn.microsoft.com/en-us/dotnet/framework/interop/type-library-importer "Type Library Importer - Microsoft Learn"
[5]: https://learn.microsoft.com/en-us/dotnet/framework/tools/tlbimp-exe-type-library-importer "Tlbimp.exe - Microsoft Learn"
[6]: https://learn.microsoft.com/en-us/windows/win32/com/ole-com-object-viewer "OLE/COM Object Viewer - Microsoft Learn"
