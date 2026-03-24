# Hamilton HSL Block Marker Specification & SDK

## Table of Contents

1. [Overview](#overview)
2. [What Are Block Markers?](#what-are-block-markers)
3. [File Ecosystem](#file-ecosystem)
4. [Block Marker Syntax](#block-marker-syntax)
5. [Step Block Markers](#step-block-markers)
6. [Structural Block Markers](#structural-block-markers)
7. [Instance GUID Format](#instance-guid-format)
8. [CLSID Registry](#clsid-registry)
9. [Triple-Brace vs Double-Brace](#triple-brace-vs-double-brace)
10. [Row Numbering Algorithm](#row-numbering-algorithm)
11. [Method File Structure (`.hsl`)](#method-file-structure-hsl)
12. [Companion `.med` File Format](#companion-med-file-format)
13. [CRC-32 Checksum](#crc-32-checksum)
14. [ActivityData Binary Blob](#activitydata-binary-blob)
15. [Multi-Block Steps](#multi-block-steps)
16. [On-Save Auto-Correction](#on-save-auto-correction)
17. [Safety Guards — Library Protection](#safety-guards--library-protection)
18. [Algorithm Summary](#algorithm-summary)
19. [Test Suite](#test-suite)

---

## Overview

Hamilton's Venus/STAR Lab Automation platform uses a custom scripting language called **HSL** (Hamilton Scripting Language). The Hamilton **Method Editor** GUI stores method logic in `.hsl` files, but embeds hidden metadata as structured comments called **block markers**. These markers bridge the text-based `.hsl` file and the binary `.med` file that the GUI needs to render the method as a visual flowchart.

This document is the result of a complete reverse-engineering effort of the block marker format, the `.med` binary/text format, the CRC-32 checksum algorithm, and the GUID/CLSID conventions used throughout Hamilton's ecosystem.

---

## What Are Block Markers?

Block markers are **specially formatted HSL comments** embedded in `.hsl` method files. They serve as metadata anchors that:

1. **Map each GUI "compound step" to its generated code** — every drag-and-drop step in the Method Editor produces an opening marker, the generated code, and a closing marker.
2. **Provide structural boundaries** — they delineate regions like `main()`, `OnAbort`, library includes, variable declarations, etc.
3. **Link to the `.med` file** — each step marker contains a unique instance GUID that is the key into the companion `.med` file's `DataDef` sections.

**Without valid block markers**, the Hamilton Method Editor cannot open or display a method file correctly.

### Visual Example

```hsl
// {{ 1 1 0 "246fae61_ec0e_4593_bc51c065095a4c0d" "{B31F3543-5D80-11d4-A5EB-0050DA737D89}"
myVar = 42;
// }} ""
```

This represents **row 1**, an **Assignment** step, whose instance GUID is `246fae61_ec0e_4593_bc51c065095a4c0d`.

---

## File Ecosystem

Hamilton methods consist of multiple companion files:

| File | Purpose |
|------|---------|
| `Method.hsl` | Main method code (text, with block markers) |
| `Method.sub` | Submethod definitions (text, with block markers) |
| `Method.med` | Method editor data (binary, via HxCfgFile v3) |
| `Method.smt` | Scheduler method template (binary) |
| `Method.res` | Resource file (device/labware references) |
| `Method.lay` | Deck layout file |

**Key invariant:** Every `.hsl` file with block markers has a companion `.med` or `.smt` file. Library files (e.g., `ArrayTable.hsl`) **never** have block markers.

---

## Block Marker Syntax

There are three distinct marker types:

### 1. Step Opening Marker (Double-Brace)

```
// {{ ROW COL SUBLEVEL "instance_guid" "step_clsid"
```

### 2. Step Opening Marker (Triple-Brace — Scope-Creating)

```
// {{{ ROW COL SUBLEVEL "instance_guid" "step_clsid"
```

### 3. Structural Opening Marker

```
// {{ LEVEL "SectionName" "Qualifier"
// {{{ LEVEL "SectionName" "Qualifier"
```

### 4. Inline Structural Marker

```
/* {{ LEVEL "SectionName" "Qualifier" */ // }} ""
```

### 5. Closing Marker (Universal)

```
// }} ""
```

Every opening marker (except inline) must have a corresponding closing marker.

---

## Step Block Markers

Step block markers wrap the generated HSL code for a single compound step from the Method Editor.

### Format

```
// {{ ROW COL SUBLEVEL "instance_guid" "step_clsid"
<generated HSL code>
// }} ""
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `ROW` | Integer | 1-based sequential position in the method editor's visual list |
| `COL` | Integer | Always `1` for single-process methods; >1 for multi-process |
| `SUBLEVEL` | Integer | Always `0` for top-level steps; used for nested contexts |
| `instance_guid` | String | Unique identifier for this step instance (Hamilton GUID format) |
| `step_clsid` | String | COM Class ID identifying the step type |

### Example — Comment Step

```hsl
// {{ 1 1 0 "a1b2c3d4_e5f6_7890_abcdef1234567890" "{F07B0071-8EFC-11d4-A3BA-002035848439}"
MECC::TraceComment(Translate("This is a comment"));
// }} ""
```

### Example — Assignment Step

```hsl
// {{ 2 1 0 "11111111_2222_3333_44445555666677778" "{B31F3543-5D80-11d4-A5EB-0050DA737D89}"
myVar = 42;
// }} ""
```

---

## Structural Block Markers

Structural markers delineate framework regions of the method. They use the same brace syntax but have a different field layout (no GUID/CLSID, instead a section name and qualifier).

### Format

```
// {{ LEVEL "SectionName" "Qualifier"
<framework code>
// }} ""
```

### Known Structural Sections

| Level | SectionName | Qualifier | Purpose |
|-------|------------|-----------|---------|
| 2 | `LibraryInsertLine` | `""` | Library `#include` insertion point (inline) |
| 2 | `VariableInsertLine` | `""` | Variable declaration insertion point (inline) |
| 2 | `TemplateIncludeBlock` | `""` | Template include section (`HSLMETEDLib.hs_`, etc.) |
| 2 | `LocalSubmethodInclude` | `""` | `.sub` file include (`{{{` triple-brace) |
| 2 | `ProcessInsertLine` | `""` | Process declaration insertion point (inline) |
| 2 | `AutoInitBlock` | `""` | Auto-generated initialization code |
| 2 | `AutoExitBlock` | `""` | Auto-generated cleanup code |
| 5 | `main` | `"Begin"` | Start of `main()` (`{{{` triple-brace) |
| 5 | `main` | `"InitLocals"` | Local variable initialization in main |
| 5 | `main` | `"End"` | End of `main()` (`{{{` triple-brace) |
| 5 | `<SubName>` | `"Begin"` | Start of submethod body |
| 5 | `<SubName>` | `"InitLocals"` | Local vars in submethod |
| 5 | `<SubName>` | `"End"` | End of submethod body |
| 2 | `SubmethodForwardDeclaration` | `""` | Forward declarations in `.sub` (`{{{` triple-brace) |
| 2 | `SubmethodInsertLine` | `""` | Submethod insertion point (inline) |

### Level Values

- **Level 2** — Framework/infrastructure markers (includes, variables, auto blocks)
- **Level 5** — Function/method boundary markers (main, submethods)

---

## Instance GUID Format

Hamilton uses a modified UUID format with underscores instead of dashes, and the last two standard UUID segments merged:

### Standard UUID

```
550e8400-e29b-41d4-a716-446655440000
  8chars  4ch   4ch   4ch   12chars
```

### Hamilton GUID

```
550e8400_e29b_41d4_a716446655440000
  8chars  4ch   4ch      16chars
```

**Pattern:** `xxxxxxxx_xxxx_xxxx_xxxxxxxxxxxxxxxx` (8_4_4_16)

### Conversion Rules

- Standard → Hamilton: Replace dashes with underscores, merge last two segments
- Hamilton → Standard: Split 16-char tail at position 4, insert dash, replace underscores with dashes

### Generation

Instance GUIDs are generated using UUID v4 (cryptographically random), then converted to Hamilton format. Each step instance in a method gets a unique GUID.

---

## CLSID Registry

Every compound step type has a unique COM Class ID (CLSID). These are registered in the Windows registry and identify which compound command DLL handles the step.

### General Steps

| Step Type | CLSID |
|-----------|-------|
| Comment | `{F07B0071-8EFC-11d4-A3BA-002035848439}` |
| Assignment | `{B31F3543-5D80-11d4-A5EB-0050DA737D89}` |
| Mathematical Expression | `{B31F3544-5D80-11d4-A5EB-0050DA737D89}` |
| If/Then/Else | `{B31F3531-5D80-11d4-A5EB-0050DA737D89}` |
| Loop (For/While) | `{B31F3532-5D80-11d4-A5EB-0050DA737D89}` |
| Break | `{B31F3533-5D80-11d4-A5EB-0050DA737D89}` |
| Return | `{9EC997CD-FD3B-4280-811B-49E99DCF062C}` |
| Abort | `{930D6C31-8EFB-11d4-A3BA-002035848439}` |
| Shell | `{B31F3545-5D80-11d4-A5EB-0050DA737D89}` |

### File Operations

| Step Type | CLSID |
|-----------|-------|
| File Open | `{B31F3534-5D80-11d4-A5EB-0050DA737D89}` |
| File Find | `{B31F3535-5D80-11d4-A5EB-0050DA737D89}` |
| File Read | `{B31F3536-5D80-11d4-A5EB-0050DA737D89}` |
| File Write | `{B31F3537-5D80-11d4-A5EB-0050DA737D89}` |
| File Close | `{B31F3538-5D80-11d4-A5EB-0050DA737D89}` |

### Dialog Steps

| Step Type | CLSID |
|-----------|-------|
| User Input | `{B31F3539-5D80-11d4-A5EB-0050DA737D89}` |
| User Output | `{21E07B31-8D2E-11d4-A3B8-002035848439}` |

### Sequence Steps

| Step Type | CLSID |
|-----------|-------|
| Set Current Sequence Position | `{B31F353A-5D80-11d4-A5EB-0050DA737D89}` |
| Get Current Sequence Position | `{B31F353B-5D80-11d4-A5EB-0050DA737D89}` |
| Set Total Sequence Count | `{B31F353C-5D80-11d4-A5EB-0050DA737D89}` |
| Get Total Sequence Count | `{B31F353D-5D80-11d4-A5EB-0050DA737D89}` |
| Align Sequences | `{EBC6FD39-B416-4461-BD0E-312FBC5AEF1F}` |

### Timer Steps

| Step Type | CLSID |
|-----------|-------|
| Start Timer | `{B31F353E-5D80-11d4-A5EB-0050DA737D89}` |
| Wait Timer | `{B31F353F-5D80-11d4-A5EB-0050DA737D89}` |
| Read Elapsed Time | `{B31F3540-5D80-11d4-A5EB-0050DA737D89}` |
| Reset Timer | `{B31F3541-5D80-11d4-A5EB-0050DA737D89}` |
| Stop Timer | `{83FFBD43-B4F2-4ECB-BE0A-1A183AC5063D}` |

### Event Steps

| Step Type | CLSID |
|-----------|-------|
| Wait for Event | `{D97BA841-8303-11d4-A3AC-002035848439}` |
| Set Event | `{90ADC087-865A-4b6c-A658-A0F3AE1E29C4}` |

### Function Call Steps

| Step Type | CLSID |
|-----------|-------|
| Library Function | `{B31F3542-5D80-11d4-A5EB-0050DA737D89}` |
| Single Library Function (Smart Step) | `{C1F3C015-47B3-4514-9407-AC2E65043419}` |
| Submethod Call | `{7C4EF7A7-39BE-406a-897F-71F3A35B4093}` |

### COM Port Steps

| Step Type | CLSID |
|-----------|-------|
| COM Port Open | `{7AC8762F-512C-4f2c-8D1F-A86A73A6FA99}` |
| COM Port Read | `{6B1F17F6-3E69-4bbd-A8F2-3214BFB930AA}` |
| COM Port Write | `{6193FE29-76EE-483b-AB12-EDDF6CB95FDD}` |
| COM Port Close | `{EB07D635-0C14-4880-8F99-4301CB1D4E3B}` |

### Array Steps

| Step Type | CLSID |
|-----------|-------|
| Array Declare/SetSize | `{4900C1F7-0FB7-4033-8253-760BDB9354DC}` |
| Array SetAt/AddAsLast | `{F17B7626-27CB-47f1-8477-8C4158339A6D}` |
| Array GetAt | `{67A8F1C9-6546-41e9-AD2F-3C54F7818853}` |
| Array GetSize | `{72EACF88-8D49-43e3-92C8-2F90E81E3260}` |
| Array Copy | `{DB5A2B39-67F2-4a78-A78F-DAF3FB056366}` |

### Error Handling, Threading, Scheduling

| Step Type | CLSID |
|-----------|-------|
| User Error Handling | `{3293659E-F71E-472f-AFB4-6A674E32B114}` |
| Thread Begin | `{1A4D922E-531A-405b-BF19-FFD9AF850726}` |
| Thread WaitFor | `{7DA7AD24-F79A-43aa-A47C-A7F0B82CCA71}` |
| Scheduler Activity | `{4FB3C56D-3EF5-4317-8A5B-7CDFAC1CAC8F}` |
| Custom Dialog | `{998A7CCC-4374-484D-A6ED-E8A4F0EB71BA}` |
| Group Separator | `{586C3429-F931-405f-9938-928E22C90BFA}` |

### Device-Specific CLSIDs (ML_STAR)

Device-specific steps use a `DEVICE_NAME:` prefix:

| Step Type | CLSID |
|-----------|-------|
| Initialize | `ML_STAR:{1C0C0CB0-7C87-11D3-AD83-0004ACB1DCB2}` |
| Tip Pick Up | `ML_STAR:{541143FA-7FA2-11D3-AD85-0004ACB1DCB2}` |
| Aspirate | `ML_STAR:{541143F5-7FA2-11D3-AD85-0004ACB1DCB2}` |
| Dispense | `ML_STAR:{541143F8-7FA2-11D3-AD85-0004ACB1DCB2}` |
| Tip Eject | `ML_STAR:{541143FC-7FA2-11D3-AD85-0004ACB1DCB2}` |
| Move Auto Load | `ML_STAR:{EA251BFB-66DE-48D1-83E5-6884B4DD8D11}` |
| Get Last Liquid Level | `ML_STAR:{9FB6DFE0-4132-4d09-B502-98C722734D4C}` |

---

## Triple-Brace vs Double-Brace

Most steps use double-brace `{{` markers. Three specific step types use **triple-brace** `{{{` markers because they are **scope-creating** — they reference external code (submethods or library functions):

| CLSID | Step Type | Marker |
|-------|-----------|--------|
| `{C1F3C015-47B3-4514-9407-AC2E65043419}` | Single Library Function (Smart Step) | `{{{` |
| `{7C4EF7A7-39BE-406a-897F-71F3A35B4093}` | Submethod Call | `{{{` |
| `{9EC997CD-FD3B-4280-811B-49E99DCF062C}` | Return | `{{{` |

All other step CLSIDs use `{{`.

### Structural Markers That Use Triple-Brace

| Section | Uses `{{{` |
|---------|-----------|
| `LocalSubmethodInclude` | Yes |
| `main "Begin"` | Yes |
| `main "End"` | Yes |
| `<SubName> "Begin"` | Yes |
| `<SubName> "End"` | Yes |
| `SubmethodForwardDeclaration` | Yes |

---

## Row Numbering Algorithm

Step block markers have a `ROW` field that represents the visual position in the Method Editor's step list.

### Rules

1. **Rows are 1-based** — the first step in the method is row 1
2. **Rows are sequential** — each step opening marker increments the row counter by 1
3. **Multi-block steps consume multiple rows** — a Loop step uses row N for the opening, then rows N+1..N+k for children, then row N+k+1 for the closing `}}`
4. **Column is always 1** for single-process methods
5. **Sublevel is always 0** for top-level steps (non-nested)

### Algorithm (Pseudocode)

```
counter = 1
for each step_opening_marker in file (top to bottom):
    marker.row = counter
    counter += 1
```

### Renumbering

When editing a method (inserting/deleting steps), rows must be renumbered sequentially. The renumbering regex:

```python
import re
counter = 0
def renumber(match):
    global counter
    counter += 1
    return f"{match.group(1)}{counter}{match.group(2)}"

result = re.sub(
    r'^(//\s*\{\{\{?\s+)\d+(\s+\d+\s+\d+\s+"[^"]+"\s+"[^"]+")',
    renumber,
    content,
    flags=re.MULTILINE
)
```

---

## Method File Structure (`.hsl`)

A complete method `.hsl` file follows this exact structure:

```hsl
 namespace _Method { #include "SomeLibrary.hsl" }     ← Library includes (0+)
#include "Method.res"                                   ← Resource include (optional)
/* {{ 2 "LibraryInsertLine" "" */ // }} ""              ← Inline structural
variable myVar;                                         ← Variable declarations
timer timer1;
global device ML_STAR ("...", "ML_STAR", hslTrue);     ← Device declarations  
/* {{ 2 "VariableInsertLine" "" */ // }} ""             ← Inline structural
// {{ 2 "TemplateIncludeBlock" ""                      ← Template includes
 namespace _Method { #include "HSLMETEDLib.hs_" }
 namespace _Method { #include "HSLMECCLib.hs_" }
// }} ""
// {{{ 2 "LocalSubmethodInclude" ""                    ← .sub include
 namespace _Method {  #include __filename__ ".sub"  }
// }} ""
/* {{ 2 "ProcessInsertLine" "" */ // }} ""             ← Inline structural
// {{{ 5 "main" "Begin"                                ← main() begin
namespace _Method { method main(  ) void {
// }} ""
// {{ 5 "main" "InitLocals"                           ← Local variable init
// }} ""
// {{ 2 "AutoInitBlock" ""                             ← Auto-init code
::RegisterAbortHandler( "OnAbort");
// }} ""
// {{ 1 1 0 "guid1" "{CLSID}"                        ← Step 1
<generated code>
// }} ""
// {{ 2 1 0 "guid2" "{CLSID}"                        ← Step 2
<generated code>
// }} ""
... (more steps)
// {{ 2 "AutoExitBlock" ""                             ← Auto-exit code
// }} ""
// {{{ 5 "main" "End"                                  ← main() end
} }
// }} ""
// $$author=admin$$valid=0$$time=2026-02-28 12:00$$checksum=XXXXXXXX$$length=NNN$$
```

---

## Companion `.med` File Format

The `.med` file uses Hamilton's **HxCfgFile v3** format. It can be converted between binary and text using:

```
HxCfgFilConverter.exe /t file.med    ← binary → text (in-place)
HxCfgFilConverter.exe /b file.med    ← text → binary (in-place)
```

**Location:** `C:\Program Files (x86)\Hamilton\Bin\HxCfgFilConverter.exe`

### Text Format Structure

```
HxCfgFile,3;

ConfigIsValid,Y;

DataDef,ActivityData,1,ActivityData,
{
ActivityDocument, "<base64_blob>"
};

DataDef,HxPars,3,<instance_guid>,
[
"3ParsCommandVersion"
"1"
"(BlockData"
"(1"
"1-533921780"         ← Display text
"<display_text>"
"1-533921781"         ← Step type name
"<type_name>"
"1-533921782"         ← Icon filename
"<icon.bmp>"
"1-533921779"         ← HSL code
"<escaped_code>"
")"
")"
"1Timestamp"
"<YYYY-MM-DD HH:MM:SS>"
")"
];

DataDef,HxPars,3,HxMetEdData,
[
"1Version"
"6.2.2.4006"
... (editor settings, components, devices)
];

DataDef,HxPars,3,HxMetEd_MainDefinition,
[
... (main function definition)
];

DataDef,HxPars,3,HxMetEd_Outlining,
[
")"
];

DataDef,HxPars,3,HxMetEd_Submethods,
[
... (submethod definitions and parameters)
];

* $$author=admin$$valid=0$$time=...$$checksum=XXXXXXXX$$length=NNN$$
```

### Field IDs in Step Data

| Field ID | Purpose |
|----------|---------|
| `-533921779` | HSL source code for the step block |
| `-533921780` | Display text shown in Method Editor GUI |
| `-533921781` | Step type name (e.g., "Comment", "Assignment") |
| `-533921782` | Icon bitmap filename |

### Field Type Prefixes

In the `.med` text format, field values are prefixed with a type indicator:

| Prefix | Type |
|--------|------|
| `1` | String |
| `3` | Integer |
| `6` | Float/Double |
| `(` | Nested section start |
| `)` | Nested section end |

### Step Section Sorting

Step `DataDef` sections (keyed by instance GUID) are **sorted alphabetically by GUID** in the `.med` file.

### HxMetEdData Section

Contains editor metadata:

| Field | Description |
|-------|-------------|
| `Version` | Method Editor version (e.g., `6.2.2.4006`) |
| `-533725180` | Format version (`1`) |
| `-533725181` | Feature flags (`1045`) |
| `-533725182` | Component enable flags (nested) |
| `-533725183` | Device registry (nested) |

### Component Flags

```
SchedCompCmd     ← Scheduler compound command
CustomDialogCompCmd ← Custom dialog compound command
MultiPipCompCmd  ← Multi-pipetting compound command
GRUCompCmd       ← GRU (Guided Recovery Unit) compound command
```

### HxMetEd_Submethods Section

Submethod parameters use these field IDs:

| Field | Description |
|-------|-------------|
| `-533725161` | Submethod name |
| `-533725163` | Parameter description |
| `-533725164` | Parameter default value |
| `-533725165` | Direction (1=by-value, 2=by-reference) |
| `-533725166` | Type (1=int, 2=float, 3=string, 4=sequence, 5=device, etc.) |
| `-533725167` | Parameter constraint |
| `-533725168` | Parameter name |
| `-533725170` | Submethod description |
| `-533725171` | Submethod flags |
| `-533725172` | Is built-in (1=yes, 0=no) |
| `-533725173` | Parameter version |

---

## CRC-32 Checksum

Both `.hsl` and `.med` files end with a checksum footer line.

### Format

**HSL files:**
```
// $$author=NAME$$valid=N$$time=YYYY-MM-DD HH:MM$$checksum=XXXXXXXX$$length=NNN$$
```

**MED files:**
```
* $$author=NAME$$valid=N$$time=YYYY-MM-DD HH:MM$$checksum=XXXXXXXX$$length=NNN$$
```

### Algorithm

- **Polynomial:** `0xEDB88320` (standard CRC-32, reflected/LSB-first)
- **Initial value:** `0xFFFFFFFF`
- **Final XOR:** `0xFFFFFFFF`
- **Encoding:** `latin1` (ISO 8859-1) — **critical**: using UTF-8 produces wrong results for files with non-ASCII bytes (e.g., `0xa8` in some Hamilton files)

### Input Data

The CRC-32 is computed over:
```
<all file content before the checksum line> + <checksum line prefix up to "checksum=">
```

Where the checksum line prefix is:
```
// $$author=admin$$valid=0$$time=2026-02-28 12:00$$checksum=
```

### Length Field

The `length=NNN` field is the total character count of the complete checksum line including the trailing `\r\n`:
```
length = len(prefix) + 8 (checksum hex) + len("$$length=") + 3 (length digits) + 2 ($$) + 2 (\r\n)
```

### Python Implementation

```python
def crc32_hamilton(data: bytes) -> str:
    """CRC-32 matching Hamilton's algorithm."""
    crc = 0xFFFFFFFF
    for byte in data:
        crc ^= byte
        for _ in range(8):
            if crc & 1:
                crc = (crc >> 1) ^ 0xEDB88320
            else:
                crc >>= 1
    return format(crc ^ 0xFFFFFFFF, '08x')
```

### Validation

The Hamilton COM object `Hamilton.HxSecurityCom` provides methods:
- `SetFileValidation(path, mode, comment_prefix)` — computes and writes checksum
- `ClearCRC()` — resets internal CRC state
- `BuildCheckSum(byte, length)` — feeds bytes to CRC
- `GetCRC()` — retrieves computed CRC

Our implementation was validated against 244+ Hamilton-shipped files.

---

## ActivityData Binary Blob

The `ActivityData` section in `.med` files contains an MFC `CArchive`-serialized Stingray Objective Diagram—a visual Start→End flowchart.

### Key Facts

- The blob is **base64-encoded** in the `.med` text format
- It encodes visual elements: Start node, End node, connecting arrow, page/printer settings
- **The blob is identical between empty and complex methods** — it always shows a simple Start→End flowchart
- It can therefore be stored as a **fixed template** (~7.7 KB decoded, ~10.3 KB base64)
- Decoding it requires understanding MFC CArchive serialization, which is non-trivial

### Template Usage

The VS Code extension ships `activityDataTemplate.b64` containing a pre-extracted ActivityData blob from a minimal Method1.med.

---

## Multi-Block Steps

Some step types generate **multiple blocks** with the same instance GUID:

### Loop Step (For/While)

A loop generates **2 blocks**:

```hsl
// {{ 1 1 0 "guid1" "{B31F3532-5D80-11d4-A5EB-0050DA737D89}"
{
for(loopCounter = 0; loopCounter < 10;)
{
loopCounter = loopCounter + 1;
// }} ""
    ... (child steps here, rows 2, 3, ...)
// {{ N 1 0 "guid1" "{B31F3532-5D80-11d4-A5EB-0050DA737D89}"
}
}
// }} ""
```

Block 1 = Loop opening, Block 2 = Loop closing. Both share the same GUID.

### If/Then/Else Step

An if/else generates **3 blocks**:

```hsl
// {{ 1 1 0 "guid2" "{B31F3531-5D80-11d4-A5EB-0050DA737D89}"
if (condition)  {
// }} ""
    ... (then-block steps)
// {{ N 1 0 "guid2" "{B31F3531-5D80-11d4-A5EB-0050DA737D89}"
}  else  {
// }} ""
    ... (else-block steps)
// {{ M 1 0 "guid2" "{B31F3531-5D80-11d4-A5EB-0050DA737D89}"
}
// }} ""
```

Block 1 = If condition, Block 2 = Else, Block 3 = End If. All share the same GUID.

### `.med` BlockData for Multi-Block Steps

In the `.med` file, the `BlockData` section contains numbered sub-sections:

```
"(BlockData"
"(1"                    ← Block 1 (opening)
"1-533921779"
"<code for block 1>"
")"
"(2"                    ← Block 2 (closing or else)
"1-533921779"
"<code for block 2>"
")"
")"
```

---

## On-Save Auto-Correction

The VS Code extension automatically corrects block markers when a `.hsl` file is saved.

### Behavior

1. **On every save** of a `.hsl` file:
   - Block marker rows are renumbered sequentially (1, 2, 3, ...)
   - If the content changed, the file is written back to disk
   - The companion `.med` file is re-synced from the corrected `.hsl`
   - The CRC-32 checksum is updated via the Hamilton COM object

2. **This only happens for method files** — never for library files.

### Sequencing

```
Save Event
  ├─ correctBlockMarkersOnSave()     ← renumber + .med sync
  │    ├─ Guard 1: Is .hsl file?     ← skip .sub, .hs_, etc.
  │    ├─ Guard 2: Has step markers? ← skip library files
  │    ├─ Guard 3: Has .med/.smt?    ← skip orphaned files
  │    ├─ renumberBlockMarkers()     ← fix row numbers
  │    └─ syncMedFromHsl()           ← update .med
  └─ SetFileValidation()            ← CRC-32 checksum update
```

---

## Safety Guards — Library Protection

**Critical invariant:** Library files (e.g., `ArrayTable.hsl`, `HSLStrLib.hsl`) must NEVER receive block markers.

### Three-Layer Guard

1. **File extension check:** Only `.hsl` files are processed (not `.sub`, `.hs_`, etc.)
2. **Content check:** The file must already contain step block markers (regex: `^//\s*\{\{\{?\s+\d+\s+\d+\s+\d+\s+"[^"]+"\s+"[^"]+"`)
3. **Companion check:** A `.med` or `.smt` file must exist with the same base name

### Verification

An audit of all 244+ `.hsl` files in the Hamilton installation confirmed:
- **Every file with block markers** has a companion `.med` file
- **No library file** has block markers
- The guards are both necessary and sufficient

---

## Algorithm Summary

### Generating Block Markers for a New Method

1. Build the structural scaffold (includes, variable declarations, `main()`)
2. For each step:
   a. Generate a unique instance GUID (`crypto.randomUUID()` → Hamilton format)
   b. Resolve the step's CLSID from the step type registry
   c. Determine if triple-brace (`{{{`) is needed (check `TRIPLE_BRACE_CLSIDS` set)
   d. Emit opening marker: `// {{ ROW COL SUBLEVEL "guid" "clsid"`
   e. Emit the generated HSL code
   f. Emit closing marker: `// }} ""`
   g. Increment row counter
   h. For multi-block steps (Loop, If/Else), emit child steps, then emit closing blocks with the same GUID
3. Finalize with checksum line

### Correcting Existing Block Markers on Save

1. Read file content
2. Check guards (is .hsl? has markers? has .med?)
3. Renumber all step opening markers sequentially using regex replace
4. Write corrected content if changed
5. Rebuild `.med` from corrected `.hsl`

### Syncing .med from .hsl

1. Parse all block markers from `.hsl`
2. Group step markers by instance GUID (handle multi-block)
3. Extract submethod info from `.sub` file
4. Extract device declarations
5. Build `.med` text format with all sections
6. Convert to binary using `HxCfgFilConverter.exe /b`

---

## Test Suite

This SDK includes two test programs:

### 1. `block_marker_generator.py` — Block Marker Generator Demo

A standalone Python implementation of the block marker generation algorithm. Demonstrates:
- GUID generation in Hamilton format
- CLSID lookup
- Step marker generation
- Structural marker generation
- Row numbering
- Complete method scaffold generation
- CRC-32 checksum computation

### 2. `verify_block_markers.py` — Verification Against Known-Good Files

A read-only test that:
- Reads existing Hamilton method files (does NOT modify them)
- Parses their block markers
- Re-generates what the algorithm would produce
- Compares the generated markers against the originals
- Reports matches and mismatches

This validates the algorithm's correctness against real Hamilton-produced method files.

---

## References

- **Hamilton Venus Software** — proprietary lab automation platform
- **HxCfgFilConverter.exe** — `C:\Program Files (x86)\Hamilton\Bin\HxCfgFilConverter.exe`
- **Hamilton.HxSecurityCom** — COM object for checksum operations (32-bit only)
- **VS Code Extension source** — `src/blockMarkers.ts`, `src/medGenerator.ts`
- **MFC CArchive** — Microsoft Foundation Classes serialization format (ActivityData)
