# .med File Text Format Analysis
## For Generating Valid .med Files from .hsl Files

---

## 1. FILE STRUCTURE OVERVIEW

A `.med` file is a Hamilton VENUS method file stored in Hamilton's proprietary `HxCfgFile` binary format.
It can be converted to/from text using `HxCfgFilConverter.exe`:

```
HxCfgFilConverter.exe /t file.med   # binary → text
HxCfgFilConverter.exe /b file.med   # text → binary  (CONFIRMED WORKING!)
```

The text format consists of these sections:

```
HxCfgFile,3;                          ← Format version header
ConfigIsValid,Y;                      ← Validity flag
DataDef,ActivityData,1,ActivityData,{...}     ← Visual flowchart (MFC CArchive binary, base64-encoded)
DataDef,HxPars,3,<GUID>,[...]        ← Step data (one per method step, GUID-keyed)
DataDef,HxPars,3,HxMetEdData,[...]   ← Method editor metadata
DataDef,HxPars,3,HxMetEd_MainDefinition,[...] ← Main method flow definition
DataDef,HxPars,3,HxMetEd_Outlining,[...]      ← Outlining state
DataDef,HxPars,3,HxMetEd_Submethods,[...]     ← Sub-methods (incl. OnAbort)
* $$author=<user>$$valid=<0|1>$$time=<timestamp>$$checksum=<hex>$$length=<n>$$  ← Footer/checksum
```

---

## 2. COMPLETE METHOD1.MED (EMPTY/MINIMAL METHOD)

Lines 2-87 of `all_converted_output.txt`:

```
HxCfgFile,3;

ConfigIsValid,Y;

DataDef,ActivityData,1,ActivityData,
{
ActivityDocument, "<base64 blob - 10276 chars, decodes to 7707 bytes>"
};

DataDef,HxPars,3,HxMetEdData,
[
"1Version",
"6.2.2.4006",
"3-533725180",
"1",
"3-533725181",
"1045",
"(-533725182",
"3SchedCompCmd",
"1",
"3CustomDialogCompCmd",
"1",
"3MultiPipCompCmd",
"1",
"3GRUCompCmd",
"1",
")",
")"
];

DataDef,HxPars,3,HxMetEd_MainDefinition,
[
"3-533725173",
"3",
"(-533725157",
"(-533725169",
")",
"1-533725170",
"",
"3-533725171",
"0",
"1-533725161",
"main",
"3-533725172",
"1",
")",
")"
];

DataDef,HxPars,3,HxMetEd_Outlining,
[
")"
];

DataDef,HxPars,3,HxMetEd_Submethods,
[
"(-533725162",
"(0",
"(-533725169",
")",
"1-533725170",
"",
"3-533725171",
"0",
"1-533725161",
"OnAbort",
"3-533725172",
"1",
")",
")",
"3-533725173",
"4",
"6-533725154",
"0",
"6-533725155",
"0",
"6-533725156",
"0",
"1-533725158",
"",
"1-533725160",
"",
")"
];

* $$author=admin$$valid=0$$time=2026-02-28 17:34$$checksum=4252cf51$$length=081$$
```

### Key observations for Method1 (empty method):
- **HxMetEdData**: Version "6.2.2.4006", enables SchedCompCmd, CustomDialogCompCmd, MultiPipCompCmd, GRUCompCmd
- **HxMetEd_MainDefinition**: Defines `main` method with no steps
- **HxMetEd_Submethods**: Only has `OnAbort` handler
- **No GUID sections**: No step data at all
- **ActivityData**: Contains only Start→End flowchart visual (see Section 4)

---

## 3. COMPLETE EXAMPLE_HSL.MED (METHOD WITH MANY STEPS)

Lines 90-1669 of `all_converted_output.txt`.

### Structural sections:

**Header:**
```
HxCfgFile,3;
ConfigIsValid,Y;
```

**ActivityData:** Same structure as Method1 (Start, End, connecting line), but with different printer DEVMODE (Brother HL-1850/1870N vs Microsoft Print to PDF) and different 4-byte node IDs.

**Step data sections (GUID-keyed DataDef blocks):**

| GUID | Step Type | Description |
|------|-----------|-------------|
| `13b5742d_0ef2_4f46_...` | Comment | "Functions" section header |
| `171b3a55_897f_4107_...` | Function Call | `Util2::Debug::TraceArray` |
| `1970ea76_a3f4_43ff_...` | Comment | "GetRemaining Sequence Positions" |
| `2106bb58_732a_4986_...` | Comment | "If Statement" |
| `24b083b1_6de6_4d0f_...` | Comment | "String concatenations" |
| `26704152_987b_419c_...` | User Input | InputValue dialog |
| `2da422aa_c176_4b61_...` | Comment | "Trace Array" |
| `36874172_8299_448c_...` | Comment | "Calculations and Traces" |
| `41daeba1_2b4e_4faa_...` | Loop (For) | 5 iterations, loopCounter1 |
| `486f6478_8f82_47ab_...` | Loop (For) | 10 iterations, loopCounter1 |
| `4e43a9ca_d08d_4784_...` | Comment | "Populate and Trace an Array" |
| `4f2a058f_ceee_446e_...` | Comment | Method description |
| `5194669a_80db_40cf_...` | User Output | Output dialog with timeout |
| `569775cd_70fd_4d1a_...` | Array SetSize | `array1.SetSize(3)` |
| `5a31286d_1a28_416a_...` | Comment | "Looping - While" |
| `5bb64d70_77a8_4140_...` | Comment | "Variable Conversion" |
| `683d2253_00c8_4d08_...` | Comment | "String Parsing" |
| `79304d82_443d_496c_...` | Assignment | `var_int_return = 6` |
| `7e05ca6c_567c_4769_...` | Comment | "If Statement with Message Box" |
| `822014d3_5c1f_42d1_...` | Loop (While) | `while var_int_return == 6` |
| `9c3dd107_acb6_43ed_...` | Assignment | `var_str_LabwareID = "Assay_Plate"` |
| `aadffb3e_494a_4768_...` | Comment | "Looping - For" |
| `ad93ed2c_c8ac_46ab_...` | Assignment | `var1 = 100` |
| `b91563de_73cb_44b9_...` | Comment | "Insert a Comment" |
| `bda3d754_9ac9_49f9_...` | Array AddAsLast | `array1.AddAsLast(loopCounter1)` |
| `c0f54b8f_b4d4_4acd_...` | Assignment | `var2 = 10` |
| `c11e45c5_095c_4a70_...` | Comment | "Set values into an Array" |
| `c71246dd_b823_4974_...` | Assignment | `var_int_Counter = 1` |
| `cc2a974c_c007_4b82_...` | Comment | "If/Else Statement with Message Box" |
| `d2c893b4_3bf5_49fc_...` | Function Call | `Check(InputValue, OutputValue)` |
| `e5ee90a3_1019_489f_...` | Comment | "Parse" |
| `f0011240_0c78_4da9_...` | User Output | Multi-output dialog (Yes/No) |
| `f4a7aa75_0404_4b4e_...` | Function Call | `Check_NestedIF(InputValue, OutputValue)` |
| `fc206dd2_e07e_4342_...` | Array SetSize | `array1.SetSize(0)` |

**HxMetEdData:**
```
Version: 4.4.0.7740
Enabled: CustomDialogCompCmd
Instruments: ML_STAR
```

**HxMetEd_Submethods:**
Defines `Check` and `Check_NestedIF` sub-methods with parameters:
- `iMyInput` (type 1 = integer, direction: in)
- `oMyOutput` (type 3 = string, direction: out)
Plus `OnAbort` handler.

---

## 4. ACTIVITYDATA BINARY ANALYSIS

### Format: MFC CArchive Serialization

The ActivityData blob is serialized using **Microsoft MFC CArchive** (`CObject::Serialize`).
The classes come from **Stingray Objective Diagram (COD)** library, statically linked into `HxMetEd.exe`.

### Binary Structure

```
Bytes 0-1:   UINT16 version = 2
Bytes 2-13:  12 bytes zeros (reserved/padding)
Bytes 14-17: UINT32 page_width = 0x0FA0 (4000)
Bytes 18-21: UINT32 page_height = 0x0FA0 (4000)
Bytes 22-25: UINT32 flags = 0
Bytes 26-29: UINT32 num_children = 7
Byte  30+:   MFC CArchive stream (serialized object graph)
```

### MFC CArchive Class Tag Format

New class introduction:
```
FF FF [schema:UINT16] [nameLen:UINT16] [className:ASCII bytes]
```

Back-reference to previously-seen class:
```
[index:UINT16 with high bit 0x8000 set]
```

### Object Graph (Both Method1 and Example_HSL are IDENTICAL)

Both the empty and populated method contain the exact same ActivityData structure:

| # | Offset | Schema | Class Name | Purpose |
|---|--------|--------|------------|---------|
| 1 | 0x001E | 1 | CODEditProperties | Edit state properties |
| 2 | 0x0097 | 1 | CODDWordProperty | DWORD property |
| 3 | 0x00B9 | 1 | CODBoolProperty | Boolean property |
| 4 | 0x00E8 | 1 | CODStringProperty | String property |
| 5 | 0x0117 | 3 | **CActivitySymbol** | Visual symbol (Start/End circle) |
| 6 | 0x013C | 1 | CODCirclePort | Connection port (circle shape) |
| 7 | 0x018D | 1 | CODFillProperties | Fill color/style |
| 8 | 0x0226 | 0 | CODConnection | Connection endpoint |
| 9 | 0x02F1 | 0 | CODTransform | Position/scale transform |
| 10 | 0x0349 | 2 | **CActivityComponent** | Method step container |
| 11 | 0x03BF | 1 | CODIntProperty | Integer property |
| 12 | 0x0409 | 2 | CODFontProperties | Font (Arial, 10pt) |
| 13 | 0x0476 | 2 | CODLineProperties | Border line style |
| 14 | 0x0661 | 1 | **CActivityLink** | Arrow connecting Start→End |
| 15 | 0x0782 | 1 | CODLineLinkShape | Line shape for the link |
| 16 | 0x079E | 0 | CODArrowEndpoint | Arrow head at line end |

### Key Findings

1. **ActivityData does NOT contain step references** — it only stores the visual flowchart layout
2. Both empty and populated methods have the SAME ActivityData structure: `Start` → arrow → `End`
3. Steps/commands are stored entirely in the GUID-keyed `DataDef,HxPars,3,<GUID>` sections
4. The visual layout never references the GUID step data (the method editor presumably rebuilds the visual at load time)

### Divergence Between Method1 and Example_HSL

- **Common prefix**: 733 bytes (0x2DD) — identical up to an internal node ID
- **Divergence at 0x2DD**: 4-byte unique ID differs (`BE C6 B9 34` vs `3F C2 44 05`)
- **Main size difference**: Printer DEVMODE blob (Microsoft Print to PDF = 4030 bytes larger than Brother HL-1850/1870N)
- **Common suffix**: 3 bytes (trailing data)

### Embedded Data

After the MFC CArchive object graph, the blob contains:
- **Windows DEVMODE structure** for printer settings (contains printer name, paper size, orientation, resolution, etc.)
- **DEVNAMES structure** with driver/device/port strings
- Trailing metrics (page dimensions: 100x100)

---

## 5. HxPars DATA FORMAT

Each step/metadata section uses this format:

```
DataDef,HxPars,3,<key>,
[
"<type_prefix><field_id>",
"<value>",
...
")"
];
```

### Type Prefixes
| Prefix | Type |
|--------|------|
| `1` | String |
| `3` | Integer |
| `6` | Float |
| `(` | Open nested group |
| `)` | Close nested group |

### Field IDs (numeric, likely CRC32 of field names)
| ID | Known Meaning |
|----|---------------|
| `-533725173` | Block type |
| `-533725161` | Method/submethod name |
| `-533725172` | Is system method (1=yes) |
| `-533725170` | Description |
| `-533725171` | ??? |
| `-533725157` | Parameter list container |
| `-533725169` | Parameters |
| `-533725162` | Submethods container |
| `-533921779` | HSL code |
| `-533921780` | Display text |
| `-533921781` | Step type name |
| `-533921782` | Icon filename |
| `-533921767` | Default value |
| `-533921768` | Variable type (0=?, 1=int, 3=string) |
| `-534642683` | Parameter name |
| `-534642677` | Parameter direction/type |
| `-534642685` | Library file path |

### Step Block Structure (BlockData)
Every step has a `(BlockData` section:
```
"(BlockData",
"(1",                              ← block index
"1-533921780",                     ← display text (shown in method editor)
"<display description>",
"1-533921781",                     ← step type name
"<Comment|Assignment|Loop|...>",
"1-533921782",                     ← icon bitmap
"<icon.bmp>",
"1-533921779",                     ← HSL code
"<actual HSL code>",
")",
```

### Common Step Types
| Step Type | Icon | Example HSL |
|-----------|------|-------------|
| Comment | `Comment.bmp` | `MECC::TraceComment(Translate("..."));` |
| Assignment | `Assignment.bmp` | `var1 = 100;` |
| Loop (For) | `Loop.bmp` / `End_Loop.bmp` | `for(loopCounter1 = 0; loopCounter1 < 5;)` |
| Loop (While) | `Loop.bmp` | `while (condition)` |
| User Input | `User_Input.bmp` | `dialog.SetInputField(...)` |
| User Output | `User_Output.bmp` | `dialog.SetOutput(...)` |
| Function Call | `SingleLibFunction.bmp` | `Lib::Function(args)` |
| Submethod Call | `MECCStepSubmethodCall.bmp` | `SubName(args)` |
| Array SetSize | `MECCArrayDeclare.bmp` | `array1.SetSize(n)` |
| Array AddAsLast | `MECCArraySetAt.bmp` | `array1.AddAsLast(val)` |

---

## 6. BINARIES CONTAINING ACTIVITYDATA REFERENCES

| Binary | Contains | Role |
|--------|----------|------|
| **HxMetEd.exe** | ActivityData, ActivityDocument, CActivityComponent, CActivitySymbol, CActivityLink, CODEditProperties, CODComponent, CODModel | **Main method editor** — contains all serialization code (Stingray COD statically linked) |
| HxExecLib.dll | ActivityData | Method execution library |
| HxScheduleView.dll | ActivityData | Schedule viewer |
| Hamilton.WebAPI.Common.dll | ActivityData | Web API |
| Hamilton.WebAPI.TranslatorV1.dll | ActivityData | Web API translator |

---

## 7. STRATEGY FOR GENERATING .MED FILES FROM .HSL

### Approach: Generate text format, then use `HxCfgFilConverter /b` to create binary

**Round-trip test: CONFIRMED WORKING** (text→binary→text produces identical output)

### Steps to generate a valid .med file:

1. **Use a FIXED ActivityData base64 blob** — Since the blob only contains the Start→End flowchart visual (no step references), you can use the exact same blob from Method1 for all generated methods. The method editor will rebuild the visual when opened.

2. **Generate step DataDef blocks** — For each HSL statement, create a GUID-keyed `DataDef,HxPars,3,<guid>` block with:
   - The HSL code in field `-533921779`
   - A display description in field `-533921780`
   - The step type name in field `-533921781`
   - An icon filename in field `-533921782`
   - Variable declarations in `(Variables` section

3. **Generate HxMetEdData** — Version string, enabled component commands

4. **Generate HxMetEd_MainDefinition** — Flow definition referencing step GUIDs

5. **Generate HxMetEd_Submethods** — OnAbort handler + any sub-methods

6. **Generate footer** — `* $$author=...$$checksum=...$$` (checksum algorithm TBD)

7. **Convert to binary**: `HxCfgFilConverter.exe /b output.med`

### Open Questions
- How does `HxMetEd_MainDefinition` reference individual step GUIDs? (Need to examine a method with known step ordering)
- What is the checksum algorithm? (Likely CRC32 of the content)
- Are the negative field IDs stable across versions?
- Can we omit the ActivityData entirely, or does the method editor require it?

---

## 8. FOOTER / CHECKSUM FORMAT

```
* $$author=admin$$valid=0$$time=2026-02-28 17:34$$checksum=4252cf51$$length=081$$
```

| Field | Method1 | Example_HSL |
|-------|---------|-------------|
| author | admin | admin |
| valid | 0 | 0 |
| time | 2026-02-28 17:34 | 2026-02-28 17:35 |
| checksum | 4252cf51 | c3864eee |
| length | 081 | 081 |

The `length=081` appears to be a fixed value (not file length). The checksum is likely a CRC32 of the file content before the footer line.
