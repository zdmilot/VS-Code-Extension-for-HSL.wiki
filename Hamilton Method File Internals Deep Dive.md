# Hamilton Method File Internals Deep Dive

## Scope and evidence basis

This document describes **what each Hamilton method file actually contains**, not just high-level purpose.

Evidence used:

- Sample method set: `Global_Answer_Key_CH07` (`.hsl/.sub/.med/.stp`) plus `Global_AnswerKey_Layout` (`.lay/.res`)
- Additional cross-check set: `Hamilton Liquid Waste Demo`
- Binary->text for `.med` with pure Python codec: `hxcfgfile_codec.py`
- Binary->text inspection snapshots for `.stp/.lay` in this folderΓÇÖs `method_file_anatomy_samples`

If you intended `.stl`, this ecosystem typically uses `.stp` (step metadata), so this document treats `.stp` as the target.

---

## Quick map of method file types

| File | Format | Primary role | Used by |
|---|---|---|---|
| `.hsl` | text + checksum | Main executable HSL code + block markers | Run Control + Method Editor |
| `.sub` | text + checksum | Submethod code (including `OnAbort`) + block markers | Run Control + Method Editor |
| `.med` | HxCfgFile v3 (binary by default) | Editor metadata for non-device steps, visual step cards, method editor state | Method Editor |
| `.stp` | HxCfgFile v3 (binary by default) | Device command parameterization, error/recovery policy, command-step config | Method Editor (device-step backing), method validation/runtime coupling |
| `.lay` | HxCfgFile v3 (binary by default) | Full deck model: labware, transforms, sequences, device settings, resources block | Method Editor + Runtime device context |
| `.res` | text + checksum | Resource declarations used by scheduling/resource tracking | Runtime (especially scheduled methods) |

---

## `.hsl` internals (main method code)

### What it contains

1. Device declarations (`global device ML_STAR(...)`) pointing to `.lay`
2. `#include` of `.res`
3. Structural block markers (`TemplateIncludeBlock`, `main Begin/End`, etc.)
4. Step block markers for each GUI step: row/col/sublevel + instance GUID + CLSID
5. Generated HSL step code
6. Footer checksum comment

### Structural anatomy

- Header includes and inserts
- `main()` body
- Optional auto-init/auto-exit blocks
- Step blocks with open/close markers
- Checksum line

### Configuration-bearing fields

- Step-level CLSID and GUID markers (drives linkage to `.med/.stp`)
- Device binding to layout filename
- Sequence/object calls embedded in code (e.g., `ML_STAR.Samples96...`)

---

## `.sub` internals (submethod code)

### What it contains

1. Submethod forward declarations
2. Function bodies (notably `OnAbort`)
3. Same structural marker pattern as `.hsl`
4. Footer checksum comment

### Configuration-bearing fields

- Function names/signatures used by `.hsl`
- Submethod boundaries that are mirrored in `.med` submethod metadata sections

---

## `.med` internals (editor backing for non-device steps)

`.med` is **not a base64 file**. It is a typed `HxCfgFile v3` container. In text form it starts with:

- `HxCfgFile,3;`
- `ConfigIsValid,Y;`

### High-level section model

From sampled `Global_Answer_Key_CH07.med` text:

- `DataDef,ActivityData,1,ActivityData, { ActivityDocument, "<base64>" }`
- `DataDef,HxPars,3,<instance_guid>, [ ... ]` for step instances
- `DataDef,HxPars,3,HxMetEdData, [ ... ]`
- `DataDef,HxPars,3,HxMetEd_MainDefinition, [ ... ]`
- `DataDef,HxPars,3,HxMetEd_Outlining, [ ... ]`
- `DataDef,HxPars,3,HxMetEd_Submethods, [ ... ]`
- Footer checksum line

### What is inside each step `HxPars` block

Typical tokens include:

- `3ParsCommandVersion`
- `(BlockData` with one or more numbered blocks
- `1-533921780` display text
- `1-533921781` step type name
- `1-533921782` icon filename
- `1-533921779` HSL source snippet
- `1Timestamp`
- `(ParamValue ...)`
- `(Variables ...)`

### Why `.med` matters

- It is the Method EditorΓÇÖs dictionary/lookup for visualizing line code as GUI steps
- GUID keys bind `.hsl` markers to rich editor objects
- Multi-block constructs (loop/if) are represented as grouped block data

### Binary codec note

The pure-Python codec implemented in this project (`hxcfgfile_codec.py`) converts `.med` binary<->text without COM or third-party executables and preserves roundtrip textual invariance.

---

## `.stp` internals (device-step command metadata)

`.stp` is also `HxCfgFile v3`, but content is device-command centric.

### High-level section model (observed)

From sampled `Global_Answer_Key_CH07.stp` text:

- `DataDef,Method,1,Properties, { ReadOnly, "0" }`
- Multiple `DataDef,HxPars,3,<instance_guid>, [ ... ]` for device steps
- `DataDef,HxPars,3,AuditTrailData, [ ")" ]`
- Footer checksum line

GUIDs in `.stp` align with device-step GUID markers in `.hsl`.

### Core field families inside `.stp` step blocks

Representative fields observed:

- `1CommandStepFileGuid`
- `1StepName`
- `1SequenceObject` / `1SequenceName`
- `1ChannelPattern` (e.g., `11111111`)
- `3TipType`, `3UseDefaultWaste`, `3SequenceCounting`
- Nested error policy tree:
  - `(Errors` -> per-error entries
  - `3ErrorNumber`, `3ErrorTitle`, `3ErrorDescription`
  - `3Timeout`, `3RepeatCount`, `3Infinite`, `3UseDefault`
  - `(Recoveries` with `3RecoveryVisible`, `3RecoveryTitle`, `3RecoveryDescription`, `3RecoveryDefault`

For liquid-handling commands (aspirate/dispense/tip-eject etc.), there are many typed numeric fields (e.g., `3-...`, `5-...`) and named settings like:

- `3LiquidFollowing`
- `3TouchOffMode`
- `1LiquidName`

These encode per-channel and per-command execution settings that the GUI exposes as device step parameters.

### Decoded Numeric Field IDs (Instrument Step Parameters)

The negative-integer field IDs inside `.stp` step blocks have been fully decoded via cross-referencing known parameter values against binary data (see [[Instrument Step Markers]] for the complete methodology). Below is the complete mapping:

**Token key format:** The first character is a type prefix (`1` = string, `3` = integer, `5` = float), followed by the field ID (a negative integer). Example: `5-534183924` → float value for field ID `-534183924` (Aspirate Volume).

#### Aspirate / Dispense Volume Fields

| Field ID | Type | Parameter | Unit |
|---|---|---|---|
| `-534183924` | float | **Aspirate Volume** | µL |
| `-534183908` | float | **Dispense Volume** | µL |

#### Mix Settings

| Field ID | Type | Parameter | Unit |
|---|---|---|---|
| `-534183915` | float | **Mix Volume** | µL |
| `-534183914` | int | **Mix Cycles** | count |
| `-534183925` | float | **Mix Position from Liquid Surface** | mm |

#### Liquid Level Detection (LLD)

| Field ID | Type | Parameter | Values |
|---|---|---|---|
| `-534183919` | int | **LLD Mode** | 0 = Off, 1 = pLLD (Pressure), 5 = Capacitive |
| `-534183928` | float | **LLD Sensitivity** | 1–5 scale |
| `-534183918` | float | **Pressure LLD Sensing** | threshold |
| `-534183933` | int | **cLLD Sensitivity** | level |
| `-534183700` | float | **Pressure LLD Sensitivity** | — |

#### Position and Movement

| Field ID | Type | Parameter | Unit |
|---|---|---|---|
| `-534183913` | float | **Submerge Depth** | mm (below liquid surface) |
| `-534183622` | float | **Retract Distance from Surface** | mm |
| `-534183629` | float | **Side Touch** | 0 = off |
| `-534183926` | float | **Retract Speed** | — |
| `-534183920` | int | **Swap Speed** | — |
| `-534183813` | int | **Touch Off Distance** | mm |
| `-534183909` | int | **Dispense Position Above Z-Start** | mm |

#### Channel Control

| Field ID | Type | Parameter | Values |
|---|---|---|---|
| `-534183876` | int | **Channel Enable** | 1 = enabled, 0 = disabled |

#### Parameter Group Markers

| Field ID | Purpose |
|---|---|
| `-534183935` | Opens the **CO-RE 96 Head** parameter group (flat key-value pairs) |
| `-534183936` | Opens the **Single-Channel** parameter group (per-channel sub-groups) |

### Why `.stp` matters

- `.stp` holds **device command parameter state** not represented in plain HSL alone
- It is critical for reproducing Method Editor device-step configuration exactly
- Error/recovery behavior for commands is heavily represented here
- The numeric field IDs above are the key to programmatic access to pipetting parameters
- The VS Code extension's STP hover tooltip feature uses these mappings to display step parameters inline

---

## `.lay` internals (deck topology + sequences + device/labware config)

`.lay` is `HxCfgFile v3` and is the densest source of deck configuration.

### High-level section model (observed)

From sampled `Global_AnswerKey_Layout.lay` text:

- `DataDef,DECKLAY,5,ML_STAR, { ... }`
- `DataDef,DEVICE,2,ML_STAR, { ... }`
- `DataDef,RESOURCES,1,default, { ... }`
- `DataDef,SYSTEM,1,default, { ... }`
- `DataDef,HxPars,3,AuditTrailData, [ ... ]`
- trailing `DataDef,SYSTEM,1,default, [ "ML_STAR" ]`

### DECKLAY payload anatomy

The DECKLAY section is the primary payload. All coordinates are in millimeters.

#### Deck coordinate system

| Axis | Direction | Physical meaning |
|------|-----------|------------------|
| **X** | Left to right (increasing toward track 54) | Width along the carrier rail |
| **Y** | Front to back (increasing toward the back of the instrument) | Depth of the deck |
| **Z** | Bottom to top (increasing upward) | Height above deck surface |

**Origin:** Front-left corner of the deck surface.

#### Track system

Carriers snap to discrete **track positions** along the X-axis:

- Track spacing: **22.5 mm** center-to-center
- First track center: **X = 100.25 mm**
- Formula: `Track_Center_X(n) = 100.25 + (n - 1) * 22.5`
- ML_STAR: 54 tracks, ML_STARlet: 30 tracks

Carrier width is measured in **T-units** (1T = 22.5 mm = one track spacing). The `.tml` field `MlStarCarWidthAsT` gives the carrier width in T-units (e.g., 6T = 135 mm for a standard plate carrier).

#### Global deck fields

- `ActiveLayer` -- active layout layer name
- `Deck` -- deck template name (e.g., "ML_STAR")
- `Instrument` -- instrument type
- `DefaultWash` -- default wash sequence
- `Axis.Count`, `Axis.N.Name`, `Axis.N.Min`, `Axis.N.Max` -- axis definitions

#### Per-labware fields (indexed by N)

| Field | Type | Description |
|-------|------|-------------|
| `Labware.N.File` | string | Path to `.tml` or `.rck` file, relative to Hamilton `Labware/` |
| `Labware.N.Id` | string | Unique identifier for this labware instance |
| `Labware.N.SiteId` | string | Site identifier on the parent carrier (e.g., "Site.1") |
| `Labware.N.Template` | string | Template name |
| `Labware.N.Clsid` | GUID | COM class ID. CLSIDs containing `77DF9B91` identify **carriers** |
| `Labware.N.IsCovered` | int | Whether labware has a cover/lid |
| `Labware.N.DefSeqValid` | int | Whether the default sequence is valid |
| `Labware.N.TForm.1.X` | float | Transform row 1, X component |
| `Labware.N.TForm.1.Y` | float | Transform row 1, Y component |
| `Labware.N.TForm.1.Z` | float | Transform row 1, Z component |
| `Labware.N.TForm.2.X` | float | Transform row 2, X component |
| `Labware.N.TForm.2.Y` | float | Transform row 2, Y component |
| `Labware.N.TForm.2.Z` | float | Transform row 2, Z component |
| `Labware.N.TForm.3.X` | float | Transform row 3, X component |
| `Labware.N.TForm.3.Y` | float | Transform row 3, Y component |
| `Labware.N.TForm.3.Z` | float | Transform row 3, Z component |
| `Labware.N.ZTrans` | int | Z-transport flag (0 = default, 1 = custom) |
| `Labware.N.ZTransValue` | float | Custom Z-transport height (mm) |

#### Transformation matrix semantics (TForm)

The `TForm.1/2/3` fields encode a 3x3 matrix. For carriers placed directly on the deck (no rotation), this is a **diagonal translation matrix**:

```
TForm.1.X = posX    TForm.1.Y = 0      TForm.1.Z = 0
TForm.2.X = 0       TForm.2.Y = posY   TForm.2.Z = 0
TForm.3.X = 0       TForm.3.Y = 0      TForm.3.Z = posZ
```

- `TForm.1.X` (posX) = X-coordinate of the carrier's left edge, aligned to a track center
- `TForm.2.Y` (posY) = Y-coordinate (typically 0 for carriers at the front rail)
- `TForm.3.Z` (posZ) = Z-coordinate (deck surface height)

For labware placed on carrier sites, the transform is relative to the carrier origin plus the site offset defined in the `.tml` file:

```
Absolute_X = Carrier_TForm.1.X + Site.N.X
Absolute_Y = Carrier_TForm.2.Y + Site.N.Y
Absolute_Z = Carrier_TForm.3.Z + Site.N.Z
```

When rotation is present (uncommon), off-diagonal elements encode the rotation matrix components.

#### Labware property bags

- `Labware.N.LwProperties.NumOfProps` -- property count
- `Labware.N.LwProperties.K.Property` -- property key
- `Labware.N.LwProperties.K.Value` -- property value

#### Sequence model

| Field | Type | Description |
|-------|------|-------------|
| `Seq.Cnt` | int | Total number of sequences |
| `Seq.N.Name` | string | Sequence name |
| `Seq.N.Item.K.ObjId` | string | Labware ID for item K |
| `Seq.N.Item.K.PosId` | string | Position ID (well address, e.g., "A1") for item K |

#### Deck cutout panels

The deck has 4 removable panels for waste chutes or entry/exit drawers:

| Panel | Cutout Index | Track Start | Track Span |
|-------|-------------|-------------|------------|
| 1 | 0 | Track 20 | 9 tracks |
| 2 | 1 | Track 36 | 9 tracks |
| 3 | 2 | Track 46 | 9 tracks |
| 4 | 3 | Track 56 | 9 tracks |

- Waste block: identified by filename containing `VStarWasteBlock`, typically at cutout 2
- Entry/exit drawer: identified by filename containing `EntryExitDrawer`, typically at cutout 3
- The `SiteId` field (e.g., `Slot_4`) maps to the cutout index (Slot_N -> cutout N-1)

### DEVICE/RESOURCES/SYSTEM payloads

- `DEVICE` contains rendering/origin/registration metadata (`ORGX/Y/Z`, `ROT`, `REG`, `3DVIEWSETTINGS`)
- `RESOURCES` contains resource bindings (`RID`, `RNAME`, color, capacity, image file)
- `SYSTEM` carries system-level flags/counts

### File path resolution

All `Labware.N.File` paths are relative to `C:\Program Files (x86)\Hamilton\Labware\`. Common prefixes:

| Prefix | Description |
|--------|-------------|
| `ML_STAR\` | Main STAR labware (carriers, racks, containers) |
| `ML_STAR\CORE\` | Core modules (waste block, entry/exit drawer) |
| `ML_STAR\TipRack\` | Tip rack definitions |
| `ML_STAR\Plate\` | Plate/well definitions |
| `ML_STAR\Tube\` | Tube carrier definitions |

### Why `.lay` matters

- It is the single source of truth for spatial deck state, sequence addressability, and device context
- Many runtime sequence references in HSL are meaningful only through `.lay` object/position definitions
- The track system (22.5 mm spacing, 54 tracks on ML_STAR) defines the physical constraint space for all carrier placement
- TForm matrices encode absolute position in deck coordinates for every labware item
- Cutout panels for waste and drawer modules are tracked via SiteId slot mapping

---

## `.res` internals (resource declaration layer)

`.res` is text-based and compact in many methods.

### Typical content

- `#pragma once`
- `global resource ...` declarations (ID, color, display name)
- Mapping functions:
  - `<Resource>_map(unit)`
  - `<Resource>_rmap(address)`
- `namespace ResourceUnit` entries
- Footer checksum line

### Example observed pattern

- `global resource Res_ML_STARlet(1, 0xff0000, Translate("ML_STARlet"));`
- map/rmap identity functions

### Why `.res` matters

- Runtime/scheduler resource namespace and identity map
- Required include for many methods; richer in scheduled/task-aware workflows

---

## Dependency model (how files rely on each other)

```mermaid
flowchart LR
    HSL[.hsl main code] --> SUB[.sub submethods]
    HSL --> LAY[.lay deck model]
    HSL --> RES[.res resources]

    HSL --> MED[.med editor metadata]
    HSL --> STP[.stp device-step metadata]

    MED -->|GUID-key lookup for non-device steps| HSL
    STP -->|GUID-key lookup for device steps| HSL

    LAY -->|sequence/object resolution| HSL
    RES -->|resource namespace mapping| HSL

    ME[Method Editor] --> HSL
    ME --> SUB
    ME --> MED
    ME --> STP
    ME --> LAY
    ME --> RES

    RC[Run Control] --> HSL
    RC --> SUB
    RC --> LAY
    RC --> RES
```

---

## Configuration ownership by file (practical editing mental model)

- Edit logic/control flow -> `.hsl` / `.sub`
- Edit non-device GUI step cards/properties/icons -> `.med`
- Edit device command parameter pages/error-recovery behavior -> `.stp`
- Edit deck/labware positions, transforms, sequences -> `.lay`
- Edit scheduler/resource identities -> `.res`

---

## Notes on integrity and synchronization

- These files are linked by GUIDs and naming conventions
- Checksum footers are present and validation-sensitive
- Changing one file type without synchronizing companions can break Method Editor rendering or runtime analysis
- `.med/.stp/.lay` are persisted as binary by default and viewed/edited through text form for reverse engineering

---

## Suggested next hardening step for your project

Add a file-family validator that checks, per method basename:

1. companion presence (`.hsl/.sub/.med/.stp` and layout includes)
2. GUID cross-reference consistency (`.hsl` markers vs `.med/.stp` keys)
3. checksum validity status
4. key section sanity (`DataDef` presence by file type)

This will turn current reverse-engineering knowledge into an automated guardrail for production editing workflows.
