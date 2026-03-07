# Hamilton VENUS Labware Categorization System

> **Reverse-engineered documentation** for the labware categorization, indexing, and visibility system used by Hamilton VENUS software (v6.x).  
> Generated from analysis of the installation media at `Base Hamilton Files/Labware/`.

---

## Table of Contents

1. [Overview](#overview)
2. [Directory Structure](#directory-structure)
3. [Core Files for Categorization](#core-files-for-categorization)
   - [Category.dat (Master)](#categorydat-master)
   - [BaseCategory.dat (Plates Only)](#basecategorydat-plates-only)
   - [ML_STAR-Category.dat (Instrument-Specific)](#ml_star-categorydat-instrument-specific)
   - [Nimbus-Category.dat](#nimbus-categorydat)
   - [VOV-Category.dat (Vantage)](#vov-categorydat-vantage)
   - [Index.dat (Labware-to-Category Mapping)](#indexdat-labware-to-category-mapping)
4. [Labware.json (Installer Manifest)](#labwarejson-installer-manifest)
5. [UserSelectedLabware.txt](#userselectedlabwaretxt)
6. [Labware File Formats](#labware-file-formats)
   - [.rck Files (Rack Definitions)](#rck-files-rack-definitions)
   - [.ctr Files (Container Definitions)](#ctr-files-container-definitions)
   - [.tml Files (Template/Carrier Definitions)](#tml-files-templatecarrier-definitions)
7. [Visibility Flags](#visibility-flags)
8. [Category ID System (Tree Structure)](#category-id-system-tree-structure)
9. [How Categorization Works End-to-End](#how-categorization-works-end-to-end)
10. [Programmatic Editing Guide](#programmatic-editing-guide)
    - [Adding a New Category](#adding-a-new-category)
    - [Adding Labware to a Category](#adding-labware-to-a-category)
    - [Modifying Visibility](#modifying-visibility)
    - [Registering Labware in the Installer](#registering-labware-in-the-installer)
    - [Embedding Categories in Labware Files](#embedding-categories-in-labware-files)
11. [Complete Category Tree Reference](#complete-category-tree-reference)
12. [Checksum / Integrity System](#checksum--integrity-system)
13. [Python Utility Examples](#python-utility-examples)

---

## Overview

The Hamilton VENUS labware system uses a **multi-layered categorization architecture** that controls:

- **Which categories appear** in the VENUS Method Editor's labware browser tree
- **Which labware items** appear under each category node
- **Which labware is installed** during VENUS setup
- **Which instrument types** a piece of labware is compatible with
- **Which items the user has selected/installed** on their system

The system operates through several interconnected flat files and one JSON manifest, all residing under the `Labware/` directory of the VENUS installation.

---

## Directory Structure

```
Labware/
├── BaseCategory.dat         ← Base plate categories (subset)
├── Category.dat             ← Master category tree (all instruments)
├── ML_STAR-Category.dat     ← ML STAR instrument-specific categories
├── Nimbus-Category.dat      ← Nimbus instrument-specific categories
├── VOV-Category.dat         ← Vantage instrument-specific categories
├── Index.dat                ← Maps labware files → category IDs
├── Labware.json             ← Installer manifest (source → destination, flags)
├── UserSelectedLabware.txt  ← List of user-selected files for installation
├── BITMAPS/                 ← Category icon bitmaps
├── Ansys/                   ← Vendor: Ansys labware (.rck, .ctr)
├── CORNING-COSTAR/          ← Vendor: Corning-Costar labware
├── DYNEX/                   ← Vendor: Dynex labware
├── FALCON/                  ← Vendor: Falcon labware
├── GREINER/                 ← Vendor: Greiner labware
├── HAMILTON/                ← Vendor: Hamilton labware
├── IST/                     ← Vendor: IST labware
├── KAYCO_DALLAS/            ← Vendor: Kayco Dallas labware
├── LABSYSTEMS/              ← Vendor: Labsystems labware
├── Limbro/                  ← Vendor: Limbro labware
├── MACHEREY-NAGEL/          ← Vendor: Macherey-Nagel labware
├── MATRIX/                  ← Vendor: Matrix labware
├── MJ_RESEARCH/             ← Vendor: MJ Research labware
├── ML_STAR/                 ← Hamilton ML STAR instrument labware
│   ├── 96CoReHead/
│   ├── 384CoReHead/
│   ├── AutoLys/
│   ├── BVS/
│   ├── CO-RE-Grip/
│   ├── CORE/
│   ├── DECK-ADAPTOR-TEMPLATES/
│   ├── HamHeaterShaker/
│   ├── MFXCreation/
│   ├── Maintenance/
│   ├── Nano/
│   ├── PLATE/
│   ├── Reagent/
│   ├── Stack/
│   ├── Tip Boxes/
│   ├── VacuTube/
│   ├── WASHSTATION/
│   └── WideBoreTips/
├── Nimbus/                  ← Nimbus instrument labware
│   ├── 96Head, 1ml/
│   ├── 96Head, 300uL/
│   ├── Channels/
│   ├── HighDensityDeck/
│   ├── Pedestals/
│   ├── Tip Racks/
│   └── Toolbox/
├── NUNC/                    ← Vendor: Nunc labware
├── PERKIN-ELMER/            ← Vendor: PerkinElmer labware
├── POLYFILTRONIC/           ← Vendor: Polyfiltronic labware
├── QIAGEN/                  ← Vendor: Qiagen labware
└── RAININ/                  ← Vendor: Rainin labware
```

---

## Core Files for Categorization

### Category.dat (Master)

**Location:** `Labware/Category.dat`  
**Purpose:** Defines the complete hierarchical category tree used by the VENUS labware browser. This is the **master** category file that merges all instrument-specific categories.

**Format:**

```
<next_available_id>
VersionGUID{439761C3-4DCB-407a-87A2-FEE4C9E0D27D},<version>
<category_id>,<parent_id>,<category_name>,<icon_bitmap>
<category_id>,<parent_id>,<category_name>,<icon_bitmap>
...
```

**Field Definitions:**

| Field | Description |
|-------|-------------|
| Line 1 | Next available category ID (auto-increment counter) |
| Line 2 | Version GUID and format version (e.g., `4.2`) |
| `category_id` | Unique integer ID for this category node |
| `parent_id` | ID of the parent category (`0` = root/top-level) |
| `category_name` | Display name shown in the labware browser tree |
| `icon_bitmap` | Bitmap filename from `BITMAPS/` folder (usually `default.bmp`) |

**Example entries:**

```
40006                                                    ← next ID counter
VersionGUID{439761C3-4DCB-407a-87A2-FEE4C9E0D27D},4.2   ← version header
1000,0,Plates,default.bmp                                ← root category
1003,1000,96 positions plates,default.bmp                ← child of Plates
1006,1000,Deep well plates,default.bmp                   ← child of Plates
142,0,ML STAR Carriers,default.bmp                       ← root category
144,142,Plate carriers,default.bmp                       ← child of ML STAR Carriers
```

**Key observations:**
- This is a **union** of BaseCategory.dat + ML_STAR-Category.dat + Nimbus-Category.dat + VOV-Category.dat
- The `parent_id = 0` nodes are **top-level** roots in the tree
- Category IDs are not sequential—they span from low numbers (136+) to 40000+ ranges
- The first line is the **next available ID** for generating new categories

---

### BaseCategory.dat (Plates Only)

**Location:** `Labware/BaseCategory.dat`  
**Purpose:** Defines the **base** plate/container categories that are shared across all instrument types. This is the common subset.

**Format:** Identical to Category.dat.

**Content:** Contains only the `1000`-series plate categories and generic categories like `Shakers`, `Agowa`, and `Customized`.

```
1029                                                     ← next ID
VersionGUID{439761C3-4DCB-407a-87A2-FEE4C9E0D27D},4.2
1000,0,Plates,default.bmp
1028,1000,Cell culture,default.bmp
1001,1000,24 positions plates,default.bmp
...
1027,0,Customized,default.bmp
```

This file has **27 entries** — only the plate/generic categories, no instrument-specific hardware.

---

### ML_STAR-Category.dat (Instrument-Specific)

**Location:** `Labware/ML_STAR-Category.dat`  
**Purpose:** Defines categories specific to the **Microlab STAR** instrument — carriers, tips, needles, wash stations, tools, etc.

**ID Ranges:**
- `136–184`: Original ML STAR categories
- `20000–20012`: Extended categories (384 heads, nano pipettor, AutoLys, VacuTube, etc.)

**Example categories:**

| ID | Parent | Name |
|----|--------|------|
| 142 | 0 | ML STAR Carriers |
| 144 | 142 | Plate carriers |
| 146 | 142 | Sample carriers |
| 151 | 142 | Tip carriers 96 |
| 165 | 0 | ML STAR Tips |
| 170 | 165 | 10ul Low Volume Tips |
| 167 | 0 | ML STAR Needles |
| 137 | 0 | ML STAR Wash Stations |
| 168 | 0 | ML STAR Wastes |

---

### Nimbus-Category.dat

**Location:** `Labware/Nimbus-Category.dat`  
**Purpose:** Defines categories for the **Nimbus** instrument platform.

**ID Range:** `30001–30017`

**Notable:** This file does **not** include the VersionGUID header line — it starts directly with the next-ID counter and category entries.

**Example categories:**

| ID | Parent | Name |
|----|--------|------|
| 30001 | 0 | Nimbus |
| 30002 | 30001 | Nimbus Pedestals |
| 30003 | 30001 | Nimbus Tip Racks |
| 30015 | 30001 | HD Carriers |
| 30016 | 30001 | Waste Options |

---

### VOV-Category.dat (Vantage)

**Location:** `Labware/VOV-Category.dat`  
**Purpose:** Defines categories for the **VANTAGE** instrument platform.

**ID Range:** `40000–40005`

**Categories:**

| ID | Parent | Name |
|----|--------|------|
| 40000 | 0 | VANTAGE |
| 40001 | 40000 | Waste Solutions |
| 40002 | 40000 | QCG |
| 40003 | 40000 | Teaching Needles |
| 40004 | 40000 | Verification |
| 40005 | 40000 | Maintenance |

---

### Index.dat (Labware-to-Category Mapping)

**Location:** `Labware/Index.dat`  
**Purpose:** The central index that maps individual labware files to one or more category IDs. This is what the VENUS labware browser uses to populate each category node with its labware items.

**Format:**

```
<category_id>,<display_name>,<description>,<filename>,<relative_path>
```

**Field Definitions:**

| Field | Description |
|-------|-------------|
| `category_id` | The category ID this labware belongs to (from Category.dat) |
| `display_name` | Optional human-readable name (can be empty) |
| `description` | Optional description text (can be empty). Commas in descriptions are escaped with `\,` |
| `filename` | The labware filename (e.g., `Ham_96_DW.rck`) |
| `relative_path` | Path relative to the `Labware/` root (using `\\` separators) |

**Key behaviors:**
- A single labware file can appear in **multiple categories** by having multiple rows with different `category_id` values
- When `display_name` and `description` are empty, they appear as `,,` (adjacent commas)
- The file has **694 lines** in total

**Example:**

```
1019,,,Ham_96_DW.rck,HAMILTON\\Ham_96_DW.rck         ← In "Hamilton" vendor category
1006,,,Ham_96_DW.rck,HAMILTON\\Ham_96_DW.rck         ← Also in "Deep well plates"
1003,,,Ham_96_DW.rck,HAMILTON\\Ham_96_DW.rck         ← Also in "96 positions plates"
```

This means the Hamilton 96 deep well plate appears under three different category tree nodes simultaneously.

---

## Labware.json (Installer Manifest)

**Location:** `Labware/Labware.json`  
**Purpose:** The master manifest used by the VENUS **installer** to determine what gets deployed, where it goes, and how it appears in the installation UI.  
**Size:** 22,721 lines

### Schema

```json
{
  "Name": "Labware",
  "Folders": [
    {
      "Name": "<Category Name>",
      "Folders": [ /* nested sub-categories */ ],
      "Labware": [
        {
          "DisplayName": "<shown in installer UI>",
          "SourcePath": "<path in install media>",
          "DestinationPath": "<path in installed system>",
          "Instruments": [ "<instrument_type>", ... ],
          "DependencyID": <integer>,
          "Recommended": <boolean>,
          "Mandatory": <boolean>,
          "ShowInInstaller": <boolean>
        }
      ]
    }
  ]
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `DisplayName` | string | Name shown in installer UI. Empty string `""` means the file is a silent dependency (installed but not listed). |
| `SourcePath` | string | Relative path in the installation media package |
| `DestinationPath` | string | Relative path where the file is deployed on the target system (under `C:\Program Files (x86)\Hamilton\`) |
| `Instruments` | array | Which instruments this labware is compatible with |
| `DependencyID` | integer | Groups related files together — all files with the same DependencyID are installed/uninstalled as a unit |
| `Recommended` | boolean | `true` = pre-selected for installation by default |
| `Mandatory` | boolean | `true` = cannot be deselected; always installed |
| `ShowInInstaller` | boolean | **Visibility flag** — `true` shows the item in the installer UI with its DisplayName; `false` hides it (installed silently as a dependency) |

### Instrument Types

| Value | Instrument |
|-------|-----------|
| `ML_STAR` | Microlab STAR |
| `Vantage` | Hamilton VANTAGE |
| `Nimbus96` | Nimbus 96-channel |
| `NimbusCommon` | Common Nimbus components |
| `Vector` | Hamilton Vector |

### DependencyID Grouping

The `DependencyID` is a critical concept. All labware entries sharing the same `DependencyID` form a **dependency group**. When a user selects one item in the group via the installer, all items in that group are installed together.

**Typical pattern:** A labware definition consists of multiple files:
- One `.rck` file (rack definition) — gets `ShowInInstaller: true` and a `DisplayName`
- One `.ctr` file (container definition) — gets `ShowInInstaller: false`
- One `.png` file (image) — gets `ShowInInstaller: false`
- One `.bmp` file (bitmap) — gets `ShowInInstaller: false`

All share the same `DependencyID`, so selecting the rack installs everything.

**Statistics:**
- **1,367** entries have `ShowInInstaller: true`
- **858** entries have `ShowInInstaller: false` (silent dependencies)
- **8** entries have `Mandatory: true` (Hamilton cell culture plates)
- DependencyID values range from 0 to 549+ (with some gaps)

### Top-Level Folder Hierarchy in Labware.json

```
Labware
├── Carriers
│   ├── Multiflex carriers
│   ├── Nimbus
│   ├── Plate carriers
│   ├── Reagent carriers
│   ├── Temperature controlled carriers
│   └── Tip carriers
│       ├── 10 uL
│       ├── 1000 uL
│       ├── 30 uL
│       ├── 300 uL
│       ├── 50 uL
│       └── Nimbus
├── Nimbus
│   └── Toolbox
├── Plates
│   ├── 6 positions
│   ├── 12 positions
│   ├── 24 positions
│   ├── 48 positions
│   ├── 96 positions
│   ├── 384 positions
│   ├── 1536 positions
│   ├── Containers
│   └── Filter
├── Reagent Reservoirs
│   ├── 20 mL
│   ├── 60 mL
│   ├── 120 mL
│   ├── 200 mL
│   └── Nimbus
├── Sample Tube Racks
│   ├── 12 positions
│   ├── 16 positions
│   ├── 24 positions
│   ├── 32 positions
│   └── Nimbus
├── Specialized
│   ├── AutoLys
│   ├── EntryExit
│   └── Vacuum (BVS, NVS, VacuTube)
├── Tips
│   ├── 1000 uL
│   ├── 30 uL
│   ├── 300 uL
│   ├── 5 mL
│   ├── 50 uL
│   ├── Needles
│   ├── Nimbus
│   └── WideBore
├── Tools
│   ├── Calibration
│   ├── CO-RE
│   ├── HHS
│   └── Service
├── Wash stations
│   ├── 384
│   ├── 96
│   ├── CR
│   └── DC
└── Waste
    ├── Nimbus
    ├── STAR
    └── Vantage
```

---

## UserSelectedLabware.txt

**Location:** `Labware/UserSelectedLabware.txt`  
**Purpose:** A flat-file list of **absolute Windows paths** to every labware file the user selected during installation. Used by the VENUS system to know which labware is available.  
**Size:** 2,138 lines

**Format:** One absolute Windows path per line:

```
C:\Program Files (x86)\Hamilton\Labware\ML_STAR\DECK-ADAPTOR-TEMPLATES\PLT_DAT_L10_960_A01.tml
C:\Program Files (x86)\Hamilton\Labware\ML_STAR\MFXCreation\Base - 3 Position (Portrait).x
C:\Program Files (x86)\Hamilton\Labware\ML_STAR\MFXCreation\Container - ABI Tube 5ml.ctr
...
```

**Key points:**
- Paths use Windows format (`C:\Program Files (x86)\Hamilton\Labware\...`)
- Includes ALL file types: `.tml`, `.rck`, `.ctr`, `.x`, `.PNG`, `.png`, `.bmp`
- This list is what makes labware "installed" vs. "not installed" on a system
- Editing this file programmatically can "install" or "uninstall" labware

---

## Labware File Formats

### .rck Files (Rack Definitions)

**Purpose:** Define a physical rack/plate — its dimensions, well layout, and which container type (.ctr) it uses.  
**DataDef type:** `RECTRACK`

**Example (`Ham_96_DW_L.rck`):**

```
HxCfgFile,2;

ConfigIsValid,Y;

DataDef,RECTRACK,3,default,
{
BackgrndClr, "16777215",
Barcode.Value, "",
Bitmap, "bitmaps\\dw96_l.bmp",
BndryX, "14",
BndryY, "11.5",
CategoryCnt, "0",
Cntr.1.base, "3.6",
Cntr.1.file, "hamilton\\Ham_96_DW.ctr",
Cntr.1.offsetx, "0",
Cntr.1.offsety, "0",
Columns, "12",
ConnectedCtr, "0",
DataType, "1",
Description, "",
Dim.Dx, "127",
Dim.Dy, "86",
Dim.Dz, "41",
Dx, "9",
Dy, "9",
Options, "0",
ReadOnly, "1",
Rows, "8",
Shape, "1",
SingleCntr, "1",
StackHt, "39",
Visible, "0"
};
```

**Key fields:**

| Field | Description |
|-------|-------------|
| `Bitmap` | Relative path to the display bitmap |
| `CategoryCnt` | Number of embedded category references (can be `"0"`) |
| `Category.N.Id` | Embedded category ID (if `CategoryCnt > 0`) |
| `Cntr.1.file` | Path to the container file (.ctr) this rack uses |
| `Cntr.1.base` | Z-offset from rack base to container bottom (mm) |
| `Columns` / `Rows` | Well grid dimensions |
| `Dim.Dx/Dy/Dz` | Physical dimensions in mm |
| `Dx` / `Dy` | Well-to-well spacing in mm |
| `DataType` | `0` = portrait, `1` = landscape |
| `ReadOnly` | `"1"` = locked against editing in VENUS GUI |
| `Visible` | **Visibility flag** — `"0"` = visible, `"1"` = hidden (counterintuitive!) |
| `StackHt` | Height of plate when stacked (mm) |
| `Description` | Text description of the labware |

**Embedded categories vs Index.dat:**
- Some .rck files have `CategoryCnt > 0` with `Category.0.Id` fields — these embed their category assignment directly
- The `Index.dat` file provides a **second mechanism** for category assignment
- Both systems work together; Index.dat acts as the master lookup

---

### .ctr Files (Container Definitions)

**Purpose:** Define the geometry of an individual well/container — shape, depth, volume equation.  
**DataDef type:** `CONTAINER`

**Example (`Ham_96_DW.ctr`):**

```
HxCfgFile,2;

ConfigIsValid,Y;

DataDef,CONTAINER,3,default,
{
1.DX, "0",
1.DY, "0",
1.DZ, "7",
1.EqnOfVol, "h*38.4845",
1.Max, "37.4",
1.Min, "0.9",
1.Shape, "0",
2.DX, "0",
2.DY, "0",
2.DZ, "6.5",
2.EqnOfVol, "h*h*(10.2102 - 1.0472*h)",
2.Max, "0.9",
2.Min, "0",
2.Shape, "4",
BaseMM, "1",
CategoryCnt, "0",
Clearance, "42",
Depth, "37.4",
Segments, "2",
Shape, "0",
Visible, "0",
cLLD, "1"
};
```

**Key fields:**

| Field | Description |
|-------|-------------|
| `Segments` | Number of geometric segments describing the well shape |
| `N.Shape` | Shape of segment N: `0`=cylinder, `1`=rectangle, `4`=sphere/cone |
| `N.DX/DY/DZ` | Dimensions of segment N |
| `N.EqnOfVol` | Volume equation as a function of `h` (height in mm) |
| `N.Max/Min` | Height range for this segment (mm) |
| `Depth` | Total well depth (mm) |
| `Clearance` | Clearance height above well (mm) |
| `BaseMM` | Base thickness (mm) |
| `cLLD` | Capacitive Liquid Level Detection: `"1"` = enabled |
| `Visible` | `"0"` = visible |

---

### .tml Files (Template/Carrier Definitions)

**Purpose:** Define carrier templates that hold multiple racks/plates at defined positions (sites).  
**DataDef type:** `TEMPLATE`

**Example (abbreviated `PLT_CAR_L5MD_A00.tml`):**

```
HxCfgFile,2;

ConfigIsValid,Y;

DataDef,TEMPLATE,1,default,
{
3DModel, "ML_STAR\\PLT_CAR_L5MD_A00.hxx",
Category.0.Id, "144",
CategoryCnt, "1",
Description, "Carrier for 5 96/384-Well Plates",
Dim.Dx, "135",
Dim.Dy, "497",
Dim.Dz, "130",
Property.5, "MlStarCarIsAutoLoad",
PropertyValue.5, "1",
Property.6, "MlStarCarIsLoadable",
PropertyValue.6, "1",
Site.1.Dx, "127",
Site.1.Dy, "86",
Site.1.Label, "1",
Site.1.Visible, "1",
Site.1.X, "4",
Site.1.Y, "200.5",
Site.1.Z, "111.75",
...
};
```

**Key fields:**

| Field | Description |
|-------|-------------|
| `3DModel` | Path to 3D model file (.hxx) |
| `Category.N.Id` | Category ID for this carrier |
| `CategoryCnt` | Number of categories assigned |
| `Site.N.*` | Defines position N on the carrier where a rack can be placed |
| `Site.N.Visible` | `"1"` = this site is visible |
| `Site.N.X/Y/Z` | Position coordinates of this site (mm) |
| `MlStarCarIsAutoLoad` | Whether the carrier supports autoloading |
| `MlStarCarIsLoadable` | Whether it can be loaded to the deck |
| `MlStarCarLabelName` | Carrier name for barcode label |

---

## Visibility Flags

There are **multiple independent visibility systems** operating at different levels:

### 1. Labware.json `ShowInInstaller` (Installer UI Visibility)

```json
"ShowInInstaller": true   // Shown in the VENUS installer selection UI
"ShowInInstaller": false  // Hidden; installed silently when its DependencyID group is selected
```

- Controls whether the labware file appears as a selectable checkbox during installation
- Files with `ShowInInstaller: false` are typically supporting files (.ctr, .png, .bmp) that get pulled in by their DependencyID group

### 2. Labware.json `Recommended` (Default Selection)

```json
"Recommended": true   // Pre-checked in installer by default
"Recommended": false  // Not pre-checked; user must manually select
```

### 3. Labware.json `Mandatory` (Forced Installation)

```json
"Mandatory": true   // Cannot be deselected; always installed
"Mandatory": false  // User can choose to exclude
```

Only **8 files** are mandatory — all related to Hamilton cell culture plates (6-well and 24-well).

### 4. .rck / .ctr / .tml `Visible` Field (Runtime Visibility)

```
Visible, "0"   // ← Actually means VISIBLE (shown in labware browser)
Visible, "1"   // ← Actually means HIDDEN (not shown to user)
```

> **WARNING:** The `Visible` field is **counterintuitive** — `"0"` means visible and `"1"` means hidden. This is a Hamilton-specific convention.

This controls whether the labware appears in the Method Editor's labware browser during method development.

### 5. .tml Site Visibility (`Site.N.Visible`)

```
Site.1.Visible, "1"   // This site position on the carrier is visible
Site.1.Visible, "0"   // This site position is hidden
```

This controls whether individual positions on a carrier template are shown.

### 6. `ReadOnly` Flag

```
ReadOnly, "1"   // File cannot be modified through the VENUS GUI
ReadOnly, "0"   // File can be modified by users
```

Standard Hamilton-provided labware is always `ReadOnly, "1"`.

---

## Category ID System (Tree Structure)

Categories form a **tree** through the `parent_id` field. When `parent_id = 0`, the category is a top-level root.

### ID Range Conventions

| Range | Purpose |
|-------|---------|
| 136–184 | ML STAR instrument categories |
| 1000–1029 | Plate/container categories (BaseCategory.dat) |
| 20000–20012 | Extended ML STAR categories |
| 30001–30017 | Nimbus instrument categories |
| 40000–40006 | Vantage instrument categories |

### Multi-Category Assignment

A single piece of labware can belong to **multiple categories**. This is achieved by:

1. **Multiple rows in Index.dat** with different `category_id` values pointing to the same file
2. **Embedded `Category.N.Id` fields** in the .rck/.tml file itself

**Example:** `Ham_96_DW.rck` appears under:
- `1019` (Hamilton vendor)
- `1006` (Deep well plates)
- `1003` (96 positions plates)

---

## How Categorization Works End-to-End

### Installation Flow

```
Labware.json                          UserSelectedLabware.txt
    │                                         │
    │  Installer reads manifest               │  Records all
    │  Shows items with                       │  selected files
    │  ShowInInstaller=true                   │
    │  Groups by DependencyID                 │
    ▼                                         ▼
┌──────────────┐                    ┌──────────────────┐
│ Install UI   │───user selects───▶ │ Deployed Files   │
│ (tree view)  │                    │ (.rck/.ctr/.tml) │
└──────────────┘                    └──────────────────┘
```

### Runtime Category Resolution

```
Category.dat                    Index.dat                .rck/.tml files
    │                              │                         │
    │  Defines tree               │  Maps files             │  May embed
    │  structure                  │  to categories          │  Category.N.Id
    │                              │                         │
    ▼                              ▼                         ▼
┌──────────────────────────────────────────────────────────────┐
│                  VENUS Method Editor                         │
│                  Labware Browser Tree                        │
│                                                              │
│  Plates                                                      │
│  ├── 96 positions plates                                     │
│  │   ├── Ham_96_DW.rck                                      │
│  │   └── Cos_96_Fl.rck                                      │
│  └── Deep well plates                                        │
│      └── Ham_96_DW.rck  ← same file, two categories         │
│                                                              │
│  ML STAR Carriers                                            │
│  └── Plate carriers                                          │
│      └── PLT_CAR_L5MD_A00.tml                               │
└──────────────────────────────────────────────────────────────┘
```

---

## Programmatic Editing Guide

### Adding a New Category

**Files to modify:** `Category.dat` (and optionally the instrument-specific `.dat` file)

**Steps:**

1. Read the first line of `Category.dat` to get the current next-available ID
2. Append a new category line
3. Increment the first line

**Example — Add "Custom Plates" under "Plates" (ID 1000):**

```python
import re

def add_category(dat_file, parent_id, name, bitmap="default.bmp"):
    with open(dat_file, 'r') as f:
        lines = f.readlines()
    
    # First line is the next available ID
    next_id = int(lines[0].strip())
    
    # Create new category line
    new_line = f"{next_id},{parent_id},{name},{bitmap}\n"
    
    # Update the next-ID counter
    lines[0] = f"{next_id + 1}\n"
    
    # Append the new category
    lines.append(new_line)
    
    with open(dat_file, 'w') as f:
        f.writelines(lines)
    
    return next_id
```

> **Important:** If you add to an instrument-specific file (e.g., `ML_STAR-Category.dat`), you must also add it to the master `Category.dat` with the **same ID**.

---

### Adding Labware to a Category

**File to modify:** `Index.dat`

**Steps:**

1. Create a new line with the target `category_id`, optional display name/description, filename, and relative path

**Example — Add a custom rack to category 1003 (96 positions plates):**

```python
def add_to_index(index_file, category_id, filename, rel_path, 
                 display_name="", description=""):
    entry = f"{category_id},{display_name},{description},{filename},{rel_path}\n"
    
    with open(index_file, 'a') as f:
        f.write(entry)
```

**Usage:**

```python
add_to_index(
    "Index.dat",
    category_id=1003,
    filename="MyCustomPlate.rck",
    rel_path="CUSTOM\\MyCustomPlate.rck",
    display_name="My Custom 96-Well Plate",
    description="Custom plate with round bottom wells"
)
```

To add the same labware to multiple categories, simply call this multiple times with different `category_id` values.

---

### Modifying Visibility

#### Hide a labware item from the labware browser

Edit the `.rck` or `.tml` file — change the `Visible` field:

```python
def set_labware_visibility(filepath, visible=True):
    """Set visibility in a .rck/.ctr/.tml file.
    Note: Visible='0' means VISIBLE, '1' means HIDDEN (Hamilton convention)
    """
    with open(filepath, 'r') as f:
        content = f.read()
    
    old_val = '"1"' if visible else '"0"'
    new_val = '"0"' if visible else '"1"'
    
    content = re.sub(
        r'(Visible,\s*)"[01]"',
        rf'\g<1>{new_val}',
        content
    )
    
    with open(filepath, 'w') as f:
        f.write(content)
```

#### Control installer visibility

Edit `Labware.json`:

```python
import json

def set_installer_visibility(json_file, source_path, show=True):
    with open(json_file, 'r') as f:
        data = json.load(f)
    
    def walk(node):
        if 'Labware' in node:
            for item in node['Labware']:
                if item['SourcePath'] == source_path:
                    item['ShowInInstaller'] = show
                    return True
        if 'Folders' in node:
            for folder in node['Folders']:
                if walk(folder):
                    return True
        return False
    
    walk(data)
    
    with open(json_file, 'w') as f:
        json.dump(data, f, indent=2)
```

---

### Registering Labware in the Installer

To make new labware appear in the VENUS installer, add entries to `Labware.json`:

```python
new_entry = {
    "DisplayName": "My Custom 96-Well Plate",
    "SourcePath": "Labware\\Plates\\96 positions\\MyCustomPlate.rck",
    "DestinationPath": "Labware\\CUSTOM\\MyCustomPlate.rck",
    "Instruments": ["ML_STAR", "Vantage"],
    "DependencyID": 999,          # Use an unused DependencyID
    "Recommended": True,
    "Mandatory": False,
    "ShowInInstaller": True
}

# Also add the .ctr file as a hidden dependency
ctr_entry = {
    "DisplayName": "",
    "SourcePath": "Labware\\Plates\\96 positions\\MyCustomPlate.ctr",
    "DestinationPath": "Labware\\CUSTOM\\MyCustomPlate.ctr",
    "Instruments": ["ML_STAR", "Vantage"],
    "DependencyID": 999,          # Same DependencyID groups them
    "Recommended": True,
    "Mandatory": False,
    "ShowInInstaller": False       # Hidden from UI, installed as dependency
}
```

---

### Embedding Categories in Labware Files

You can embed category IDs directly in `.rck` and `.tml` files:

```python
def embed_categories(filepath, category_ids):
    """Embed category IDs into a .rck or .tml file."""
    with open(filepath, 'r') as f:
        content = f.read()
    
    # Remove existing category entries
    content = re.sub(r'Category\.\d+\.Id,\s*"\d+",?\n', '', content)
    
    # Update CategoryCnt
    content = re.sub(
        r'CategoryCnt,\s*"\d+"',
        f'CategoryCnt, "{len(category_ids)}"',
        content
    )
    
    # Add new category entries after CategoryCnt line
    cat_lines = ""
    for i, cat_id in enumerate(category_ids):
        cat_lines += f'Category.{i}.Id, "{cat_id}",\n'
    
    content = re.sub(
        r'(CategoryCnt,\s*"\d+",?\n)',
        rf'\1{cat_lines}',
        content
    )
    
    with open(filepath, 'w') as f:
        f.write(content)
```

---

## Complete Category Tree Reference

### Plates (Base Categories)

```
1000  Plates (root)
├── 1028  Cell culture
├── 1022  12 positions plates
├── 1001  24 positions plates
├── 1002  48 positions plates
├── 1003  96 positions plates
├── 1004  384 positions plates
├── 1005  1536 positions plates
├── 1006  Deep well plates
├── 1008  Reagent plates
├── 1009  Filter plates
├── 1010  PCR plates
├── 1021  Temperatured plates
├── 1011  Plates with special shape
├── 1015  Corning-Costar
├── 1016  Dynex
├── 1025  Greiner
├── 1019  Hamilton
├── 1020  Macherey-Nagel
├── 1012  Nunc
├── 1023  Polyfiltronic
└── 1024  Qiagen
```

### ML STAR Categories

```
142  ML STAR Carriers (root)
├── 144  Plate carriers
├── 146  Sample carriers
│   ├── 147  12 positions
│   ├── 148  16 positions
│   ├── 149  24 positions
│   ├── 150  32 positions
│   ├── 177  20 positions (12 channel)
│   └── 178  24 positions (12 channel)
├── 145  Reagent carriers
├── 152  Stack carriers
├── 153  Special carriers
├── 184  Multiflex carriers
├── 20007  Tip carriers 24
├── 151  Tip carriers 96
└── 20004  Tip carriers 384

165  ML STAR Tips (root)
├── 170  10ul Low Volume Tips
├── 20005  50ul Tips
├── 172  300ul Standard Volume Tips
├── 173  1000ul High Volume Tips
├── 20006  5ml Channel tips
├── 20001  384 CO-RE head tips
├── 20008  Piercing tips
└── 20009  SLIM tips

167  ML STAR Needles (root)
├── 171  300ul Needles
└── 175  1000ul Needles

137  ML STAR Wash Stations (root)
├── 180  CR wash station
├── 183  Third generation wash station
├── 181  DC wash station
├── 182  96 CO-RE head wash station
└── 20002  384 CO-RE head wash station

169  ML STAR Tools (root)
136  ML STAR 96 CO-RE head (root)
20000  ML STAR 384 CO-RE head (root)
20003  ML STAR Nano Pipettor (root)
176  ML STAR BVS (root)
168  ML STAR Wastes (root)
20010  ML STAR AutoLys (root)
20011  ML STAR VacuTube (root)

1017  Shakers (root)
└── 1018  ML STAR Carrier

1026  Agowa (root)
1027  Customized (root)
```

### Nimbus Categories

```
30001  Nimbus (root)
├── 30002  Nimbus Pedestals
├── 30003  Nimbus Tip Racks
│   ├── 30009  10uL
│   ├── 30010  50uL
│   ├── 30011  300uL
│   ├── 30012  1mL
│   ├── 30013  5mL
│   └── 30014  384 Tips
├── 30004  CORE-96, 300uL
├── 30005  CORE-96, 1mL
├── 30006  Channels
│   ├── 30007  Nimbus Shift and Scan
│   └── 30008  Nimbus CORE-Tools
├── 30015  HD Carriers
└── 30016  Waste Options
```

### Vantage Categories

```
40000  VANTAGE (root)
├── 40001  Waste Solutions
├── 40002  QCG
├── 40003  Teaching Needles
├── 40004  Verification
└── 40005  Maintenance
```

---

## Checksum / Integrity System

Each `.rck`, `.ctr`, and `.tml` file ends with a **checksum trailer line**:

```
* $$author=ContainerAdministrator$$valid=1$$time=2025-06-21 16:40$$checksum=83649ef4$$length=098$$
```

| Field | Description |
|-------|-------------|
| `author` | User who last modified the file (`ContainerAdministrator` = Hamilton default) |
| `valid` | Validity flag (`1` = valid) |
| `time` | Last modification timestamp |
| `checksum` | CRC32 or similar hash of the file content |
| `length` | Length parameter (appears to be fixed at `098`) |

> **WARNING:** If you modify labware files programmatically, the checksum will become invalid. VENUS may reject files with invalid checksums. You may need to:
> 1. Recalculate the checksum (algorithm not publicly documented; likely CRC32 of content before the trailer)
> 2. Use the Hamilton Labware Editor to re-save the file (which regenerates the checksum)
> 3. Remove the `ReadOnly` flag first if editing via the GUI

---

## Python Utility Examples

### Parse Category.dat into a Dictionary

```python
def parse_category_dat(filepath):
    """Parse a Category.dat file into a dict of {id: (parent_id, name, bitmap)}"""
    categories = {}
    with open(filepath, 'r', encoding='utf-8') as f:
        lines = f.readlines()
    
    next_id = int(lines[0].strip())
    
    for line in lines[1:]:
        line = line.strip()
        if not line or line.startswith('VersionGUID'):
            continue
        parts = line.split(',', 3)
        if len(parts) >= 3:
            cat_id = int(parts[0])
            parent_id = int(parts[1])
            name = parts[2].strip()
            bitmap = parts[3].strip() if len(parts) > 3 else 'default.bmp'
            categories[cat_id] = {
                'parent_id': parent_id,
                'name': name,
                'bitmap': bitmap
            }
    
    return next_id, categories
```

### Parse Index.dat

```python
import csv

def parse_index_dat(filepath):
    """Parse Index.dat into a list of mappings."""
    entries = []
    with open(filepath, 'r', encoding='utf-8') as f:
        for line in f:
            line = line.strip()
            if not line:
                continue
            # Handle escaped commas in descriptions
            # Format: category_id,display_name,description,filename,path
            parts = line.split(',')
            
            # Rejoin parts that were escaped with \,
            merged = []
            for p in parts:
                if merged and merged[-1].endswith('\\'):
                    merged[-1] = merged[-1][:-1] + ',' + p
                else:
                    merged.append(p)
            
            if len(merged) >= 5:
                entries.append({
                    'category_id': int(merged[0]),
                    'display_name': merged[1],
                    'description': merged[2],
                    'filename': merged[3],
                    'path': merged[4]
                })
    
    return entries
```

### Build Full Category Tree

```python
def build_tree(categories):
    """Build a nested tree from a flat category dict."""
    tree = {}
    for cat_id, info in categories.items():
        info['children'] = []
        tree[cat_id] = info
    
    roots = []
    for cat_id, info in tree.items():
        parent = info['parent_id']
        if parent == 0:
            roots.append(cat_id)
        elif parent in tree:
            tree[parent]['children'].append(cat_id)
    
    return roots, tree


def print_tree(roots, tree, indent=0):
    """Pretty-print the category tree."""
    for root_id in sorted(roots):
        node = tree[root_id]
        print("  " * indent + f"{root_id}  {node['name']}")
        print_tree(node['children'], tree, indent + 1)
```

### Full Workflow: Add Custom Labware with Category

```python
import os, json, re

LABWARE_DIR = r"C:\Program Files (x86)\Hamilton\Labware"

def add_custom_labware(
    rck_filename,
    ctr_filename, 
    vendor_folder,
    category_ids,
    display_name,
    description=""
):
    """
    Complete workflow to programmatically register custom labware.
    
    1. Copy .rck and .ctr files to vendor folder
    2. Add entries to Index.dat for each category
    3. Add to UserSelectedLabware.txt
    4. Optionally embed categories in .rck file
    """
    
    # --- Step 1: Index.dat entries ---
    index_path = os.path.join(LABWARE_DIR, "Index.dat")
    with open(index_path, 'a') as f:
        for cat_id in category_ids:
            rel_path = f"{vendor_folder}\\\\{rck_filename}"
            escaped_desc = description.replace(',', '\\,')
            f.write(f"{cat_id},{display_name},{escaped_desc},{rck_filename},{rel_path}\n")
    
    # --- Step 2: UserSelectedLabware.txt ---
    user_file = os.path.join(LABWARE_DIR, "UserSelectedLabware.txt")
    abs_rck = os.path.join(LABWARE_DIR, vendor_folder, rck_filename)
    abs_ctr = os.path.join(LABWARE_DIR, vendor_folder, ctr_filename)
    
    with open(user_file, 'a') as f:
        f.write(abs_rck + "\n")
        f.write(abs_ctr + "\n")
    
    print(f"Registered {rck_filename} in {len(category_ids)} categories")
    print(f"Added to UserSelectedLabware.txt")

# Usage:
add_custom_labware(
    rck_filename="MyLab_96_Custom.rck",
    ctr_filename="MyLab_96_Custom.ctr",
    vendor_folder="CUSTOM",
    category_ids=[1003, 1006, 1027],   # 96-well, deep well, customized
    display_name="My Custom 96-Well Deep Well Plate",
    description="Custom deep well plate with 1.5mL volume"
)
```

---

## Summary of Files Required for Categorization

| File | Required | Purpose | Edit for... |
|------|----------|---------|-------------|
| `Category.dat` | Yes | Master category tree | Adding/renaming/removing categories |
| `BaseCategory.dat` | Yes | Base plate categories | Adding plate-type categories |
| `ML_STAR-Category.dat` | Per instrument | ML STAR categories | Adding STAR-specific categories |
| `Nimbus-Category.dat` | Per instrument | Nimbus categories | Adding Nimbus-specific categories |
| `VOV-Category.dat` | Per instrument | Vantage categories | Adding Vantage-specific categories |
| `Index.dat` | Yes | File→category mapping | Assigning labware to categories |
| `Labware.json` | For installer | Installer manifest | Controlling installer behavior |
| `UserSelectedLabware.txt` | Yes | Installed file list | Registering "installed" labware |
| `.rck` files | Yes | Rack definitions | Embedded categories, visibility |
| `.ctr` files | Yes | Container definitions | Well geometry |
| `.tml` files | For carriers | Carrier templates | Carrier categories, site visibility |

---

*Documentation generated from analysis of VENUS 6.3.2 (build 1485) installation media.*
