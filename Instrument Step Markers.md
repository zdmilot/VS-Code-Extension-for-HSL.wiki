# Instrument Step Markers

This page documents Hamilton's **Instrument Step Marker** system — the mechanism that links device step calls in HSL source code to their full parameterization stored in binary `.stp` files.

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

## CLSID Registry

CLSIDs (COM Class Identifiers) identify the type of device step. These are the known Hamilton step type CLSIDs:

### Single-Channel Steps

| CLSID | Step Type |
|---|---|
| `1C0C0CB0-7C87-11D3-AD83-0004ACB1DCB2` | Initialize |
| `541143F5-7FA2-11D3-AD85-0004ACB1DCB2` | Aspirate |
| `541143F8-7FA2-11D3-AD85-0004ACB1DCB2` | Dispense |
| `541143FA-7FA2-11D3-AD85-0004ACB1DCB2` | TipPickUp |
| `541143FC-7FA2-11D3-AD85-0004ACB1DCB2` | TipEject |
| `54114400-7FA2-11D3-AD85-0004ACB1DCB2` | UnloadCarrier |
| `54114402-7FA2-11D3-AD85-0004ACB1DCB2` | LoadCarrier |
| `EA251BFB-66DE-48D1-83E5-6884B4DD8D11` | MoveAutoLoad |
| `9FB6DFE0-4132-4D09-B502-98C722734D4C` | GetLastLiquidLevel |

### CO-RE 96 Head Steps

| CLSID | Step Type |
|---|---|
| `BD0D210B-0816-4C86-A903-D6B2DF73F78B` | Head96TipPickUp |
| `827392A0-B7E8-4472-9ED3-B45B71B5D27A` | Head96Aspirate |
| `A48573A5-62ED-4951-9EF9-03207EFE34FB` | Head96Dispense |
| `2880E77A-3D6D-40FE-AF57-1BD1FE13960C` | Head96TipEject |

### Easy Steps (Simplified 96-Head)

| CLSID | Step Type |
|---|---|
| `E294A9A7-BEFC-4000-9A4C-926B91B8DE1C` | EasyHead96Aspirate |
| `7DE53592-BBE5-4F1D-B657-161F1AAECA3E` | EasyHead96Dispense |

---

## .stp File Format

`.stp` files use the **HxCfgFile v3** binary container format (the same format used by `.med` and `.lay` files). Each step instance has an HxPars section keyed by its instance GUID, containing an ordered list of token strings that encode the step's parameters.

### Token Key Format

Token keys use a type-prefix convention:

| Prefix | Value Type | Example |
|---|---|---|
| `1` | String | `1StepName` → `"Aspirate"` |
| `3` | Integer | `3SequenceCounting` → `"0"` |
| `5` | Float | `5-534183924` → `"150"` |

### Parameter Groups

Numeric parameters are nested inside group markers:

- **`(-534183935 ...)`** — CO-RE 96 Head parameters (flat key-value pairs, all 96 channels share settings)
- **`(-534183936 ...)`** — Single-channel parameters (per-channel sub-groups)

---

## Decoded Numeric Field IDs

These negative-integer field IDs were reverse-engineered by cross-referencing known parameter values from the Method Editor with binary `.stp` data:

### Volume and Transfer Parameters

| Field ID | Type | Parameter | Unit |
|---|---|---|---|
| `-534183924` | float | **Aspirate Volume** | µL |
| `-534183908` | float | **Dispense Volume** | µL |
| `-534183909` | int | **Dispense Position Above Z-Start** | mm |

### Mix Settings

| Field ID | Type | Parameter | Unit |
|---|---|---|---|
| `-534183915` | float | **Mix Volume** | µL |
| `-534183914` | int | **Mix Cycles** | count |
| `-534183925` | float | **Mix Position from Liquid Surface** | mm |

### Liquid Level Detection (LLD)

| Field ID | Type | Parameter | Values |
|---|---|---|---|
| `-534183919` | int | **LLD Mode** | 0 = Off, 1 = pLLD, 5 = Capacitive |
| `-534183928` | float | **LLD Sensitivity** | 1–5 scale |
| `-534183918` | float | **Pressure LLD Sensing** | threshold |
| `-534183933` | int | **cLLD Sensitivity** | level |
| `-534183700` | float | **Pressure LLD Sensitivity** | — |

### Position and Movement

| Field ID | Type | Parameter | Unit |
|---|---|---|---|
| `-534183913` | float | **Submerge Depth** | mm |
| `-534183622` | float | **Retract Distance from Surface** | mm |
| `-534183629` | float | **Side Touch** | 0 = off |
| `-534183926` | float | **Retract Speed** | — |
| `-534183920` | int | **Swap Speed** | — |
| `-534183813` | int | **Touch Off Distance** | mm |

### Channel Control

| Field ID | Type | Parameter | Values |
|---|---|---|---|
| `-534183876` | int | **Channel Enable** | 1 = enabled, 0 = disabled |

### Named Fields (non-numeric)

| Token Key | Type | Description |
|---|---|---|
| `1StepName` | string | Step type name |
| `1SequenceObject` | string | Target sequence |
| `1LiquidName` | string | Liquid class name |
| `1ChannelPattern` | string | Channel enable mask (e.g., `"11111111"`) |
| `3SequenceCounting` | int | 0 = Manually, 1 = Automatic |
| `3LiquidFollowing` | int | 0 = Off, 1 = On |
| `3DispenseMode` | int | 3 = Jet, 4 = Surface Empty, 5 = Drain Tip |
| `3TipType` | int | Tip type identifier |
| `3UsePickUpPosition` | int | Eject position: 0 = Default, 1 = Pick-up, 2 = Waste |
| `3SameLiquid` | int | 1 = use same liquid class as aspirate |

---

## Decoding Methodology

The field ID mappings were determined through this process:

1. **Start with a method with known parameters** — A plain-text description or Method Editor screenshot showing exact volumes, liquid classes, LLD settings, etc.
2. **Parse the binary `.stp` file** — Using `hxcfgfile_codec.py` to convert binary to readable token pairs
3. **Locate the step section** — Find the HxPars section matching the step's instance GUID from the HSL code
4. **Match values by elimination** — Cross-reference known parameter values with the extracted field ID values
5. **Validate across multiple steps** — Confirm mappings are consistent across aspirate/dispense, 96-head/single-channel, and different methods

Example cross-reference for a Head96Aspirate step with known Volume=150, Mix=150×4, LLD=Capacitive:5, Submerge=2mm:

| Known Parameter | Known Value | Matched Token | Confirmed Field ID |
|---|---|---|---|
| Aspirate Volume | 150 µL | `5-534183924 = 150` | `-534183924` ✓ |
| Mix Volume | 150 µL | `5-534183915 = 150` | `-534183915` ✓ |
| Mix Cycles | 4 | `3-534183914 = 4` | `-534183914` ✓ |
| Submerge Depth | 2 mm | `5-534183913 = 2` | `-534183913` ✓ |
| LLD Mode | Capacitive | `3-534183919 = 5` | `-534183919` ✓ |
| LLD Sensitivity | 5 | `5-534183928 = 5` | `-534183928` ✓ |

---

## VS Code Extension Integration

The extension implements an **STP Hover Provider** (`src/stpHoverProvider.ts`) that:

1. Detects device step calls in HSL code via regex
2. Parses the companion `.stp` binary file (with caching)
3. Extracts and decodes all parameters for the hovered step
4. Renders a rich Markdown tooltip showing volume, liquid class, LLD, mix settings, etc.

For full implementation details, see [[HSL Extension Docs]] Section 14 (Instrument Step Parameter Hover Tooltips).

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

- **Detailed documentation**: See the [Instrument Step Markers](https://github.com/zdmilot/VS-Code-Extension-for-HSL/tree/main/Instrument%20Step%20Markers) directory in the repository for:
  - [01 — Binary Format Specification](https://github.com/zdmilot/VS-Code-Extension-for-HSL/blob/main/Instrument%20Step%20Markers/01-Binary-Format-Specification.md) — Byte-level binary format
  - [02 — CLSID Registry](https://github.com/zdmilot/VS-Code-Extension-for-HSL/blob/main/Instrument%20Step%20Markers/02-CLSID-Registry.md) — Complete CLSID table
  - [03 — Field ID Mapping](https://github.com/zdmilot/VS-Code-Extension-for-HSL/blob/main/Instrument%20Step%20Markers/03-Field-ID-Mapping.md) — All decoded field IDs with examples
  - [04 — Decoding Methodology](https://github.com/zdmilot/VS-Code-Extension-for-HSL/blob/main/Instrument%20Step%20Markers/04-Decoding-Methodology.md) — Step-by-step reverse-engineering process
  - [05 — TypeScript Implementation](https://github.com/zdmilot/VS-Code-Extension-for-HSL/blob/main/Instrument%20Step%20Markers/05-TypeScript-Implementation.md) — Extension implementation details
- **Binary format**: See [[File Binary Conversion]] for HxCfgFile v3 binary format documentation
- **Method file internals**: See [[Hamilton Method File Internals Deep Dive]] for `.stp` in context with other method files
