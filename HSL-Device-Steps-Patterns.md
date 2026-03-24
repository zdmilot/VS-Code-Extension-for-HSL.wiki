# 96-Head TipPickUp Exploration Findings

## Problem Statement
User wants to invoke Head96TipPickUp programmatically without hardcoding a .stp file entry (step instance GUID).

## Key Discoveries

### CLSID Information
- **Head96TipPickUp CLSID**: `{BD0D210B-0816-4C86-A903-D6B2DF73F78B}`
- **Invocation pattern**: `ML_STAR._BD0D210B_0816_4C86_A903_D6B2DF73F78B(stepInstanceGuid)`
- **Step instance GUID**: Unique per step in .stp file; appears to be mandatory

### Hamilton Library Functions Found
1. **SeqCopySequence()** - in `HSLSeqLib.hsl`
   - Copies source sequence into target sequence
   - Allows dynamic sequence manipulation
   - Signature: `function SeqCopySequence(sequence& targetSequence, sequence& sourceSequence) void`

2. **NimbusGripperProxy96.hsl** - CO-RE 96 gripper control
   - Not directly related to tip pickup
   - Uses COM object for hardware control

### Evidence of Hard Requirement
- Hamilton Method Editor generates these steps with unique GUIDs
- All examined examples (Visual_NTR_library_demo.hsl) use hardcoded instance GUIDs
- No generic wrapper functions exist in Hamilton stdlib for 96-head steps
- Device steps (.stp parameters) are not accessible at runtime without the GUID

### Architecture Limitation
Device steps in VENUS/HXGRU are **bound at compile time** via:
1. CLSID (step type - identifies what kind of step)
2. Instance GUID (which specific step - looks up parameters in .stp file)
3. .stp file (binary container with all step parameters)

The instance GUID appears to be a hard requirement because it's the key for parameter lookup.


# Hamilton HSL Device Steps -- Key Patterns Found

## CRITICAL PATTERN: Library Files with Device Steps

### Rule 1: Library Functions MUST Accept `device &` Parameter
Library files (without `method main()`) that use device steps must:
- Accept the device as a **reference parameter**: `device & ML_STAR`
- NEVER call `Initialize` step (only method files do that)
- Assume device is already initialized by the calling method

### Rule 2: Device Steps in Libraries vs Method Files
**Method file invocation** (from copilot-instructions.md):
```hsl
method main()
{
   variable arrRetValues[];
   arrRetValues = ML_STAR._1C0C0CB0_7C87_11D3_AD83_0004ACB1DCB2("guid"); // Initialize
   arrRetValues = ML_STAR._BD0D210B_0816_4C86_A903_D6B2DF73F78B("guid"); // Head96TipPickUp
}
```

**Library function invocation**:
```hsl
function DoHeadPickup(device & ML_STAR, sequence & tipSeq) void
{
   variable arrRetValues[];
   // Device already initialized by caller -- no Initialize call here
   arrRetValues = ML_STAR._BD0D210B_0816_4C86_A903_D6B2DF73F78B("guid"); // Head96TipPickUp
}
```

### Rule 3: Device Steps ALWAYS Use GUID from .stp File
- Device step call syntax: `ML_STAR._CLSID("instanceGuid")`
- The GUID is unique per step instance in the .stp file
- Multiple identical-looking steps get different GUIDs
- Example: `ML_STAR._BD0D210B_0816_4C86_A903_D6B2DF73F78B("329f8aff_fbed_4861_a35142727fb522e0");`

### Rule 4: Return Value Capture
- All device steps return a value array: `arrRetValues = ML_STAR._(...)(...);`
- This is placed in anonymous `{ }` block context in VENUS-generated code
- Library code can ignore, capture, or process the return value based on needs

---

## EVIDENCE FROM WORKSPACE

### File: HSLBarcodedNTRLibrary.hsl (Root)
**Lines 127-189**: Shows library functions receiving `device & ML_STAR`:
- `ScanNTRCarrierBarcodes(device & ML_STAR, variable i_int_RightMostTrack, variable o_arr_Barcodes[])`
- `CORE96TipPickup(device & ML_STAR, variable o_str_TargetBarcode, ...)`
- `OnAbort(device & ML_STAR)`

**Key pattern**: These are PUBLIC library functions that use device steps internally:
```hsl
IDL_FW_COMMANDS::FW_LowerLoadingTray(ML_STAR);
IDL_FW_COMMANDS::FW_IdentifyCarrier(ML_STAR, ...);
IDL_FW_COMMANDS::FW_MoveCarrierYDriveToCarrierPosition(ML_STAR, ...);
IDL_FW_COMMANDS::FW_CodeRead(ML_STAR, ...);
IDL_FW_COMMANDS::FW_GetLastBarcodeImage(ML_STAR);
```

### File: Demo Method (Visual_NTR_library_demo.hsl)
**Line 44**: Initialize step (method file only):
```hsl
arrRetValues = ML_STAR._1C0C0CB0_7C87_11D3_AD83_0004ACB1DCB2("31f45494...");
```

**Lines 75, 115, 449, 492, 535, 621**: Head96TipPickUp steps (CO-RE 96-head):
```hsl
arrRetValues = ML_STAR._BD0D210B_0816_4C86_A903_D6B2DF73F78B("329f8aff...");
```

**Lines 81, 121, 455, 498, 541, 627**: Head96TipEject steps:
```hsl
arrRetValues = ML_STAR._2880E77A_3D6D_40FE_AF57_1BD1FE13960C("f2846ab2...");
```

**Line 51**: Sequence position set before Head96TipPickUp:
```hsl
ML_STAR.NTR_Tips96_50uL.SetCurrentPosition(1);
```

---

## Device Step CLSID Reference (from copilot-instructions.md)

| Step Type | CLSID |
|-----------|-------|
| Initialize | `1C0C0CB0_7C87_11D3_AD83_0004ACB1DCB2` |
| Aspirate (1-ch) | `541143F5_7FA2_11D3_AD85_0004ACB1DCB2` |
| Dispense (1-ch) | `541143F8_7FA2_11D3_AD85_0004ACB1DCB2` |
| TipPickUp (1-ch) | `541143FA_7FA2_11D3_AD85_0004ACB1DCB2` |
| TipEject (1-ch) | `541143FC_7FA2_11D3_AD85_0004ACB1DCB2` |
| **Head96Aspirate (CO-RE)** | `827392A0_B7E8_4472_9ED3_B45B71B5D27A` |
| **Head96Dispense (CO-RE)** | `A48573A5_62ED_4951_9EF9_03207EFE34FB` |
| **Head96TipPickUp (CO-RE)** | `BD0D210B_0816_4C86_A903_D6B2DF73F78B` |
| **Head96TipEject (CO-RE)** | `2880E77A_3D6D_40FE_AF57_1BD1FE13960C` |

---

## Sequence Management Before Device Steps

From demo method and library files, sequence position MUST be set:
```hsl
ML_STAR.NTR_Tips96_50uL.SetCurrentPosition(1);  // Set before pickup
arrRetValues = ML_STAR._BD0D210B_0816_4C86_A903_D6B2DF73F78B("guid");
```

For single-channel (1-8 channels):
```hsl
ML_STAR.TipRack_1.SetCurrentPosition(1);
arrRetValues = ML_STAR._541143FA_7FA2_11D3_AD85_0004ACB1DCB2("guid");
```

---

## Library Integration Pattern (HSLBarcodedNTRLibrary)

### Database + COM Object Integration
- Uses `NTR.TipCounter` COM object for SQLite tracking
- Stores global state: `static global object g_objTipCounter`
- Auto-initializes on first use: `_EnsureInitialized()`

### Workflow in Library
1. **ScanNTRCarrierBarcodes()** - Scans 20 positions (4 bands x 5 positions)
2. **CORE96TipPickup()** - Returns target barcode + labware ID
3. **Method executes Head96TipPickUp step** (caller's responsibility)
4. **LogConsumedBatch()** - Records consumption to DB (TSV format)
5. **GetNextSingleChannelPositions()** - For 1-8 channel pickup
6. **GetRackStatusTrace()** - Reports 4-state status (new/partially used/used/disposed)
7. **OnAbort()** - Parks IDL + closes DB

---

## Key Findings: Device Steps in Library Context

### CANNOT DO (Direct Device Steps in Library)
```hsl
// WRONG - no device reference passed
namespace MyLib {
   static global device ML_STAR;  // ERROR: library can't declare global device
   
   function DoStuff() void {
      arrRetValues = ML_STAR._BD0D210B...();  // ERROR: no device context
   }
}
```

### MUST DO (Accept Device Reference)
```hsl
namespace MyLib {
   function DoStuff(device & ML_STAR, sequence & tipSeq) void {
      // device comes from caller's method scope
      tipSeq.SetCurrentPosition(1);
      arrRetValues = ML_STAR._BD0D210B...("guid");
   }
}
```

---

## .stp File in Library Context
- Library .hsl files DO have companion .stp files
- .stp contains step GUIDs and parameter values
- Library code references the GUID but parameters are in .stp
- Example path: `Final Library/HSLBarcodedNTRLibrary.hsl` + `.stp`

---

## Pattern in This Codebase

### HSLBarcodedNTRLibrary.hsl Flow
1. Caller method passes `device & ML_STAR`
2. Library function calls internal firmware commands via device:
   - `IDL_FW_COMMANDS::FW_LowerLoadingTray(ML_STAR)`
   - `IDL_FW_COMMANDS::FW_IdentifyCarrier(ML_STAR, ...)`
3. These sub-functions also receive `device & ML_STAR` reference
4. Each uses GUIDs stored in companion .stp file
5. COM object tracking is baked into library (auto-initializes)

### Single vs Multi-Channel Handling
- **96-Head (CO-RE)**: `Head96TipPickUp` + `Head96TipEject` (CLSIDs BD0D210B and 2880E77A)
- **Single-Channel**: `TipPickUp` + `TipEject` (CLSIDs 541143FA and 541143FC)
- Both require `SetCurrentPosition()` before step execution
- Both return array values (can be ignored if not used)

---

## Summary: Device Step Rules for Libraries

1. **Accept device by reference**: `function MyFunc(device & ML_STAR) void`
2. **Never call Initialize**: Method owns device initialization
3. **Always set sequence position**: Before any device step
4. **Use GUID from .stp**: Device steps require instance GUID
5. **Capture or ignore return**: `arrRetValues = ML_STAR._(CLSID)(guid)`
6. **COM objects are OK**: Can be global in library namespace
7. **Pass device down the chain**: Nested library calls receive same reference
8. **No `global device` declaration**: Libraries can't own the device
