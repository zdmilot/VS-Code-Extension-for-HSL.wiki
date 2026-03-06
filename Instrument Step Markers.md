# Instrument Step Markers

This page documents Hamilton's **Instrument Step Marker** system — the mechanism that links device step calls in HSL source code to their full parameterization stored in binary `.stp` files. It covers the binary format specification, complete CLSID registry, all decoded field IDs, the reverse-engineering methodology, and the TypeScript implementation.

---

## Table of Contents

- [Overview](#overview)
- [What Are Instrument Step Markers?](#what-are-instrument-step-markers)
- [Why This Matters](#why-this-matters)
- [Key Concepts](#key-concepts)
- [Binary Format Specification](#binary-format-specification)
- [CLSID Registry](#clsid-registry)
- [Field ID Mapping](#field-id-mapping)
- [Decoding Methodology](#decoding-methodology)
- [TypeScript Implementation](#typescript-implementation)
- [Validation Checks](#validation-checks)

---

## Overview

When the Hamilton Method Editor generates HSL code for a device step (Aspirate, Dispense, Tip Pick-Up, etc.), it produces a line like:

```hsl
arrRetValues = ML_STAR._827392A0_B7E8_4472_9ED3_B45B71B5D27A("89a59053_b35c_4f52_8b2411eb1cf98914"); // Head96Aspirate
```

This line contains:

| Component | Value | Purpose |
|---|---|---|
| **Device variable** | `ML_STAR` | The instrument device object |
| **CLSID** | `827392A0_B7E8_4472_9ED3_B45B71B5D27A` | Identifies the step **type** (Head96Aspirate) |
| **Instance GUID** | `89a59053_b35c_4f52_8b2411eb1cf98914` | Unique key into the `.stp` file for this step's **parameters** |

The HSL code itself contains **none** of the pipetting parameters (volume, liquid class, LLD settings, mix cycles, etc.). All parameters are stored in the companion `.stp` binary file, keyed by the instance GUID.

---

## What Are Instrument Step Markers?

When you create a pipetting step (Aspirate, Dispense, Tip Pick-Up, etc.) in Hamilton's Method Editor, two things happen:

1. **A line of HSL code is generated** containing a device call with a COM class identifier (CLSID) and a unique instance GUID.
2. **A parameter record is written** into the companion `.stp` binary file, keyed by that same instance GUID.

This is what we call the **Instrument Step Marker** system.

---

## Why This Matters

- **The HSL code alone is incomplete.** Without the `.stp` file, you cannot know what volume is being aspirated, what liquid class is used, or any other device-step setting.
- **The `.stp` file alone is incomplete.** Without the HSL code, you cannot know in what order steps execute or what control flow surrounds them.
- **Together, they form the full picture** of a Hamilton method's device interactions.

Understanding this linkage is critical for:
- Code review and validation of pipetting protocols
- Automated method analysis and documentation generation
- Building IDE tooling (hover tooltips, diagnostics) that surfaces hidden parameters
- Migrating or debugging methods outside the Hamilton Method Editor

---

## Key Concepts

### The Three-Part Linkage

```
HSL Code (.hsl)          .stp Binary File           Method Editor GUI
┌──────────────────┐     ┌──────────────────────┐   ┌──────────────────┐
│ ML_STAR._<CLSID> │────>│ Section keyed by GUID │──>│ Step parameters  │
│   ("instanceGUID")│     │ - Volume: 150 µL     │   │ shown in the     │
│                  │     │ - Liquid Class: ...   │   │ step dialog      │
│                  │     │ - LLD Mode: 5         │   │                  │
│                  │     │ - Mix: 150 × 4        │   │                  │
└──────────────────┘     └──────────────────────┘   └──────────────────┘
     CLSID identifies           Parameters                Visual editor
     the step TYPE              by instance                representation
```

### CLSID (COM Class Identifier)

The CLSID embedded in the HSL function call identifies the **type** of device step. For example:
- `827392A0_B7E8_4472_9ED3_B45B71B5D27A` → CO-RE 96 Head Aspirate
- `541143F5_7FA2_11D3_AD85_0004ACB1DCB2` → Single-Channel Aspirate

### Instance GUID

The string argument to the device call is a unique identifier for that **specific step instance**. This GUID is the lookup key into the `.stp` file's HxPars sections.

### Token Pairs

Inside the `.stp` file, each step's parameters are stored as an ordered list of token strings. Tokens come in key-value pairs where:
- The key is a prefixed string like `1StepName`, `3TipType`, or `5-534183924`
- The prefix digit indicates the value type: `1` = string, `3` = integer, `5` = float
- Negative numeric field IDs (e.g., `-534183924`) encode device-specific parameters like volume, LLD mode, and submerge depth

---

## Binary Format Specification

This section describes the byte-level binary format of Hamilton `.stp` files — `HxCfgFile v3` containers that store device step parameters for liquid-handling methods.

### File Identity

| Property | Value |
|----------|-------|
| **Format name** | HxCfgFile v3 |
| **Used for** | `.stp`, `.med`, `.lay` files |
| **Byte order** | Little-endian |
| **String encoding** | Latin-1 (ISO 8859-1) |
| **Default form** | Binary (text form exists for debugging) |

The same HxCfgFile v3 container format is shared across `.stp`, `.med`, and `.lay` files. The difference is the semantic content inside. This section focuses on the `.stp` usage.

### Top-Level Structure

```
┌─────────────────────────────────────────┐
│ u16   Version (always 3)                │
│ u16   Section type                      │
│ u32   Named section count (N)           │
├─────────────────────────────────────────┤
│ Named Section 0                         │
│ Named Section 1                         │
│ ...                                     │
│ Named Section N-1                       │
├─────────────────────────────────────────┤
│ u8    HxPars section count (H)          │
│ u8[3] Padding (zero bytes)              │
├─────────────────────────────────────────┤
│ HxPars Section 0                        │
│ HxPars Section 1                        │
│ ...                                     │
│ HxPars Section H-1                      │
├─────────────────────────────────────────┤
│ Footer (checksum)                       │
└─────────────────────────────────────────┘
```

### String Primitives

Two string encoding formats are used throughout the binary file:

#### Short String

Used for section names and field keys. The length is constrained to fit in a single byte.

```
┌──────────┬──────────────────┐
│ u8 len   │ bytes[len]       │
│ (0–255)  │ (Latin-1 text)   │
└──────────┴──────────────────┘
```

#### Variable-Length String (VarString)

Used for field values and HxPars tokens. Supports both short (≤254 byte) and long (≥255 byte) payloads.

```
Short form (marker ≠ 0xFF):
┌──────────┬──────────────────┐
│ u8 len   │ bytes[len]       │
│ (0–254)  │ (Latin-1 text)   │
└──────────┴──────────────────┘

Long form (marker = 0xFF):
┌──────────┬────────────┬──────────────────┐
│ u8 0xFF  │ u16 len    │ bytes[len]       │
│          │ (LE)       │ (Latin-1 text)   │
└──────────┴────────────┴──────────────────┘
```

When the first byte is `0xFF`, the next two bytes are a little-endian u16 giving the actual string length. This allows strings up to 65,535 bytes.

### Named Sections

Named sections appear first in the file and hold simple key-value metadata. In `.stp` files, there is typically one named section with key `"Method"` containing a single property `"ReadOnly"` = `"0"`.

#### Named Section Layout

```
┌──────────────────────┬──────────────────┬──────────────────┐
│ ShortString name     │ u16 field_type   │ u32 field_count  │
├──────────────────────┴──────────────────┴──────────────────┤
│ Field 0: ShortString key, VarString value                  │
│ Field 1: ShortString key, VarString value                  │
│ ...                                                        │
│ Field F-1: ShortString key, VarString value                │
└────────────────────────────────────────────────────────────┘
```

In a typical `.stp` file:
```
Name: "Method"
FieldType: 1
FieldCount: 1
  Key: "Properties"  →  Value: "ReadOnly"
  Key: "ReadOnly"    →  Value: "0"
```

### HxPars Sections

This is where the actual step parameters live. Each HxPars section corresponds to either a device step instance (keyed by GUID), an audit trail record, or other metadata.

#### HxPars Section Layout

```
┌──────────────────────────────────────────┐
│ ShortString rawName                      │
│   (format: "HxPars,<sectionKey>")        │
│   e.g., "HxPars,89a59053_b35c_..."       │
├──────────────────────────────────────────┤
│ u16  version                             │
│ u32  tokenCount (T)                      │
├──────────────────────────────────────────┤
│ VarString token[0]                       │
│ VarString token[1]                       │
│ ...                                      │
│ VarString token[T-1]                     │
└──────────────────────────────────────────┘
```

The `rawName` field typically starts with `"HxPars,"` followed by the section key. The parser strips the `"HxPars,"` prefix to get the section key (e.g., the step instance GUID).

### Token Stream Interpretation

Tokens are an ordered list of strings. They encode a recursive key-value structure with nested groups:

1. **Key-Value Pairs**: Tokens alternate as key, value, key, value:
   ```
   "1StepName"  "Aspirate"  "1SequenceObject"  "ML_STAR.Samples"
   ```

2. **Key Prefix Convention**: The first character of a key indicates the value type:
   - `1` → string value
   - `3` → integer value (stored as string)
   - `5` → float value (stored as string)

3. **Group Open**: A token starting with `(` opens a nested group:
   ```
   "(-534183935"   ← opens the 96-head parameter group
   ```

4. **Group Close**: The token `")"` closes the most recent group.

5. **Nested Structure Example**:
   ```
   "(-534183935"              ← open 96-head group
     "5-534183924"  "150"     ← Aspirate Volume = 150 µL
     "3-534183919"  "5"       ← LLD Mode = 5 (Capacitive)
     "5-534183913"  "2"       ← Submerge Depth = 2 mm
   ")"                        ← close group
   ```

### Special Sections

| Section Key | Purpose |
|-------------|---------|
| `<instance_guid>` | Device step parameters (one per step) |
| `AuditTrailData` | Audit trail metadata |

### Token Organization Within a Step Section

A typical device step section contains tokens in this order:

```
1. Metadata fields:
   - 1CommandStepFileGuid
   - 1StepName
   - 1Timestamp

2. Sequence configuration:
   - 1SequenceObject
   - 1SequenceName
   - 3SequenceCounting

3. Channel configuration:
   - 1ChannelPattern
   - 3TipType

4. Liquid handling settings:
   - 1LiquidName
   - 3LiquidFollowing
   - 3DispenseMode
   - 3SameLiquid

5. Parameter groups (one of):
   a. (-534183935 ...)  — flat group for CO-RE 96 head steps
   b. (-534183936 ...)  — per-channel groups for single-channel steps

6. Error/Recovery policy:
   - (Errors ...)

7. Variables block:
   - (Variables ...)
```

### 96-Head vs. Single-Channel Parameter Groups

#### CO-RE 96 Head Steps

96-head steps use the group marker `(-534183935 ...)`. All parameters are flat key-value pairs inside a single group because the 96-head operates uniformly:

```
"(-534183935"
  "5-534183924"  "150"      ← Volume
  "3-534183914"  "4"        ← Mix Cycles
  "5-534183915"  "150"      ← Mix Volume
  "3-534183919"  "5"        ← LLD Mode
  "5-534183928"  "5"        ← LLD Sensitivity
  "5-534183913"  "2"        ← Submerge Depth
  "5-534183622"  "10"       ← Retract Distance
  "3LiquidFollowing" "1"    ← Liquid Following On
")"
```

#### Single-Channel Steps

Single-channel steps use the group marker `(-534183936 ...)`. Inside, there are **sub-groups**, one per pipetting channel, because each channel can have independent settings:

```
"(-534183936"
  "(3"                       ← channel sub-group for channel 1
    "5-534183924"  "100"     ← Volume for ch1
    "3-534183919"  "1"       ← LLD Mode for ch1
    "3-534183876"  "1"       ← Channel Enable for ch1
  ")"
  "(1"                       ← channel sub-group for channel 2
    "5-534183924"  "100"
    "3-534183919"  "1"
    "3-534183876"  "1"
  ")"
  ...                        ← repeats for all channels
")"
```

### Text Representation

The binary format has a text equivalent produced by the `hxcfgfile_codec.py` tool (in `solutionToBlockMarkers/`). The text form uses this syntax:

```
HxCfgFile,3;
ConfigIsValid,Y;
DataDef,Method,1,Properties, { ReadOnly, "0" }
DataDef,HxPars,3,<guid>, [ "1StepName" "Aspirate" "1SequenceObject" "ML_STAR.Samples" ... ]
DataDef,HxPars,3,AuditTrailData, [ ")" ]
DataDef,SYSTEM,1,default, [ "<checksum>" ]
```

Key points:
- Named sections use `{ ... }` delimiters
- HxPars sections use `[ ... ]` delimiters
- All tokens are quoted strings inside `[ ... ]`
- The text form is roundtrip-safe: binary → text → binary produces identical output

### Footer and Checksum

The file ends with a checksum section. In text form, this appears as:

```
DataDef,SYSTEM,1,default, [ "<crc32_hex>" ]
```

The checksum covers the entire preceding file content and is validated by Hamilton's runtime. The extension's `AddCheckSum` tool (in `dotnet/`) can regenerate these checksums.

---

## CLSID Registry

This section is the complete registry of COM Class Identifiers (CLSIDs) used by Hamilton instrument step markers. Each CLSID identifies a **type** of device step in HSL code.

### How CLSIDs Appear in HSL Code

Device steps are encoded as method calls on a device object (typically `ML_STAR`):

```hsl
arrRetValues = ML_STAR._<CLSID>("stepInstanceGuid"); // StepName
```

The CLSID uses **underscores** in place of the standard GUID hyphens:

| Standard GUID format | HSL underscore format |
|---|---|
| `827392A0-B7E8-4472-9ED3-B45B71B5D27A` | `827392A0_B7E8_4472_9ED3_B45B71B5D27A` |

The CLSID is always preceded by an underscore (`._`) on the device object.

### CLSID Format

CLSIDs follow the standard Windows COM GUID format:

```
XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
└─ 8 ──┘ └ 4┘ └ 4┘ └ 4┘ └─── 12 ───┘
```

- 32 hexadecimal characters in 5 groups separated by hyphens
- Case-insensitive (the extension normalizes to uppercase for lookup)
- In HSL source, hyphens are replaced with underscores

### Complete Step Type Registry

#### Single-Channel Steps (1000µL / 5mL Channels)

| CLSID | Step Type | Description |
|---|---|---|
| `1C0C0CB0-7C87-11D3-AD83-0004ACB1DCB2` | **Initialize** | Initialize the ML_STAR instrument hardware |
| `541143F5-7FA2-11D3-AD85-0004ACB1DCB2` | **Aspirate** | Aspirate liquid with individual channels |
| `541143F8-7FA2-11D3-AD85-0004ACB1DCB2` | **Dispense** | Dispense liquid with individual channels |
| `541143FA-7FA2-11D3-AD85-0004ACB1DCB2` | **TipPickUp** | Pick up disposable tips with individual channels |
| `541143FC-7FA2-11D3-AD85-0004ACB1DCB2` | **TipEject** | Eject disposable tips from individual channels |
| `54114400-7FA2-11D3-AD85-0004ACB1DCB2` | **UnloadCarrier** | Unload a carrier from the autoload rail |
| `54114402-7FA2-11D3-AD85-0004ACB1DCB2` | **LoadCarrier** | Load a carrier onto the autoload rail |
| `EA251BFB-66DE-48D1-83E5-6884B4DD8D11` | **MoveAutoLoad** | Move the autoload mechanism |
| `9FB6DFE0-4132-4D09-B502-98C722734D4C` | **GetLastLiquidLevel** | Retrieve the last detected liquid level (from LLD) |

#### CO-RE 96 Head Steps

| CLSID | Step Type | Description |
|---|---|---|
| `BD0D210B-0816-4C86-A903-D6B2DF73F78B` | **Head96TipPickUp** | Pick up 96 tips simultaneously with the 96-head |
| `827392A0-B7E8-4472-9ED3-B45B71B5D27A` | **Head96Aspirate** | Aspirate with all 96 channels simultaneously |
| `A48573A5-62ED-4951-9EF9-03207EFE34FB` | **Head96Dispense** | Dispense with all 96 channels simultaneously |
| `2880E77A-3D6D-40FE-AF57-1BD1FE13960C` | **Head96TipEject** | Eject 96 tips simultaneously |

#### Easy Aspirate/Dispense Steps (Simplified 96-Head)

| CLSID | Step Type | Description |
|---|---|---|
| `E294A9A7-BEFC-4000-9A4C-926B91B8DE1C` | **EasyHead96Aspirate** | Simplified 96-head aspirate (fewer configurable parameters) |
| `7DE53592-BBE5-4F1D-B657-161F1AAECA3E` | **EasyHead96Dispense** | Simplified 96-head dispense (fewer configurable parameters) |

### CLSID Family Patterns

The CLSIDs reveal grouping patterns in their structure:

#### Early COM Registration (pre-2000)

The single-channel CLSIDs `541143Fx...` and `1C0C0CB0...` share the suffix pattern `7FA2-11D3-AD85-0004ACB1DCB2` (or similar), indicating they were registered as a batch during early Hamilton VENUS development. The sequential nature of the first segment (`F5`, `F8`, `FA`, `FC`, `00`, `02`) confirms they were registered together.

#### Later COM Registration

The 96-head CLSIDs (`827392A0...`, `A48573A5...`, `BD0D210B...`, `2880E77A...`) have fully random GUIDs, indicating they were registered independently at a later date when the CO-RE 96 head was added.

#### Easy Steps

The Easy Aspirate/Dispense CLSIDs (`E294A9A7...`, `7DE53592...`) are similarly random, added when Hamilton introduced the simplified step dialogs.

### Step Type Classification

Steps can be classified by their parameter structure:

| Category | Step Types | Parameter Group Marker |
|---|---|---|
| **Aspirate** | Aspirate, Head96Aspirate, EasyHead96Aspirate | Has aspirate volume field (`-534183924`) |
| **Dispense** | Dispense, Head96Dispense, EasyHead96Dispense | Has dispense volume field (`-534183908`) |
| **Tip Management** | TipPickUp, TipEject, Head96TipPickUp, Head96TipEject | Channel pattern and sequence only |
| **Carrier/Transport** | LoadCarrier, UnloadCarrier, MoveAutoLoad | Minimal parameter set |
| **Query** | GetLastLiquidLevel | Returns data, minimal configuration |
| **System** | Initialize | System-level initialization |

### How to Identify a Step in HSL Code

Given an HSL line like:

```hsl
arrRetValues = ML_STAR._541143F5_7FA2_11D3_AD85_0004ACB1DCB2("a1b2c3d4_e5f6_7890_abcdef1234567890");
```

1. **Extract the CLSID**: `541143F5_7FA2_11D3_AD85_0004ACB1DCB2`
2. **Look up the step type**: `541143F5...` → **Aspirate**
3. **Extract the instance GUID**: `a1b2c3d4_e5f6_7890_abcdef1234567890`
4. **Find the `.stp` file** with the same base name as the `.hsl` file
5. **Locate the HxPars section** keyed by the instance GUID
6. **Read the parameters** from the token stream

The trailing comment `// StepName` is inserted by the Method Editor for readability but is not authoritative — the CLSID is the source of truth for step type identification.

### Regex Pattern for Matching

The VS Code extension uses this regex to identify device step calls in HSL code:

```regex
(\w+)\._([0-9A-Fa-f]{8}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{12})\s*\(\s*"([0-9a-f_]+)"\s*\)
```

Capture groups:
1. Device variable name (e.g., `ML_STAR`)
2. CLSID in underscore format
3. Step instance GUID

---

## Field ID Mapping

This section provides the complete mapping of numeric field IDs found in `.stp` binary files to their human-readable parameter names, data types, and physical units.

### Field ID Encoding

Inside an `.stp` token stream, device-specific parameters are encoded using **negative integer field IDs** rather than human-readable names. A token key like `5-534183924` encodes two pieces of information:

| Component | Example | Meaning |
|---|---|---|
| **Type prefix** | `5` | Value type: `1` = string, `3` = integer, `5` = float |
| **Field ID** | `-534183924` | Parameter identifier (always negative) |

So the token pair `"5-534183924" "150"` means:
- Field ID: `-534183924`
- Type: float (prefix `5`)
- Value: `150`
- Meaning: **Aspirate Volume = 150 µL**

### Named String Fields

These fields use human-readable string keys (not numeric IDs) and appear as top-level tokens in each step section:

| Token Key | Type | Description | Example Value |
|---|---|---|---|
| `1StepName` | string | Step type display name | `"Aspirate"`, `"Head96Aspirate"` |
| `1CommandStepFileGuid` | string | GUID linking to step definition | `"{827392A0-...}"` |
| `1SequenceObject` | string | Target labware sequence | `"ML_STAR.Cells"` |
| `1SequenceName` | string | Sequence name (usually = SequenceObject) | `"ML_STAR.Cells"` |
| `1LiquidName` | string | Liquid class name | `"HighVolumeFilter_96COREHead..."` |
| `1ChannelPattern` | string | Per-channel enable mask | `"11111111"` (8 channels enabled) |
| `1Timestamp` | string | Last modification timestamp | `"2024-01-15 10:30:00"` |
| `3SequenceCounting` | int | Sequence position mode | `0` = Manually, `1` = Automatic |
| `3LiquidFollowing` | int | Tip follows liquid surface | `0` = Off, `1` = On |
| `3TipType` | int | Disposable tip type identifier | Numeric ID |
| `3DispenseMode` | int | Dispense behavior mode | `3` = Jet, `4` = Surface Empty, `5` = Drain Tip |
| `3UsePickUpPosition` | int | Tip eject target | `0` = Default, `1` = Pick-up position, `2` = Default waste |
| `3SameLiquid` | int | Reuse aspirate liquid class | `0` = No, `1` = Yes |
| `3TouchOffMode` | int | Touch-off behavior | Numeric code |
| `3SideTouchMode` | int | Side touch behavior | Numeric code |

### Numeric Field ID Table — Complete Reference

These are the negative-integer field IDs that appear inside parameter groups (`-534183935` for 96-head, `-534183936` for single-channel).

#### Aspirate Parameters

| Field ID | Type Prefix | Parameter Name | Unit | Range / Values |
|---|---|---|---|---|
| `-534183924` | `5` (float) | **Aspirate Volume** | µL | 0–1000 (1000µL tips), 0–5000 (5mL tips) |
| `-534183918` | `5` (float) | **Pressure LLD Sensing** | — | Internal pressure threshold |
| `-534183933` | `3` (int) | **cLLD Sensitivity** | — | Capacitive LLD sensitivity level |

#### Dispense Parameters

| Field ID | Type Prefix | Parameter Name | Unit | Range / Values |
|---|---|---|---|---|
| `-534183908` | `5` (float) | **Dispense Volume** | µL | 0–1000 or 0–5000 |
| `-534183909` | `3` (int) | **Dispense Position Above Z-Start** | mm | Distance above Z-start for dispense positioning |

#### Shared Aspirate/Dispense Parameters

| Field ID | Type Prefix | Parameter Name | Unit | Range / Values |
|---|---|---|---|---|
| `-534183915` | `5` (float) | **Mix Volume** | µL | 0 to tip capacity |
| `-534183914` | `3` (int) | **Mix Cycles** | count | 0 = no mixing, typically 1–10 |
| `-534183925` | `5` (float) | **Mix Position from Liquid Surface** | mm | Offset from detected liquid surface |
| `-534183913` | `5` (float) | **Submerge Depth** | mm | Depth below liquid surface for aspiration/dispensing |
| `-534183919` | `3` (int) | **LLD Mode** | enum | `0` = Off, `1` = pLLD (Pressure), `5` = Capacitive |
| `-534183928` | `5` (float) | **LLD Sensitivity** | 1–5 scale | Higher = more sensitive |
| `-534183622` | `5` (float) | **Retract Distance from Surface** | mm | Distance to retract after liquid transfer |
| `-534183629` | `5` (float) | **Side Touch** | — | `0` = Off, non-zero = enabled |
| `-534183926` | `5` (float) | **Retract Speed** | — | Speed of tip retraction |
| `-534183920` | `3` (int) | **Swap Speed** | — | Speed for swap movement |
| `-534183700` | `5` (float) | **Pressure LLD Sensitivity** | — | Sensitivity for pressure-based LLD |
| `-534183876` | `3` (int) | **Channel Enable** | bool | `1` = channel is active, `0` = disabled |
| `-534183813` | `3` (int) | **Touch Off Distance** | mm | Distance for touch-off movement |

#### Group Markers

| Field ID | Type | Purpose |
|---|---|---|
| `-534183935` | group | **CO-RE 96 Head parameter group** — flat key-value pairs |
| `-534183936` | group | **Single-channel parameter group** — contains per-channel sub-groups |

### Enumerated Value Lookup Tables

#### LLD Mode (`-534183919`)

| Value | Meaning |
|---|---|
| `0` | Off — no liquid level detection |
| `1` | pLLD — pressure-based liquid level detection |
| `5` | Capacitive — capacitive liquid level detection |

#### Dispense Mode (`3DispenseMode`)

| Value | Meaning |
|---|---|
| `3` | Jet — dispense above the liquid surface with high speed |
| `4` | Surface Empty — dispense at the liquid surface until tip is empty |
| `5` | Drain Tip in Jet Mode — jet dispense followed by tip drainage |

#### Sequence Counting (`3SequenceCounting`)

| Value | Meaning |
|---|---|
| `0` | Manually — positions do not auto-advance; code must manage position |
| `1` | Automatic — sequence position advances after each step execution |

#### Tip Eject Position (`3UsePickUpPosition`)

| Value | Meaning |
|---|---|
| `0` | Default position |
| `1` | Return to pick-up position |
| `2` | Default waste position |

#### Liquid Following (`3LiquidFollowing`)

| Value | Meaning |
|---|---|
| `0` | Off — tip stays at fixed Z position during transfer |
| `1` | On — tip follows the receding/advancing liquid surface. Requires LLD to be active. |

### Parameter Applicability by Step Type

Not all fields appear in every step type. This table shows which fields are relevant:

| Field | Aspirate | Dispense | TipPickUp | TipEject | Initialize |
|---|---|---|---|---|---|
| Aspirate Volume | ✓ | — | — | — | — |
| Dispense Volume | — | ✓ | — | — | — |
| Mix Volume / Cycles | ✓ | ✓ | — | — | — |
| Submerge Depth | ✓ | ✓ | — | — | — |
| LLD Mode / Sensitivity | ✓ | ✓ | — | — | — |
| Liquid Class | ✓ | ✓* | — | — | — |
| Liquid Following | ✓ | ✓ | — | — | — |
| Retract Distance | ✓ | ✓ | — | — | — |
| Channel Pattern | ✓ | ✓ | ✓ | ✓ | — |
| Sequence Object | ✓ | ✓ | ✓ | ✓ | — |
| Dispense Mode | — | ✓ | — | — | — |
| Eject Position | — | — | — | ✓ | — |
| Channel Enable | ✓ | ✓ | ✓ | ✓ | — |

*\* Dispense can inherit the aspirate step's liquid class via `3SameLiquid = 1`*

### Example: Decoded 96-Head Aspirate

Raw token stream from `.stp`:

```
"1StepName"          "Head96Aspirate"
"1SequenceObject"    "ML_STAR.Cells"
"1SequenceName"      "Cells"
"3SequenceCounting"  "0"
"1LiquidName"        "HighVolumeFilter_96COREHead1000ul_Water_DispenseSurface_Empty"
"(-534183935"
  "5-534183924"      "150"
  "3-534183914"      "4"
  "5-534183915"      "150"
  "5-534183925"      "0"
  "5-534183913"      "2"
  "3-534183919"      "5"
  "5-534183928"      "5"
  "5-534183622"      "10"
  "3LiquidFollowing" "1"
")"
```

Decoded:

| Parameter | Value |
|---|---|
| **Step Name** | Head96Aspirate |
| **Sequence** | ML_STAR.Cells (counting: Manually) |
| **Liquid Class** | HighVolumeFilter_96COREHead1000ul_Water_DispenseSurface_Empty |
| **Aspirate Volume** | 150 µL |
| **Mix Cycles** | 4 |
| **Mix Volume** | 150 µL |
| **Mix Position from Surface** | 0 mm |
| **Submerge Depth** | 2 mm |
| **LLD Mode** | Capacitive |
| **LLD Sensitivity** | 5 |
| **Retract Distance** | 10 mm |
| **Liquid Following** | On |

---

## Decoding Methodology

This section describes how we reverse-engineered the numeric field IDs in Hamilton `.stp` files — the step-by-step process of turning opaque negative integers into meaningful pipetting parameter names.

### The Problem

Hamilton's `.stp` files store device step parameters using **negative integer field IDs** rather than human-readable names. A raw token stream looks like this:

```
"5-534183924"  "150"
"3-534183914"  "4"
"5-534183915"  "150"
"3-534183919"  "5"
"5-534183928"  "5"
"5-534183913"  "2"
```

There is no public documentation mapping these field IDs to parameter names. Hamilton's Method Editor handles the translation internally through COM objects. To build tooling that can read these parameters outside the Method Editor, we needed to determine what each field ID means.

### Approach: Cross-Reference Known Parameters with Binary Values

The core strategy was to find a method where we knew the exact parameter values (from a human-readable description or the Method Editor GUI), then parse the binary `.stp` file and match values to field IDs by elimination.

#### Step 1: Find a Method with Known Parameters

We used the "Stamping Cells to Plates" method, which included a plain-text description file (`Plain Text Method.txt`) documenting every step's parameters in human-readable form:

```
Step 3: Head96Aspirate
  Sequence: ML_STAR.Cells
  Volume: 150 µL
  Liquid Class: HighVolumeFilter_96COREHead1000ul_Water_DispenseSurface_Empty
  Mix: 150 µL × 4 cycles
  Submerge Depth: 2 mm
  LLD: Capacitive, Sensitivity: 5
  Liquid Following: On
```

This gave us a **ground truth** to match against.

#### Step 2: Parse the Binary .stp File

Using the existing `hxcfgfile_codec.py` Python tool (in `solutionToBlockMarkers/`), we converted the binary `.stp` file to its text representation:

```bash
python hxcfgfile_codec.py decode "Stamping Cells to Plates.stp"
```

This produced the full token stream for every step section, including the one keyed by the Head96Aspirate instance GUID `89a59053_b35c_4f52_8b2411eb1cf98914`.

#### Step 3: Identify the Target Step Section

From the HSL code, we found the device step call:

```hsl
arrRetValues = ML_STAR._827392A0_B7E8_4472_9ED3_B45B71B5D27A("89a59053_b35c_4f52_8b2411eb1cf98914");
```

The CLSID `827392A0...` identified this as a `Head96Aspirate` step. The instance GUID `89a59053...` was the key into the `.stp` file.

#### Step 4: Extract the Numeric Fields

Inside the `89a59053...` section, we found a group opened by `(-534183935` (the 96-head parameter group marker) containing these key-value pairs:

| Token Key | Token Value |
|---|---|
| `5-534183924` | `150` |
| `3-534183914` | `4` |
| `5-534183915` | `150` |
| `5-534183925` | `0` |
| `5-534183913` | `2` |
| `3-534183919` | `5` |
| `5-534183928` | `5` |
| `5-534183622` | `10` |
| `5-534183629` | `0` |
| `5-534183926` | `5` |
| `3-534183920` | `4` |
| `5-534183700` | `4` |

#### Step 5: Match Values to Known Parameters

Using the plain text reference, we matched by value and elimination:

| Known Parameter | Known Value | Matching Field ID | Reasoning |
|---|---|---|---|
| **Aspirate Volume** | 150 µL | `-534183924` | Value `150`, float type — volume is always float |
| **Mix Volume** | 150 µL | `-534183915` | Also `150`, but different field ID — second occurrence of 150 |
| **Mix Cycles** | 4 | `-534183914` | Value `4`, integer type — cycles are always integer |
| **Submerge Depth** | 2 mm | `-534183913` | Value `2`, float type — depth is always float |
| **LLD Mode** | Capacitive | `-534183919` | Value `5`, integer type — maps to Capacitive enum |
| **LLD Sensitivity** | 5 | `-534183928` | Value `5`, float type — sensitivity scale |
| **Retract Distance** | 10 mm | `-534183622` | Value `10`, float type — only remaining distance field |
| **Side Touch** | Off | `-534183629` | Value `0` — zero means off |
| **Retract Speed** | 5 | `-534183926` | Float, remaining after matching |
| **Swap Speed** | 4 | `-534183920` | Integer, remaining after matching |
| **pLLD Sensitivity** | 4 | `-534183700` | Float, pressure LLD related |
| **Mix Position** | 0 mm | `-534183925` | Value `0`, float — position from surface |

#### Step 6: Disambiguate Volume vs. Mix Volume

Both Aspirate Volume and Mix Volume had the value `150`. The disambiguation came from:

1. **Type prefix analysis**: Both used prefix `5` (float), so type didn't help
2. **Ordering within the .stp GUI hierarchy**: Hamilton's step dialog shows volume before mix settings
3. **Cross-referencing with a dispense step**: The corresponding dispense step had field ID `-534183908` with the dispense volume, while `-534183924` appeared only in aspirate steps — confirming `-534183924` = Aspirate Volume

#### Step 7: Validate with Dispense Step

We repeated the analysis on the Head96Dispense step from the same method (GUID `26a0d83b...`):

| Known Parameter | Known Value | Field ID | Confirmed? |
|---|---|---|---|
| **Dispense Volume** | 150 µL | `-534183908` | ✓ New field ID (dispense-specific) |
| **Dispense Mode** | Surface Empty | `3DispenseMode` = `4` | ✓ Named field, not numeric ID |
| **Mix Volume** | 0 µL | `-534183915` = `0` | ✓ Same field ID as aspirate |
| **Mix Cycles** | 0 | `-534183914` = `0` | ✓ Same field ID as aspirate |
| **Submerge Depth** | 2 mm | `-534183913` = `2` | ✓ Same field ID |
| **LLD Mode** | Off | `-534183919` = `0` | ✓ Same field ID, value `0` = Off |

This confirmed the mapping was consistent across step types.

#### Step 8: Cross-Validate with Single-Channel Steps

We parsed a second method (`schedulerDemo.stp`) containing single-channel Aspirate and Dispense steps. Single-channel steps use the group marker `(-534183936` instead of `(-534183935`, with per-channel sub-groups. Inside each sub-group, the same field IDs appeared:

```
(-534183936
  (3
    5-534183924   100      ← Aspirate Volume (same field ID!)
    3-534183919   1        ← LLD Mode = pLLD (same field ID!)
    3-534183876   1        ← Channel Enable (new field!)
  )
  ...
)
```

This confirmed:
- Field IDs are **shared between 96-head and single-channel** steps
- The group marker (`-534183935` vs `-534183936`) is the only structural difference
- New field `-534183876` = Channel Enable (boolean per channel)

### Discovery of LLD Mode Values

The LLD Mode field (`-534183919`) was decoded by observing its values across multiple steps:

| Method / Step | LLD Setting (from GUI/text) | Field Value |
|---|---|---|
| Stamping Cells / Head96Aspirate | Capacitive | `5` |
| Stamping Cells / Head96Dispense | Off | `0` |
| schedulerDemo / Aspirate | Pressure (pLLD) | `1` |

This established the enum: `0` = Off, `1` = pLLD (Pressure), `5` = Capacitive.

The gap between `1` and `5` suggests values `2`, `3`, `4` may correspond to other LLD modes or combination modes not encountered in our sample set.

### Discovery of Group Markers

The group markers were identified by their structural role:

- `(-534183935` — Always opens the parameter block in CO-RE 96 head steps. Contains flat key-value pairs (all channels share identical settings).
- `(-534183936` — Always opens the parameter block in single-channel steps. Contains nested sub-groups `(3`, `(1`, etc., one per channel, because each channel can have independent parameters.

The integer `3` or `1` in the sub-group opener appears to be a type indicator, not a channel number. The channel index is implicit from the sub-group's ordinal position.

### Remaining Unknowns

Some field IDs were observed but not fully characterized due to limited sample data:

| Field ID | Observed Values | Best Guess | Confidence |
|---|---|---|---|
| `-534183813` | `0` | Touch Off Distance | Medium — appears in contexts near retract/touch settings |
| `-534183909` | `0` | Dispense Position Above Z-Start | Medium — appears only in dispense steps |

These mappings are included in the implementation but may benefit from validation against additional methods.

### Reproducibility

To repeat this analysis on a new method:

1. Obtain the `.hsl`, `.stp`, and optionally the plain-text parameter reference
2. Run `python hxcfgfile_codec.py decode <file>.stp` to get the text representation
3. Identify step instance GUIDs from the HSL code's device step calls
4. Find the corresponding HxPars section in the decoded `.stp` text
5. Match known parameter values to the numeric field IDs
6. Validate by checking consistency across multiple steps in the same method and across different methods

This approach can be used to discover field IDs for step types not yet documented (e.g., TADM steps, MPH steps, or instrument-specific commands).

---

## TypeScript Implementation

This section describes the `stpHoverProvider.ts` module — the VS Code extension component that parses binary `.stp` files and displays pipetting parameters as hover tooltips over device step calls in HSL code.

### Architecture Overview

```
HSL Editor                stpHoverProvider.ts              .stp Binary File
┌─────────────────┐      ┌─────────────────────────┐      ┌──────────────┐
│ User hovers over │─────>│ 1. Regex match on line  │      │              │
│ ML_STAR._CLSID   │      │ 2. Extract CLSID + GUID │      │              │
│   ("guid")       │      │ 3. Look up step type    │      │              │
│                 │      │ 4. Find .stp file       │─────>│ Binary parse │
│                 │      │ 5. Parse binary          │<─────│ Token stream │
│                 │      │ 6. Extract parameters   │      │              │
│ ┌─────────────┐ │<─────│ 7. Format tooltip       │      │              │
│ │ Tooltip:    │ │      └─────────────────────────┘      └──────────────┘
│ │ Vol: 150 µL │ │
│ │ LLD: Cap:5  │ │
│ └─────────────┘ │
└─────────────────┘
```

The module is structured into five logical sections:

1. **CLSID and Field ID Maps** — Static lookup tables
2. **Binary Parser** — Port of `hxcfgfile_codec.py` to TypeScript
3. **Token Extractor** — Walks the token stream, extracts structured parameters
4. **Tooltip Formatter** — Builds human-readable Markdown from parameters
5. **VS Code Integration** — Hover provider registration and .stp file caching

### File Location

Source: `src/stpHoverProvider.ts`

Registered in: `src/extension.ts` via:
```typescript
import { registerStpHoverProvider } from "./stpHoverProvider";
// In activate():
registerStpHoverProvider(context);
```

### Static Lookup Tables

#### CLSID → Step Type

```typescript
const CLSID_TO_STEP_TYPE: Record<string, string> = {
  "1C0C0CB0_7C87_11D3_AD83_0004ACB1DCB2": "Initialize",
  "541143F5_7FA2_11D3_AD85_0004ACB1DCB2": "Aspirate",
  "541143F8_7FA2_11D3_AD85_0004ACB1DCB2": "Dispense",
  "541143FA_7FA2_11D3_AD85_0004ACB1DCB2": "TipPickUp",
  "541143FC_7FA2_11D3_AD85_0004ACB1DCB2": "TipEject",
  // ... (15 entries total)
};
```

Keys are uppercase underscore-formatted CLSIDs. The lookup normalizes user input to uppercase.

#### Field ID → Parameter Name

```typescript
const FIELD_NAMES: Record<string, string> = {
  "-534183924": "Aspirate Volume (µL)",
  "-534183908": "Dispense Volume (µL)",
  "-534183915": "Mix Volume (µL)",
  "-534183914": "Mix Cycles",
  // ... (17 entries total)
};
```

#### Enum Label Tables

```typescript
const LLD_MODE_LABELS: Record<string, string> = {
  "0": "Off",
  "1": "pLLD (Pressure)",
  "5": "Capacitive",
};

const DISPENSE_MODE_LABELS: Record<string, string> = { ... };
const SEQUENCE_COUNTING_LABELS: Record<string, string> = { ... };
```

### Binary Parser

The binary parser is a direct TypeScript port of the Python `hxcfgfile_codec.py` decoder. It reads the HxCfgFile v3 format and returns an array of `StpSection` objects.

#### Interface

```typescript
interface StpSection {
  key: string;      // Section key (e.g., step instance GUID)
  tokens: string[]; // Ordered list of token strings
}

function parseStpBinary(data: Buffer): StpSection[]
```

#### Parsing Sequence

1. Read u16 version — bail if not `3`
2. Read u16 section type
3. Read u32 named section count, skip named sections (key-value metadata)
4. Read u8 HxPars count + 3 bytes padding
5. For each HxPars section:
   - Read short-string raw name (strip `"HxPars,"` prefix)
   - Read u16 version, u32 token count
   - Read each token as a VarString
   - Store as `{ key, tokens }`

#### String Reading Functions

```typescript
function readShortString(buf: Buffer, pos: number): [string, number]
function readVarString(buf: Buffer, pos: number): [string, number]
function readU16LE(buf: Buffer, pos: number): [number, number]
function readU32LE(buf: Buffer, pos: number): [number, number]
```

All return `[value, newPosition]` tuples for sequential buffer consumption.

### Token Extractor

The `extractStepParams()` function walks the token array and populates a structured `StepParams` object.

#### Interface

```typescript
interface StepParams {
  stepName: string;
  sequenceObject: string;
  sequenceName: string;
  liquidName: string;
  channelPattern: string;
  sequenceCounting: string;
  liquidFollowing: string;
  dispenseMode: string;
  tipType: string;
  timestamp: string;
  usePickUpPosition: string;
  touchOffMode: string;
  sameLiquid: string;
  sideTouchMode: string;
  numericFields: Map<string, string>;        // Field ID → value
  channelFields: Map<string, string>[];      // Per-channel maps (single-channel steps)
}
```

#### Extraction Logic

The extractor handles several token patterns:

1. **Error/Recovery blocks** (`(Errors`, `(Recoveries`): Skipped entirely using nest counting
2. **96-head group** (`(-534183935`): Flat iteration extracting field ID key-value pairs
3. **Single-channel group** (`(-534183936`): Iterates sub-groups, builds per-channel maps
4. **Named fields**: Keys like `1StepName` are matched via regex `^[135](.+)$` and routed to `setNamedField()`
5. **Other groups**: Skipped with nest counting

For single-channel steps, if `numericFields` is empty after extraction, the first channel's fields are promoted to `numericFields` for consistent downstream access.

### Tooltip Formatter

The `formatStepTooltip()` function produces a `vscode.MarkdownString` with the step's parameters formatted for display.

#### Step-Type Dispatch

```typescript
if (isAspirateStep(stepType))      → formatAspirateTooltip()
else if (isDispenseStep(stepType)) → formatDispenseTooltip()
else if (isTipPickUpStep(stepType)) → formatTipPickUpTooltip()
else if (isTipEjectStep(stepType))  → formatTipEjectTooltip()
else if (stepType === "Initialize") → formatInitializeTooltip()
```

#### Aspirate Tooltip Example Output

```markdown
### Head96Aspirate

**Sequence:** `ML_STAR.Cells`
**Sequence Counting:** Manually

**Liquid Class:** `HighVolumeFilter_96COREHead1000ul_Water_DispenseSurface_Empty`
**Volume:** 150 µL
**Mix:** 150 µL × 4 cycles
**Submerge Depth:** 2 mm
**LLD:** Capacitive, Sensitivity: 5
**Liquid Following:** On
**Retract Distance:** 10 mm

---
*Last modified: 2024-01-15 10:30:00*
```

#### Conditional Display Rules

- Mix is only shown if both `mixCycles ≠ 0` and `mixVolume ≠ 0`
- Retract distance is only shown if non-zero
- LLD shows "Off" when mode is `0`, otherwise shows mode label + sensitivity
- Dispense liquid class shows "Same as aspiration" when `sameLiquid = 1`
- Tip pick-up shows active channel count computed from `channelPattern`
- Tip eject shows position label (default / pick-up / waste)

### STP File Cache

To avoid re-parsing the binary file on every hover, the module maintains an in-memory cache:

```typescript
interface StpCache {
  filePath: string;
  mtimeMs: number;
  sections: StpSection[];
}

const stpCacheMap = new Map<string, StpCache>();
```

Cache invalidation is based on file modification time (`mtimeMs`). If the `.stp` file changes, the next hover will re-parse and update the cache.

Cache keys are normalized to lowercase paths.

### STP File Discovery

The `findStpFile()` function locates the `.stp` file for a given `.hsl` file:

1. **Direct match**: Replace `.hsl` extension with `.stp` (e.g., `Method.hsl` → `Method.stp`)
2. **Directory scan fallback**: If no direct match, search the same directory for any `.stp` file

This handles cases where the `.hsl` and `.stp` files have slightly different naming conventions.

### HSL Line Matching

Device step calls are identified using this regex:

```typescript
const DEVICE_STEP_PATTERN =
  /(\w+)\._([0-9A-Fa-f]{8}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{4}_[0-9A-Fa-f]{12})\s*\(\s*"([0-9a-f_]+)"\s*\)/;
```

The hover only activates when the cursor position falls within the matched range on the line.

### Exported API

In addition to the hover provider, the module exports a `getStepSummary()` function for programmatic access:

```typescript
export function getStepSummary(
  stpPath: string,
  stepGuid: string
): { stepType: string; summary: string } | undefined
```

This returns a plain-text summary of a step's parameters, suitable for use by other extension components or LLM context providers.

### Extension Registration

In `src/extension.ts`:

```typescript
import { registerStpHoverProvider } from "./stpHoverProvider";

export function activate(context: vscode.ExtensionContext): void {
  // ... other registrations ...
  registerStpHoverProvider(context);
}
```

The hover provider is registered for `{ language: "hsl", scheme: "file" }`, meaning it activates for any on-disk HSL file.

---

## Validation Checks

When reviewing pipetting steps, check for these potential issues:

1. **Volume out of range** — Volume should be within tip capacity (0–1000 µL for 1000 µL tips, 0–5000 µL for 5 mL tips)
2. **Mix volume vs. aspirate volume** — Mix volume should be ≤ tip capacity
3. **Mix cycles = 0 with non-zero mix volume** — Mix won't execute without cycles
4. **LLD off with submerge depth** — If LLD is off, submerge depth is relative to container bottom, not liquid surface
5. **Empty liquid class on aspirate** — Aspirate steps should always specify a liquid class
6. **Dispense volume ≠ aspirate volume** — Unless performing partial dispenses, these should usually match
7. **Sequence counting mismatch** — "Manually" inside a loop without position management means positions won't advance
8. **Liquid following without LLD** — Liquid following requires LLD to detect the surface

---

## Further Reading

- **Binary format**: See [[File Binary Conversion]] for HxCfgFile v3 binary format documentation
- **Method file internals**: See [[Hamilton Method File Internals Deep Dive]] for `.stp` in context with other method files
- **Extension feature docs**: See [[HSL Extension Docs]] Section 14 for the hover tooltip feature documentation
