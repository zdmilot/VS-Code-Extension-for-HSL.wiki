# HxRun Simulation Mode and the VS Code HSL Debugger

This document explains how Hamilton's Run Control engine (`HxRun.exe`) handles simulation, how the VS Code HSL Debugger's approach differs, and what the `.trc` trace log format looks like.

---

## How Hamilton's HxRun.exe Simulation Works

When you press **Simulate** (F5) in the Hamilton Method Editor, the editor launches `HxRun.exe` with a `SimulateMode` flag. The same binary runs both real hardware execution and simulation -- the difference is entirely internal.

### What HxRun.exe Does in Simulation

1. **Parses and compiles the HSL source** using the same compiler path as a real run (the "Analyze method" phase in the trace log).
2. **Loads the deck layout** (`.lay` file) and creates virtual instrument objects for every device on the deck (ML_STAR, HHS, ODTC, etc.).
3. **Executes every HSL statement**, including all control flow, variable assignments, function calls, sequence operations, and library includes -- identically to a real run.
4. **Device steps return simulated success.** When the interpreter hits a device command like `ML_STAR._541143F5_7FA2_11D3_AD85_0004ACB1DCB2(...)` (Aspirate), it does NOT send firmware commands over USB/RS-232. Instead, the virtual instrument object returns a success result with plausible default values:
   - Liquid Level Detection (LLD) returns a fixed height (e.g., 2.0 mm)
   - Aspiration/dispense volumes are assumed to succeed
   - Tip pickup/eject operations update internal state but no motors move
   - Error recovery paths are skipped (no errors to recover from)
5. **Sequence positions are tracked** exactly as in a real run. `GetCurrentPosition()`, `SetCurrentPosition()`, `Increment()`, `GetTotal()` -- all work correctly.
6. **Trace output is written** to a `.trc` file in the `Hamilton\LogFiles` directory, in the same format as a real run.

### What Simulation Is NOT

- It is **not** a physics engine or liquid dynamics simulator. There is no model of actual liquid behavior.
- It does **not** emulate firmware. The firmware protocol (CAN bus commands to the Hamilton instrument) is never generated.
- It does **not** validate that your physical tip racks have tips, that your labware is actually on the deck, or that your volumes are physically achievable. It only checks that the HSL code is syntactically and semantically valid and that sequences resolve.
- It does **not** time operations realistically. A 30-minute method simulates in seconds because there are no physical movements to wait on.

### Summary

Hamilton simulation is best described as a **virtual device abstraction that returns success for all hardware operations**. The HSL interpreter is real, the control flow is real, the sequence tracking is real -- but the firmware layer is bypassed with canned success responses. It is emphatically not "smoke and mirrors" -- it is a genuine execution of your method logic with a stubbed hardware layer.

---

## How the VS Code HSL Debugger Differs

The VS Code HSL Debugger (`hsl_runtime`) is a **complete reimplementation** of the HSL execution pipeline in Python. It does not use `HxRun.exe`, `HxHSLMetEd.exe`, or any Hamilton COM/DLL components at runtime.

### Architecture Comparison

| Aspect | HxRun.exe | VS Code HSL Debugger |
|--------|-----------|---------------------|
| Language | C++ (COM) | Python 3.13 |
| HSL Compiler | Hamilton proprietary | Custom preprocessor + lexer + parser |
| Interpreter | Hamilton proprietary | Custom AST interpreter |
| Device Objects | Virtual COM objects | Python stub classes |
| COM Objects | Real COM via CoCreateInstance | Pure-Python implementations |
| Deck Layout | Loaded from .lay file | Not loaded (sequences from HSL only) |
| .stp File | Read for step parameters | Not read (steps are stubs) |
| Libraries | Compiled from .hsl/.sub | Preprocessed + interpreted from source |
| Trace Output | Written by HxRun engine | Written by Python to match .trc format |
| Hardware | Stubbed at firmware layer | Stubbed at interpreter layer |

### What the VS Code Debugger Provides

- **Offline method validation** without Hamilton software installed (other than library files for `#include` resolution)
- **Step-through debugging** with VS Code integration (planned)
- **COM object simulation** via pure Python implementations (e.g., `BarcodedTipTracking.Engine` backed by SQLite)
- **Trace log output** in Hamilton `.trc` format for comparison with real runs
- **Cross-platform potential** (no dependency on Hamilton's Win32 COM infrastructure at runtime)

### Limitations vs. HxRun.exe

- No `.lay` file parsing -- the debugger cannot validate deck positions or carrier assignments
- No `.stp` file reading -- pipetting parameters (volumes, LLD settings, liquid classes) are not available
- Not all HSL builtins are implemented (work in progress)
- Device step CLSIDs are recognized but parameters are not decoded
- No error recovery simulation

---

## The .trc Trace Log Format

Both HxRun.exe and the VS Code HSL Debugger write trace logs in the same plain-text format. Each line is prefixed with a millisecond-precision timestamp.

### Format

```
{timestamp} Venus software version: {version}
{timestamp} SYSTEM : Analyze method - start; Method file {path}
{timestamp} SYSTEM : Analyze method - complete; 
{timestamp} SYSTEM : Start method - start; 
{timestamp} SYSTEM : Start method - progress; User name: {username}
{timestamp} SYSTEM : Start method - progress; Phoenix software version: {phoenix_version}
{timestamp} SYSTEM : Start method - progress; Database version: Standard
{timestamp} SYSTEM : Start method - progress; Sample tracking: Off
{timestamp} SYSTEM : Start method - progress; Vector Database: Off
{timestamp} SYSTEM : Start method - progress; Vector Database connection: Database 'HamiltonVectorDB' on Microsoft SQL Server 'LOCALHOST\HAMILTON' with user 'Hamilton'
{timestamp} SYSTEM : Start method - complete; 
{timestamp} SYSTEM : Execute method - start; Method file {path}
... user Trace() output as USER lines ...
{timestamp} SYSTEM : Execute method - complete; 
{timestamp} SYSTEM : End method - start; 
{timestamp} SYSTEM : End method - complete; 
{timestamp} SYSTEM : File checksum - written; $$author=...$$
```

### Timestamp Format

```
YYYY-MM-DD HH:MM:SS.mmm
```

Example: `2025-01-15 14:23:07.451`

### Line Types

| Prefix | Meaning |
|--------|---------|
| `SYSTEM :` | Engine system messages (method lifecycle, version info, errors) |
| `USER :` | User-generated messages from `Trace()` and `FormatTrace()` calls |

### USER Trace Lines

Every `Trace()` or `FormatTrace()` call in HSL produces a line:

```
{timestamp} USER : Trace - complete; {message}
```

The message is the exact string passed to `Trace()`, including separator lines like `========================================`. Empty `Trace("")` calls produce:

```
{timestamp} USER : Trace - complete; 
```

### SYSTEM Lifecycle

The SYSTEM lines follow a strict lifecycle:

1. **Analyze method** -- HSL compilation/parsing
2. **Start method** -- Version info, user identity, database config
3. **Execute method** -- Actual method execution (USER lines appear here)
4. **End method** -- Cleanup
5. **File checksum** -- Integrity signature (HxRun.exe only)

### VS Code Debugger Additions

The VS Code HSL Debugger adds one extra SYSTEM progress line not present in Hamilton's output:

```
{timestamp} SYSTEM : Start method - progress; Simulation mode: VS Code HSL Debugger
```

This identifies the trace as coming from the VS Code debugger rather than HxRun.exe. The Venus version and Phoenix version lines still report the real installed Hamilton versions (read from the Windows registry and HxRun.exe file version, respectively).

---

## How PyHamilton Relates

[PyHamilton](https://github.com/dgretton/pyhamilton) is a Python wrapper that drives the real `HxRun.exe` via a COM bridge (`RunHSLExecutor.dll` loaded through pythonnet/CLR). It does **not** interpret HSL -- it sends commands to the running Hamilton interpreter over a localhost HTTP bridge.

PyHamilton's `simulating=True` mode is purely a no-op passthrough: it logs commands as JSON dicts and returns immediately without launching HxRun.exe. It does not simulate device behavior or execute HSL code.

The VS Code HSL Debugger takes a fundamentally different approach: it interprets HSL directly in Python, providing offline execution without any Hamilton runtime dependency.

---

## Version Detection

The VS Code HSL Debugger reads version information from the local Hamilton installation:

| Value | Source |
|-------|--------|
| Venus software version | Registry: `HKLM\SOFTWARE\WOW6432Node\Hamilton\Venus` key `Version` |
| Phoenix software version | File version of `{Hamilton}\Bin\HxRun.exe` |

If Hamilton is not installed, the Venus version line shows `VS Code HSL Debugger v0.1 (Simulation)` and the Phoenix version line is omitted.
