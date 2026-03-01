# Block Marker Behavior Specification

> Deterministic behavior rules and pseudocode for the VS Code HSL extension's
> Block Marker lifecycle: open-time detection, real-time validation, save-time
> repair, and transactional binary synchronization.

---

## Table of Contents

1. [Terminology](#1-terminology)
2. [Recommended Behavior Summary](#2-recommended-behavior-summary)
3. [Open-Time Detection and Caching](#3-open-time-detection-and-caching)
4. [Real-Time Validation](#4-real-time-validation)
5. [Save-Time Repair and Transactional Sync](#5-save-time-repair-and-transactional-sync)
6. [R1 — Rebuild / Normalize Block Markers](#6-r1--rebuild--normalize-block-markers)
7. [R2 — Apply Structural Changes to Binary](#7-r2--apply-structural-changes-to-binary)
8. [Failure Modes and Guards](#8-failure-modes-and-guards)
9. [Data Structures](#9-data-structures)

---

## 1. Terminology

| Term | Definition |
|------|-----------|
| **Block Marker** | A specially formatted HSL comment pair (`// {{ ... // }} ""`) that wraps a compound step's generated code. Contains row, column, sublevel, instance GUID, and step CLSID. |
| **Block Marker Range** | The span from the opening marker line through all enclosed code lines to the closing `// }} ""` line, inclusive. |
| **Associated Binary** | The companion `.med` or `.smt` file that stores per-step parameter data keyed by instance GUID. |
| **ASCII Representation** | The text-format HxCfgFile v3 produced by decoding the binary with the pure Python codec (`hxcfgfile_codec.py`). |
| **Companion Files** | The set `{.hsl, .sub, .med}` (or `{.hsl, .sub, .smt}`) that collectively define one Hamilton method. |
| **Instance GUID** | A step-instance identifier in Hamilton underscore format: `xxxxxxxx_xxxx_xxxx_xxxxxxxxxxxxxxxx`. Primary key linking `.hsl`/`.sub` block markers to `.med` DataDef sections. |
| **Step CLSID** | A COM class identifier `{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}` that identifies the *type* of step. Optionally device-prefixed: `DEVICE:{CLSID}`. |
| **Sync Model** | The in-memory data structure that maps each instance GUID to its block marker(s) in code and its DataDef section in the binary's ASCII representation. |
| **SYNCED** | State where the `.hsl`+`.sub` block markers and the associated binary's ASCII representation are consistent. |
| **UNSYNCED** | State where the user has edited code within or around block markers but has not yet saved — the binary has not been updated. |
| **BROKEN** | State where block marker syntax is malformed (unpaired, missing GUID, invalid CLSID), preventing deterministic repair. |
| **Sidecar Cache** | A `.vscode-hsl-cache/` directory next to the `.hsl`, containing the most recent ASCII representation and sync metadata. |
| **R1 (Repair Path 1)** | Rebuild/Normalize — deterministic correction of block marker formatting: renumbering rows, fixing whitespace, repairing trivially damaged markers. Does NOT change user code. |
| **R2 (Repair Path 2)** | Apply Structural Changes — reconcile `.hsl`/`.sub` block markers against the binary's ASCII. Add new DataDef sections for new GUIDs, remove orphaned sections, update HSL_CODE fields. |
| **Transactional Write** | The `tmp → bak → replace` pattern for binary file updates, ensuring no data loss on crash. |

---

## 2. Recommended Behavior Summary

### 2.1 Core Principles

1. **Block Markers are user-editable.** The user MAY add, remove, reorder, or modify block markers. The extension treats the `.hsl`/`.sub` text as the **source of truth** for step identity and ordering.

2. **The binary is a derived artifact.** The `.med` (or `.smt`) is regenerated from the `.hsl`+`.sub` on every save. The binary's DataDef sections MUST reflect exactly the GUIDs present in the code — no more, no fewer (except for metadata sections like `HxMetEdData`).

3. **Repair is mechanical, not semantic.** The extension MUST NOT interpret, rewrite, or optimize user HSL code. It operates only on block marker structure and binary field values.

4. **All binary I/O uses the pure Python codec.** The extension invokes `hxcfgfile_codec.py` via child process (`python codec.py to-text` / `to-binary`). No dependency on `HxCfgFilConverter.exe`.

5. **Binary writes are transactional.** Every write to the `.med` uses the `tmp → bak → replace` pattern to prevent corruption.

6. **Edits are non-destructive.** The extension MUST preserve all binary sections it does not understand (e.g., `ActivityData`, `HxMetEd_Outlining`). It operates only on sections it can identify.

### 2.2 Lifecycle Overview

```
┌────────────┐     ┌──────────────┐     ┌──────────────────┐
│  OPEN-TIME │ ──► │  REAL-TIME   │ ──► │    SAVE-TIME     │
│  Detection │     │  Validation  │     │  Repair + Sync   │
│  + Caching │     │  (on edit)   │     │  (transactional) │
└────────────┘     └──────────────┘     └──────────────────┘
```

| Phase | Trigger | Key Actions |
|-------|---------|-------------|
| **Open-time** | `onDidOpenTextDocument` for `.hsl` / `.sub` | Scan for block markers → locate binary → decode to ASCII → cache → build sync model → register UX (folding, deemphasis) |
| **Real-time** | `onDidChangeTextDocument` | Re-scan block markers on affected lines → update sync state per GUID → set status to SYNCED / UNSYNCED / BROKEN → update diagnostics |
| **Save-time** | `onWillSaveTextDocument` / `onDidSaveTextDocument` | Compute checksum → R1 (normalize markers) → R2 (reconcile with binary) → write ASCII → convert to binary → transactional write → update cache |

### 2.3 File Type Guards

The extension MUST apply block marker logic ONLY when ALL of the following hold:

1. The file extension is `.hsl` or `.sub`.
2. The file contains at least one step block marker (`// {{ ROW COL SUBLEVEL "guid" "clsid"`).
3. A companion binary (`.med` or `.smt`) exists with the same base name, OR the file was created by the extension's `createNewMethod` command.

**Library files** (`.hsl` files without step block markers) MUST NOT trigger any sync behavior. Checksum-only updates are permitted.

### 2.4 MED vs. SMT Disambiguation

When both `<base>.med` and `<base>.smt` exist:

- **Default:** Use `.med` (the standard method editor format).
- **If `.med` is absent and `.smt` is present:** Use `.smt`.
- **If both are present and the user invokes sync manually:** Prompt the user to select which binary to target. Cache the selection for the session.

### 2.5 Row Numbering Is Global

Row numbers in block markers are **globally sequential** across `.hsl` and `.sub`:

- `.hsl` main-method steps: rows 1 through N
- `.sub` submethod steps: rows N+1 through M

On save, `R1` renumbers `.hsl` first, then `.sub`, producing a contiguous sequence. The `.sub` row counter starts at `.hsl`'s last row + 1.

---

## 3. Open-Time Detection and Caching

### 3.1 Trigger

Registered via `vscode.workspace.onDidOpenTextDocument`. Fires for every `.hsl` and `.sub` document opened in the editor.

### 3.2 Pseudocode

```
FUNCTION onDocumentOpen(doc: TextDocument):
    ext = file_extension(doc.uri)
    IF ext NOT IN {".hsl", ".sub"}:
        RETURN    // Not our concern

    content = doc.getText()

    // ── Guard: is this a method file? ──
    IF NOT hasStepBlockMarkers(content):
        // Library file — register checksum-only behavior
        registerChecksumOnlyMode(doc.uri)
        RETURN

    basePath = stripExtension(doc.uri)

    // ── Locate the associated binary ──
    binaryPath = NULL
    IF fileExists(basePath + ".med"):
        binaryPath = basePath + ".med"
    ELSE IF fileExists(basePath + ".smt"):
        binaryPath = basePath + ".smt"

    IF binaryPath IS NULL:
        // Method file with no binary — warn but allow editing
        showWarning("No companion .med or .smt found for " + basename(doc.uri))
        setDocSyncState(doc.uri, NO_BINARY)
        RETURN

    // ── Decode binary to ASCII (via Python codec) ──
    cacheDir = dirname(doc.uri) + "/.vscode-hsl-cache/"
    ensureDirectoryExists(cacheDir)
    asciiPath = cacheDir + basename(binaryPath) + ".txt"

    // Check if cache is fresh
    IF fileExists(asciiPath)
       AND mtime(asciiPath) >= mtime(binaryPath):
        asciiContent = readFile(asciiPath)
    ELSE:
        // Invoke Python codec: binary → text
        result = exec("python hxcfgfile_codec.py to-text <binaryPath> <asciiPath>")
        IF result.exitCode != 0:
            showError("Failed to decode binary: " + result.stderr)
            setDocSyncState(doc.uri, DECODE_FAILED)
            RETURN
        asciiContent = readFile(asciiPath)

    // ── Parse both sides ──
    blockMarkers = parseBlockMarkers(content)         // from .hsl or .sub
    medSections  = parseMedAscii(asciiContent)        // DataDef sections by GUID

    // If this is a .hsl, also scan the companion .sub for its markers
    IF ext == ".hsl":
        subPath = basePath + ".sub"
        IF fileExists(subPath):
            subContent = readFile(subPath)
            subMarkers = parseBlockMarkers(subContent)
            blockMarkers = blockMarkers + subMarkers
            setCachedSubContent(basePath, subContent)

    // ── Build the sync model ──
    syncModel = buildSyncModel(blockMarkers, medSections)

    // ── Cache everything ──
    setCachedSyncModel(basePath, syncModel)
    setCachedAscii(basePath, asciiContent)
    setCachedBinaryPath(basePath, binaryPath)

    // ── Set initial sync state ──
    FOR EACH guid IN syncModel.allGuids:
        entry = syncModel.get(guid)
        IF entry.inCode AND entry.inBinary:
            entry.state = SYNCED
        ELSE IF entry.inCode AND NOT entry.inBinary:
            entry.state = UNSYNCED     // New step, not yet in binary
        ELSE IF NOT entry.inCode AND entry.inBinary:
            entry.state = ORPHANED     // Deleted step, still in binary

    setDocSyncState(doc.uri, OPEN)

    // ── Register UX features ──
    registerFoldingRanges(doc.uri, blockMarkers)
    registerDeemphasis(doc.uri, blockMarkers)
    registerHoverTooltips(doc.uri, syncModel)
    updateStatusBar(doc.uri, syncModel)
```

### 3.3 `buildSyncModel` Detail

```
FUNCTION buildSyncModel(markers: BlockMarker[], medSections: Map<String, MedSection>):
    model = new SyncModel()

    // Index code-side GUIDs
    FOR EACH marker IN markers:
        IF marker.kind != "step":
            CONTINUE
        guid = marker.instanceGuid
        IF model.has(guid):
            // Multi-block step (Loop opening + closing share a GUID)
            model.get(guid).codeBlocks.append(marker)
        ELSE:
            model.set(guid, {
                guid:       guid,
                clsid:      marker.stepClsid,
                codeBlocks: [marker],
                medSection: NULL,
                state:      UNSYNCED,
                inCode:     TRUE,
                inBinary:   FALSE,
            })

    // Index binary-side GUIDs
    FOR EACH (sectionName, section) IN medSections:
        // Skip non-step sections
        IF sectionName IN {"HxMetEdData", "HxMetEd_MainDefinition",
                           "HxMetEd_Outlining", "HxMetEd_Submethods",
                           "ActivityData"}:
            CONTINUE
        // sectionName is the instance GUID
        guid = sectionName
        IF model.has(guid):
            model.get(guid).medSection = section
            model.get(guid).inBinary = TRUE
        ELSE:
            // Orphan — in binary but not in code
            model.set(guid, {
                guid:       guid,
                clsid:      extractClsidFromSection(section),
                codeBlocks: [],
                medSection: section,
                state:      ORPHANED,
                inCode:     FALSE,
                inBinary:   TRUE,
            })

    RETURN model
```

### 3.4 Cache Directory Structure

```
MethodDir/
├── Method1.hsl
├── Method1.sub
├── Method1.med
└── .vscode-hsl-cache/
    ├── Method1.med.txt          # ASCII representation of binary
    └── Method1.sync.json        # Serialized sync model metadata
```

The `.vscode-hsl-cache/` directory SHOULD be added to `.gitignore`. The extension SHOULD create a `.gitignore` inside it containing `*`.

---

## 4. Real-Time Validation

### 4.1 Trigger

Registered via `vscode.workspace.onDidChangeTextDocument`. Fires on every keystroke or edit operation in an open `.hsl` or `.sub` file.

### 4.2 Design Constraints

- MUST be fast (< 5ms per invocation). Never performs I/O.
- Operates on the in-memory document content and the cached sync model.
- Does NOT modify the document. Only updates diagnostics and state.
- Debounced at 150ms to avoid thrashing during rapid typing.

### 4.3 Pseudocode

```
FUNCTION onDocumentChange(event: TextDocumentChangeEvent):
    doc = event.document
    ext = file_extension(doc.uri)
    IF ext NOT IN {".hsl", ".sub"}:
        RETURN

    basePath = stripExtension(doc.uri)
    syncModel = getCachedSyncModel(basePath)
    IF syncModel IS NULL:
        RETURN    // Not a tracked method file

    // ── Debounce ──
    cancelPendingValidation(doc.uri)
    scheduleDebouncedValidation(doc.uri, 150ms, () => {
        runValidation(doc, syncModel)
    })


FUNCTION runValidation(doc: TextDocument, syncModel: SyncModel):
    content = doc.getText()
    diagnostics = []

    // ── Step 1: Scan all block markers ──
    currentMarkers = parseBlockMarkers(content)

    // ── Step 2: Check marker syntax ──
    FOR EACH line IN content.lines:
        IF line matches PARTIAL_BLOCK_MARKER_PATTERN:
            IF NOT line matches FULL_VALID_OPEN_PATTERN
               AND NOT line matches FULL_VALID_CLOSE_PATTERN:
                diagnostics.append(Diagnostic(
                    line:     lineNumber,
                    severity: ERROR,
                    message:  "Malformed block marker syntax",
                    code:     "BM001"
                ))

    // ── Step 3: Check pairing ──
    openStack = []
    FOR EACH (lineNum, line) IN enumerate(content.lines):
        IF line matches OPEN_MARKER:
            openStack.push((lineNum, parseMarkerGuid(line)))
        ELSE IF line matches CLOSE_MARKER:
            IF openStack is empty:
                diagnostics.append(Diagnostic(
                    line:     lineNum,
                    severity: ERROR,
                    message:  "Closing marker without matching opening marker",
                    code:     "BM002"
                ))
            ELSE:
                openStack.pop()

    FOR EACH (lineNum, guid) IN openStack:
        diagnostics.append(Diagnostic(
            line:     lineNum,
            severity: ERROR,
            message:  "Opening marker without matching closing marker",
            code:     "BM003"
        ))

    // ── Step 4: Check row number sequence ──
    stepMarkers = [m FOR m IN currentMarkers IF m.kind == "step"]
    expectedRow = 1
    FOR EACH marker IN stepMarkers:
        IF marker.row != expectedRow:
            diagnostics.append(Diagnostic(
                line:     marker.lineNumber,
                severity: WARNING,
                message:  "Row number " + marker.row + " expected " + expectedRow
                          + " (will be auto-corrected on save)",
                code:     "BM004"
            ))
        expectedRow = expectedRow + 1

    // ── Step 5: Check GUID validity ──
    FOR EACH marker IN stepMarkers:
        IF NOT isValidHamiltonGuid(marker.instanceGuid):
            diagnostics.append(Diagnostic(
                line:     marker.lineNumber,
                severity: ERROR,
                message:  "Invalid instance GUID format",
                code:     "BM005"
            ))

    // ── Step 6: Detect duplicated GUIDs in wrong context ──
    guidToLocations = groupBy(stepMarkers, m => m.instanceGuid)
    FOR EACH (guid, locations) IN guidToLocations:
        clsids = unique([m.stepClsid FOR m IN locations])
        IF clsids.length > 1:
            // Same GUID but different CLSIDs — definitely an error
            FOR EACH loc IN locations:
                diagnostics.append(Diagnostic(
                    line:     loc.lineNumber,
                    severity: ERROR,
                    message:  "GUID reused across different step types",
                    code:     "BM006"
                ))
        ELSE IF locations.length > 1:
            // Same GUID, same CLSID — valid only for multi-block steps
            clsid = clsids[0]
            IF NOT isMultiBlockClsid(clsid):
                FOR EACH loc IN locations:
                    diagnostics.append(Diagnostic(
                        line:     loc.lineNumber,
                        severity: WARNING,
                        message:  "GUID appears multiple times for a single-block step type",
                        code:     "BM007"
                    ))

    // ── Step 7: Update sync state per GUID ──
    currentGuids = Set(m.instanceGuid FOR m IN stepMarkers)
    hasBrokenMarkers = diagnostics.any(d => d.severity == ERROR)

    IF hasBrokenMarkers:
        setDocSyncState(doc.uri, BROKEN)
    ELSE:
        // Compare against cached model
        FOR EACH guid IN currentGuids:
            IF syncModel.has(guid):
                entry = syncModel.get(guid)
                // Check if code content has changed since last sync
                cachedCode = entry.lastSyncedCode
                currentCode = extractCodeForGuid(content, guid)
                IF currentCode != cachedCode:
                    entry.state = UNSYNCED
                ELSE:
                    entry.state = SYNCED
            ELSE:
                // Brand-new GUID not yet in binary
                syncModel.set(guid, {
                    guid:       guid,
                    clsid:      getClsidForGuid(stepMarkers, guid),
                    codeBlocks: extractMarkersForGuid(stepMarkers, guid),
                    medSection: NULL,
                    state:      UNSYNCED,
                    inCode:     TRUE,
                    inBinary:   FALSE,
                })

        // Mark removed GUIDs as orphan candidates
        FOR EACH guid IN syncModel.allGuids:
            IF guid NOT IN currentGuids AND syncModel.get(guid).inCode:
                syncModel.get(guid).state = REMOVED
                syncModel.get(guid).inCode = FALSE

        // Set overall state
        IF syncModel.anyState(UNSYNCED) OR syncModel.anyState(REMOVED):
            setDocSyncState(doc.uri, UNSYNCED)
        ELSE:
            setDocSyncState(doc.uri, SYNCED)

    // ── Step 8: Publish diagnostics ──
    publishDiagnostics(doc.uri, diagnostics)
    updateStatusBar(doc.uri, syncModel)
```

### 4.4 Multi-Block Step Detection

A step CLSID is "multi-block" if it generates more than one block marker pair sharing the same GUID. Known multi-block CLSIDs:

| CLSID | Step Type | Blocks |
|-------|-----------|--------|
| `{B31F3531-...}` | If/Then/Else | 2 (If + End If) or 3 (If + Else + End If) |
| `{B31F3532-...}` | Loop | 2 (Loop + End Loop) |
| `{3293659E-...}` | Error Handler | 2 (Begin + End) |
| `{1A4D922E-...}` | Thread Begin | 2 (Begin + End) |

```
FUNCTION isMultiBlockClsid(clsid: String) -> Boolean:
    bareClsid = stripDevicePrefix(clsid)
    RETURN bareClsid IN {
        "{B31F3531-5D80-11d4-A5EB-0050DA737D89}",  // IfThenElse
        "{B31F3532-5D80-11d4-A5EB-0050DA737D89}",  // Loop
        "{3293659E-F71E-472f-AFB4-6A674E32B114}",  // UserErrorHandling
        "{1A4D922E-531A-405b-BF19-FFD9AF850726}",  // ThreadBegin
    }
```

### 4.5 Status Bar Display

```
Block Markers: ✓ SYNCED (12 steps)
Block Markers: ⟳ UNSYNCED (3 changed, 1 new)
Block Markers: ✗ BROKEN (2 errors)
Block Markers: — No binary
```

---

## 5. Save-Time Repair and Transactional Sync

### 5.1 Trigger

Registered via `vscode.workspace.onWillSaveTextDocument` (for pre-save repairs) and `vscode.workspace.onDidSaveTextDocument` (for binary sync).

The split is necessary because:
- `onWillSaveTextDocument` can modify the document content before it is written to disk (R1 — marker normalization).
- `onDidSaveTextDocument` fires after the file is on disk, making it safe to invoke the Python codec and write the binary (R2 — reconcile with binary).

### 5.2 Master Pipeline Pseudocode

```
FUNCTION onWillSave(event: TextDocumentWillSaveEvent):
    doc = event.document
    ext = file_extension(doc.uri)
    IF ext NOT IN {".hsl", ".sub"}:
        RETURN

    content = doc.getText()

    // ── Guard: method file with block markers? ──
    IF NOT hasStepBlockMarkers(content):
        // Library file — checksum only
        event.waitUntil(applyChecksumEdit(doc, content))
        RETURN

    basePath = stripExtension(doc.uri)

    // ── Guard: binary exists? ──
    binaryPath = getCachedBinaryPath(basePath)
    IF binaryPath IS NULL:
        event.waitUntil(applyChecksumEdit(doc, content))
        RETURN

    // ── R1: Normalize block markers ──
    normalized = R1_NormalizeBlockMarkers(content, ext, basePath)

    // ── Update checksum ──
    finalized = applyChecksum(normalized, ext)

    // ── Apply edits to the document (before disk write) ──
    IF finalized != content:
        event.waitUntil(replaceDocumentContent(doc, finalized))


FUNCTION onDidSave(doc: TextDocument):
    ext = file_extension(doc.uri)
    IF ext NOT IN {".hsl", ".sub"}:
        RETURN

    content = readFile(doc.uri)     // Read from disk (post-save)

    IF NOT hasStepBlockMarkers(content):
        RETURN

    basePath = stripExtension(doc.uri)
    binaryPath = getCachedBinaryPath(basePath)
    IF binaryPath IS NULL:
        RETURN

    // ── Gather all code-side markers (.hsl + .sub) ──
    hslPath = basePath + ".hsl"
    subPath = basePath + ".sub"

    hslContent = readFile(hslPath)
    hslMarkers = parseBlockMarkers(hslContent)

    subMarkers = []
    subContent = ""
    IF fileExists(subPath):
        subContent = readFile(subPath)
        subMarkers = parseBlockMarkers(subContent)

    allMarkers = hslMarkers + subMarkers

    // ── Validate marker integrity ──
    errors = validateMarkerIntegrity(allMarkers)
    IF errors.length > 0:
        showWarning("Block marker errors detected — binary sync skipped. Fix errors and re-save.")
        RETURN

    // ── R2: Reconcile with binary ──
    cacheDir = dirname(doc.uri) + "/.vscode-hsl-cache/"
    asciiPath = cacheDir + basename(binaryPath) + ".txt"

    IF NOT fileExists(asciiPath):
        // No cached ASCII — decode the binary fresh
        result = exec("python hxcfgfile_codec.py to-text <binaryPath> <asciiPath>")
        IF result.exitCode != 0:
            showError("Failed to decode binary for sync: " + result.stderr)
            RETURN

    currentAscii = readFile(asciiPath)
    updatedAscii = R2_ReconcileWithBinary(allMarkers, currentAscii, hslContent, subContent)

    // ── Write updated ASCII ──
    writeFile(asciiPath, updatedAscii)

    // ── Convert ASCII → binary (transactional) ──
    transactionalBinaryWrite(asciiPath, binaryPath)

    // ── Update sync model cache ──
    newMarkers = parseBlockMarkers(readFile(hslPath))
    IF fileExists(subPath):
        newMarkers = newMarkers + parseBlockMarkers(readFile(subPath))
    newMedSections = parseMedAscii(updatedAscii)
    syncModel = buildSyncModel(newMarkers, newMedSections)
    setCachedSyncModel(basePath, syncModel)
    setCachedAscii(basePath, updatedAscii)

    // ── Update sync state ──
    FOR EACH entry IN syncModel.entries:
        entry.state = SYNCED
        entry.lastSyncedCode = extractCodeForGuid(
            IF entry.sourceFile == ".hsl" THEN hslContent ELSE subContent,
            entry.guid
        )
    setDocSyncState(doc.uri, SYNCED)
    updateStatusBar(doc.uri, syncModel)
```

### 5.3 Checksum Application

```
FUNCTION applyChecksum(content: String, ext: String) -> String:
    // Remove existing checksum line if present
    lines = content.split("\r\n")
    IF lines.last matches CHECKSUM_PATTERN:
        lines = lines[0 .. lines.length - 2]    // drop checksum + trailing empty
    body = lines.join("\r\n") + "\r\n"

    // Determine prefix character
    prefix = IF ext == ".hsl" OR ext == ".sub" THEN "//" ELSE "*"

    author  = getWindowsUsername()
    valid   = IF ext == ".hsl" OR ext == ".sub" THEN "0" ELSE "0"
    timeStr = formatTimestamp(now())

    checksumPrefix = prefix + " $$author=" + author
                     + "$$valid=" + valid
                     + "$$time=" + timeStr
                     + "$$checksum="
    crc = crc32(toBytes(body + checksumPrefix, "latin1"))
    checksum = hex(crc, 8)

    lengthSuffix = "$$length="
    lineNoLength = checksumPrefix + checksum + lengthSuffix
    totalLength  = len(lineNoLength) + 3 + 2 + 2    // 3 digits + "$$" + "\r\n"
    lengthStr    = zeroPad(totalLength, 3)

    footer = checksumPrefix + checksum + lengthSuffix + lengthStr + "$$"
    RETURN body + footer + "\r\n"
```

### 5.4 Transactional Binary Write

```
FUNCTION transactionalBinaryWrite(asciiPath: String, binaryPath: String):
    tmpPath = binaryPath + ".tmp"
    bakPath = binaryPath + ".bak"

    // Step 1: Copy ASCII to tmp location for conversion
    copyFile(asciiPath, tmpPath)

    // Step 2: Convert ASCII → binary in-place at tmp location
    result = exec("python hxcfgfile_codec.py to-binary <tmpPath>")
    IF result.exitCode != 0:
        deleteFile(tmpPath)
        showError("Binary conversion failed: " + result.stderr)
        THROW ConversionError(result.stderr)

    // Step 3: Atomic swap
    TRY:
        IF fileExists(binaryPath):
            // Backup current binary
            IF fileExists(bakPath):
                deleteFile(bakPath)
            renameFile(binaryPath, bakPath)

        // Move new binary into place
        renameFile(tmpPath, binaryPath)

        // Success — remove backup
        IF fileExists(bakPath):
            deleteFile(bakPath)

    CATCH error:
        // Rollback — restore from backup
        IF fileExists(bakPath) AND NOT fileExists(binaryPath):
            renameFile(bakPath, binaryPath)
        IF fileExists(tmpPath):
            deleteFile(tmpPath)
        showError("Binary write failed, original preserved: " + error.message)
        THROW error
```

### 5.5 `.sub` Save Triggers `.hsl` Re-sync

When a `.sub` file is saved, the extension MUST also update the binary, since `.sub` step GUIDs live in the same `.med` as `.hsl` step GUIDs.

```
FUNCTION onSubFileSaved(subDoc: TextDocument):
    // The .sub save triggers the same R2 pipeline as .hsl
    // The pipeline already reads both .hsl and .sub when building allMarkers
    basePath = stripExtension(subDoc.uri)
    hslPath  = basePath + ".hsl"

    IF NOT fileExists(hslPath):
        RETURN    // Orphan .sub with no .hsl

    // Re-use the onDidSave pipeline with the .hsl as anchor
    onDidSave(subDoc)    // Pipeline reads .hsl + .sub internally
```

---

## 6. R1 — Rebuild / Normalize Block Markers

### 6.1 Purpose

R1 is a **pure text transformation** on the `.hsl` or `.sub` content. It ensures block markers are syntactically correct and consistently formatted. It does NOT read or modify the binary.

### 6.2 R1 Operations (in order)

| # | Operation | Description |
|---|-----------|-------------|
| R1.1 | **Renumber rows** | Reset all step markers to sequential row numbers (1, 2, 3, ...). For `.sub`, start from hslLastRow + 1. |
| R1.2 | **Normalize whitespace** | Ensure consistent spacing in marker lines: single space between tokens. |
| R1.3 | **Repair trivial damage** | Fix markers where the structure is recognizable but slightly malformed (e.g., missing closing quote, extra whitespace). |
| R1.4 | **Validate GUID format** | Ensure all instance GUIDs match `[0-9a-f]{8}_[0-9a-f]{4}_[0-9a-f]{4}_[0-9a-f]{16}`. Generate a new GUID for any that are invalid. |
| R1.5 | **Ensure pairing** | Every opening marker must have a closing `// }} ""`. Insert a missing close marker immediately after the last code line if absent. |
| R1.6 | **Normalize close markers** | Ensure all close markers are exactly `// }} ""` (no extra text). |
| R1.7 | **Preserve user code** | The code lines between open and close markers are NEVER modified by R1. |

### 6.3 Pseudocode

```
FUNCTION R1_NormalizeBlockMarkers(content: String, ext: String, basePath: String) -> String:
    lines = content.split("\r\n")

    // ── R1.1: Renumber rows ──
    // Determine starting row
    IF ext == ".sub":
        hslPath = basePath + ".hsl"
        IF fileExists(hslPath):
            hslContent = readFile(hslPath)
            hslStepCount = countStepMarkers(hslContent)
            startRow = hslStepCount + 1
        ELSE:
            startRow = 1
    ELSE:
        startRow = 1

    rowCounter = startRow

    FOR i = 0 TO lines.length - 1:
        line = lines[i]
        match = line.match(RE_STEP_OPEN)   // opening step marker
        IF match:
            // ── R1.2: Normalize whitespace ──
            braces   = match.group("braces")       // {{ or {{{
            col      = match.group("col")
            sublevel = match.group("sublevel")
            guid     = match.group("guid")
            clsid    = match.group("clsid")

            // ── R1.4: Validate GUID ──
            IF NOT isValidHamiltonGuid(guid):
                guid = generateInstanceGuid()

            // ── Rebuild the marker line with correct row ──
            lines[i] = "// " + braces + " " + str(rowCounter)
                       + " " + col + " " + sublevel
                       + " \"" + guid + "\" \"" + clsid + "\""
            rowCounter = rowCounter + 1

            // ── R1.5: Check for closing marker ──
            // Scan forward to find the matching close
            j = i + 1
            foundClose = FALSE
            nestingDepth = 1
            WHILE j < lines.length:
                IF lines[j].trim() matches RE_STEP_OPEN:
                    nestingDepth = nestingDepth + 1
                ELSE IF lines[j].trim() matches RE_CLOSE:
                    nestingDepth = nestingDepth - 1
                    IF nestingDepth == 0:
                        // ── R1.6: Normalize close marker ──
                        lines[j] = "// }} \"\""
                        foundClose = TRUE
                        BREAK
                j = j + 1

            IF NOT foundClose:
                // Insert a close marker after the last non-empty line
                // before the next structural or step marker
                insertPos = findInsertPositionForClose(lines, i + 1)
                lines.insert(insertPos, "// }} \"\"")

    RETURN lines.join("\r\n")


FUNCTION countStepMarkers(content: String) -> Integer:
    count = 0
    FOR EACH line IN content.split("\r\n"):
        IF line.trim() matches RE_STEP_OPEN:
            count = count + 1
    RETURN count


FUNCTION isValidHamiltonGuid(guid: String) -> Boolean:
    RETURN guid matches /^[0-9a-f]{8}_[0-9a-f]{4}_[0-9a-f]{4}_[0-9a-f]{16}$/i
```

### 6.4 R1 Guarantees

After R1 completes:

1. All step markers have sequential row numbers starting from the correct offset.
2. All marker lines have normalized whitespace.
3. All GUIDs are syntactically valid Hamilton-format GUIDs.
4. Every opening marker has a matching closing marker.
5. No user code lines have been modified.
6. The content is ready for checksum computation and R2 processing.

---

## 7. R2 — Apply Structural Changes to Binary

### 7.1 Purpose

R2 takes the normalized `.hsl` + `.sub` markers (post-R1) and reconciles them against the binary's ASCII representation. It produces an updated ASCII that can be converted back to binary.

### 7.2 R2 Operations (in order)

| # | Operation | Description |
|---|-----------|-------------|
| R2.1 | **Scan code-side GUIDs** | Extract all unique instance GUIDs from `.hsl` + `.sub` block markers and group by GUID. Record `{guid, clsid, [blocks]}`. |
| R2.2 | **Parse binary-side sections** | Parse the cached ASCII to extract all `DataDef,HxPars,3,<GUID>` sections. |
| R2.3 | **Match GUIDs** | Three-way classify: MATCHED (in both), NEW (code-only), ORPHANED (binary-only). |
| R2.4 | **Update MATCHED sections** | For each matched GUID, update the `BlockData` entries: (a) set `HSL_CODE` field to current code, (b) update `DISPLAY_TEXT`, (c) update block count if changed. |
| R2.5 | **Create NEW sections** | For each code-only GUID, generate a complete `DataDef,HxPars,3,<GUID>` section with all required fields. |
| R2.6 | **Remove ORPHANED sections** | For each binary-only GUID, remove the entire `DataDef,HxPars,3,<GUID>` section from the ASCII. |
| R2.7 | **Update metadata sections** | Update `HxMetEd_Submethods` if submethod signatures changed. Update `HxMetEdData` if devices/components changed. |
| R2.8 | **Recompute checksum** | Regenerate the `* $$author=...` footer line for the `.med` text. |

### 7.3 Pseudocode

```
FUNCTION R2_ReconcileWithBinary(
    allMarkers:  BlockMarker[],
    currentAscii: String,
    hslContent:   String,
    subContent:   String
) -> String:

    // ── R2.1: Scan code-side GUIDs ──
    codeSteps = Map<String, CodeStepRecord>()
    FOR EACH marker IN allMarkers:
        IF marker.kind != "step":
            CONTINUE
        guid = marker.instanceGuid
        IF codeSteps.has(guid):
            record = codeSteps.get(guid)
            record.blocks.append({
                blockIndex: record.blocks.length + 1,
                code:       marker.codeLines.join("\n"),
                row:        marker.row,
            })
        ELSE:
            codeSteps.set(guid, {
                guid:  guid,
                clsid: marker.stepClsid,
                blocks: [{
                    blockIndex: 1,
                    code:       marker.codeLines.join("\n"),
                    row:        marker.row,
                }],
            })

    // ── R2.2: Parse binary-side sections ──
    asciiSections = parseMedAsciiSections(currentAscii)
    // asciiSections = {
    //   header:     "HxCfgFile,3;\r\n\r\nConfigIsValid,Y;\r\n",
    //   activity:   "DataDef,ActivityData,1,ActivityData,...",
    //   steps:      Map<guid, sectionText>,
    //   metadata:   Map<name, sectionText>,     // HxMetEdData, etc.
    //   footer:     "* $$author=..."
    // }

    // ── R2.3: Three-way classify ──
    codeGuids   = Set(codeSteps.keys())
    binaryGuids = Set(asciiSections.steps.keys())

    matchedGuids  = codeGuids  INTERSECT binaryGuids
    newGuids      = codeGuids  MINUS     binaryGuids
    orphanedGuids = binaryGuids MINUS    codeGuids

    // ── R2.4: Update MATCHED sections ──
    FOR EACH guid IN matchedGuids:
        codeRecord    = codeSteps.get(guid)
        existingText  = asciiSections.steps.get(guid)
        updatedText   = updateStepSection(existingText, codeRecord)
        asciiSections.steps.set(guid, updatedText)

    // ── R2.5: Create NEW sections ──
    FOR EACH guid IN newGuids:
        codeRecord  = codeSteps.get(guid)
        newSection   = buildNewStepSection(codeRecord)
        asciiSections.steps.set(guid, newSection)

    // ── R2.6: Remove ORPHANED sections ──
    FOR EACH guid IN orphanedGuids:
        asciiSections.steps.delete(guid)

    // ── R2.7: Update metadata sections ──
    // Update HxMetEd_Submethods from .sub
    IF subContent != "":
        submethods = extractSubmethodsFromSub(subContent)
        asciiSections.metadata.set("HxMetEd_Submethods",
            buildSubmethodsSection(submethods))

    // Update HxMetEdData from .hsl (devices, components)
    devices    = extractDevicesFromHsl(hslContent)
    components = detectEnabledComponents(hslContent)
    asciiSections.metadata.set("HxMetEdData",
        buildHxMetEdData(devices, components))

    // ── Reassemble the ASCII ──
    outputParts = []
    outputParts.append(asciiSections.header)
    outputParts.append(asciiSections.activity)
    outputParts.append("")

    // Step sections sorted alphabetically by GUID (Hamilton convention)
    sortedGuids = sorted(asciiSections.steps.keys())
    FOR EACH guid IN sortedGuids:
        outputParts.append(asciiSections.steps.get(guid))
        outputParts.append("")

    // Metadata sections in fixed order
    FOR EACH name IN ["HxMetEdData", "HxMetEd_MainDefinition",
                       "HxMetEd_Outlining", "HxMetEd_Submethods"]:
        IF asciiSections.metadata.has(name):
            outputParts.append(asciiSections.metadata.get(name))
            outputParts.append("")

    body = outputParts.join("\r\n") + "\r\n"

    // ── R2.8: Recompute checksum ──
    footer = computeMedChecksum(body)
    RETURN body + footer + "\r\n"
```

### 7.4 `updateStepSection` — Patch an Existing DataDef

This function patches an existing DataDef section in-place, updating only fields that are derived from the `.hsl` code while preserving all other fields (device parameters, dialog settings, etc.) that may have been set by the Method Editor.

```
FUNCTION updateStepSection(existingText: String, codeRecord: CodeStepRecord) -> String:
    // Parse the existing section into a structured form
    section = parseSingleDataDefSection(existingText)
    // section.fields = ordered list of (key, value) pairs
    // section.blockData = list of { index, fields: [(key, value)] }

    // ── Update BlockData entries ──
    existingBlockCount = section.blockData.length
    newBlockCount      = codeRecord.blocks.length

    FOR i = 0 TO newBlockCount - 1:
        block = codeRecord.blocks[i]

        IF i < existingBlockCount:
            // Update existing block
            existingBlock = section.blockData[i]

            // Update HSL_CODE (-533921779)
            setField(existingBlock.fields, FIELD_HSL_CODE, escapeString(block.code))

            // Update DISPLAY_TEXT (-533921780)
            displayText = generateDisplayText(codeRecord.clsid, block.code, block.blockIndex)
            IF displayText IS NOT NULL:
                setField(existingBlock.fields, FIELD_DISPLAY_TEXT, escapeString(displayText))

            // Update STEP_TYPE_NAME (-533921781)
            typeName = getBlockTypeName(codeRecord.clsid, block.blockIndex)
            IF typeName IS NOT NULL:
                setField(existingBlock.fields, FIELD_STEP_TYPE_NAME, typeName)

        ELSE:
            // New block added (e.g., If gained an Else branch)
            newBlock = buildBlockEntry(codeRecord.clsid, block)
            section.blockData.append(newBlock)

    // Remove excess blocks if code has fewer blocks now
    IF newBlockCount < existingBlockCount:
        section.blockData = section.blockData[0 .. newBlockCount]

    // ── Update Timestamp ──
    setField(section.fields, "Timestamp", formatTimestamp(now()))

    // ── Rebuild section text ──
    RETURN serializeDataDefSection(section)
```

### 7.5 `buildNewStepSection` — Generate a DataDef from Scratch

```
FUNCTION buildNewStepSection(codeRecord: CodeStepRecord) -> String:
    lines = []
    lines.append("DataDef,HxPars,3," + codeRecord.guid + ",")
    lines.append("[")

    // Step-type-specific command fields
    appendStepSpecificFields(lines, codeRecord.clsid, codeRecord.blocks[0].code)

    lines.append("\"3ParsCommandVersion\"")
    lines.append("\"1\"")

    // BlockData
    lines.append("\"(BlockData\"")
    FOR EACH block IN codeRecord.blocks:
        lines.append("\"(" + str(block.blockIndex) + "\"")

        displayText = generateDisplayText(codeRecord.clsid, block.code, block.blockIndex)
        IF displayText IS NOT NULL:
            lines.append("\"1" + FIELD_DISPLAY_TEXT + "\"")
            lines.append("\"" + escapeString(displayText) + "\"")

        typeName = getBlockTypeName(codeRecord.clsid, block.blockIndex)
        IF typeName IS NOT NULL:
            lines.append("\"1" + FIELD_STEP_TYPE_NAME + "\"")
            lines.append("\"" + typeName + "\"")

        lines.append("\"1" + FIELD_ICON + "\"")
        lines.append("\"" + getBlockIcon(codeRecord.clsid, block.blockIndex) + "\"")

        lines.append("\"1" + FIELD_HSL_CODE + "\"")
        lines.append("\"" + escapeString(block.code) + "\"")

        lines.append("\")\"")
    lines.append("\")\"")

    // Timestamp
    lines.append("\"1Timestamp\"")
    lines.append("\"" + formatTimestamp(now()) + "\"")

    // Variables section
    vars = extractVariablesFromCode(codeRecord.clsid, codeRecord.blocks[0].code)
    IF vars.length > 0:
        lines.append("\"(Variables\"")
        lines.append("\"(-534118398\"")
        FOR EACH v IN vars:
            lines.append("\"(" + v.name + "\"")
            lines.append("\"(0\"")
            lines.append("\"10\"")
            lines.append("\"" + v.role + "\"")
            lines.append("\")\"")
            lines.append("\")\"")
        lines.append("\")\"")
        lines.append("\")\"")

    lines.append("\")\"")
    lines.append("];")

    RETURN lines.join("\r\n")
```

---

## 8. Failure Modes and Guards

### 8.1 Failure Mode Table

| ID | Failure | Detection | Recovery |
|----|---------|-----------|----------|
| F1 | Binary not found | `fileExists()` returns false | Warn user. Allow `.hsl` editing but skip binary sync. |
| F2 | Python codec not available | `exec()` fails or Python not in PATH | Show error with installation instructions. Fall back to `HxCfgFilConverter.exe` if available; otherwise disable binary sync. |
| F3 | Binary decode fails | Codec returns non-zero exit code | Show error. Skip sync for this save. Binary is untouched. |
| F4 | Binary encode fails | Codec returns non-zero exit code | Show error. `.tmp` file is deleted. Original binary preserved via transactional write. |
| F5 | Disk write fails | `renameFile()` or `writeFile()` throws | Transactional rollback: restore `.bak` to original path. |
| F6 | Malformed block markers | R1 detects unparseable markers that cannot be mechanically repaired | Set state to BROKEN. Show error diagnostics. Skip R2 entirely. |
| F7 | GUID collision | Two structurally unrelated steps share the same GUID | R1 generates a new GUID for the second occurrence, preserving the first. The orphaned binary section for the old GUID will be cleaned up by R2. |
| F8 | External binary modification | Binary mtime > cached ASCII mtime on save | Re-decode binary before R2. Merge external changes with code-side changes. |
| F9 | Concurrent `.hsl`/`.sub` saves | Both files saved nearly simultaneously | The pipeline processes them sequentially (VS Code serializes `onDidSave`). The second save will re-read the first's result. |
| F10 | MED/SMT ambiguity | Both `.med` and `.smt` exist | On first access, prompt user. Cache selection for the session. Default to `.med`. |

### 8.2 Python Codec Invocation Guard

```
FUNCTION ensurePythonCodec() -> { available: Boolean, command: String }:
    // Locate the codec script
    codecPath = extensionPath + "/solutionToBlockMarkers/hxcfgfile_codec.py"
    IF NOT fileExists(codecPath):
        RETURN { available: FALSE, command: "" }

    // Locate Python
    pythonPaths = [
        getConfigValue("python.defaultInterpreterPath"),
        "python3",
        "python",
        "C:\\Users\\" + getWindowsUsername() + "\\AppData\\Local\\Programs\\Python\\Python313\\python.exe",
    ]

    FOR EACH pythonPath IN pythonPaths:
        result = exec(pythonPath + " --version", timeout=5000)
        IF result.exitCode == 0:
            RETURN { available: TRUE, command: pythonPath + " " + codecPath }

    RETURN { available: FALSE, command: "" }
```

### 8.3 External Edit Detection

```
FUNCTION checkForExternalBinaryEdits(basePath: String) -> Boolean:
    binaryPath = getCachedBinaryPath(basePath)
    cachedAsciiPath = getCacheDir(basePath) + basename(binaryPath) + ".txt"

    IF NOT fileExists(cachedAsciiPath):
        RETURN TRUE    // No cache — must re-decode

    binaryMtime = mtime(binaryPath)
    cacheMtime  = mtime(cachedAsciiPath)

    IF binaryMtime > cacheMtime:
        // Binary was modified externally (e.g., Method Editor saved)
        RETURN TRUE

    RETURN FALSE
```

---

## 9. Data Structures

### 9.1 SyncModel

```typescript
interface SyncModel {
    /** All entries keyed by instance GUID */
    entries: Map<string, SyncEntry>;

    /** Convenience: all GUIDs */
    get allGuids(): string[];

    /** Check if any entry has the given state */
    anyState(state: SyncState): boolean;
}

interface SyncEntry {
    guid: string;
    clsid: string;
    codeBlocks: StepBlockMarker[];    // From .hsl or .sub
    medSection: MedSection | null;     // From binary ASCII
    state: SyncState;
    inCode: boolean;
    inBinary: boolean;
    sourceFile: ".hsl" | ".sub";
    lastSyncedCode: string;            // Code content at last successful sync
}

type SyncState = "SYNCED" | "UNSYNCED" | "BROKEN" | "ORPHANED" | "REMOVED";
```

### 9.2 MedSection (parsed DataDef)

```typescript
interface MedSection {
    /** Section name (GUID or metadata name) */
    name: string;
    /** Raw text of the entire section (DataDef...]; ) */
    rawText: string;
    /** Parsed fields as ordered key-value pairs */
    fields: Array<{ key: string; value: string }>;
    /** Parsed BlockData entries */
    blockData: BlockDataEntry[];
}

interface BlockDataEntry {
    index: number;
    fields: Array<{ key: string; value: string }>;
}
```

### 9.3 CodeStepRecord (from R2)

```typescript
interface CodeStepRecord {
    guid: string;
    clsid: string;
    blocks: Array<{
        blockIndex: number;
        code: string;
        row: number;
    }>;
}
```

### 9.4 Field Constants

```typescript
const FIELD_HSL_CODE       = "-533921779";
const FIELD_DISPLAY_TEXT   = "-533921780";
const FIELD_STEP_TYPE_NAME = "-533921781";
const FIELD_ICON           = "-533921782";
```

### 9.5 Configuration Keys

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `hsl.pythonPath` | string | `"python"` | Path to Python interpreter for codec |
| `hsl.codecPath` | string | (bundled) | Path to `hxcfgfile_codec.py` |
| `hsl.enableBinarySync` | boolean | `true` | Enable/disable binary sync on save |
| `hsl.enableBlockMarkerFolding` | boolean | `true` | Fold block marker ranges |
| `hsl.enableBlockMarkerDeemphasis` | boolean | `true` | Gray out marker lines |
| `hsl.cacheDirectory` | string | `".vscode-hsl-cache"` | Name of sidecar cache directory |
| `hsl.showSyncStatusBar` | boolean | `true` | Show sync status in status bar |

---

## Appendix A: Regex Reference

```
// Opening step marker (double or triple brace)
RE_STEP_OPEN = /^\/\/\s*(\{\{\{?)\s+(\d+)\s+(\d+)\s+(\d+)\s+"([^"]+)"\s+"([^"]+)"\s*$/

// Opening structural marker
RE_STRUCTURAL_OPEN = /^\/\/\s*(\{\{\{?)\s+(\d+)\s+"([^"]+)"\s+"([^"]*)"\s*$/

// Inline structural marker
RE_INLINE_STRUCTURAL = /^\/\*\s*(\{\{\{?)\s+(\d+)\s+"([^"]+)"\s+"([^"]*)"\s*\*\/\s*\/\/\s*\}\}\s*""\s*$/

// Closing marker
RE_CLOSE = /^\/\/\s*\}\}\s*""\s*$/

// Any opening marker (step or structural) — for partial detection
RE_ANY_OPEN = /^\/\/\s*\{\{\{?\s+/

// Checksum/footer line
RE_CHECKSUM = /^(\/\/|\*)\s*\$\$author=([^$]*)\$\$valid=(\d+)\$\$time=([^$]*)\$\$checksum=([0-9a-fA-F]{8})\$\$length=(\d{3})\$\$\s*$/

// Hamilton GUID format
RE_HAMILTON_GUID = /^[0-9a-f]{8}_[0-9a-f]{4}_[0-9a-f]{4}_[0-9a-f]{16}$/i
```

---

## Appendix B: Event Handler Registration Map

```typescript
// In extension.ts activate():

// Open-time
context.subscriptions.push(
    vscode.workspace.onDidOpenTextDocument(onDocumentOpen)
);

// Real-time validation (debounced)
context.subscriptions.push(
    vscode.workspace.onDidChangeTextDocument(onDocumentChange)
);

// Pre-save (R1 + checksum)
context.subscriptions.push(
    vscode.workspace.onWillSaveTextDocument(onWillSave)
);

// Post-save (R2 + binary sync)
context.subscriptions.push(
    vscode.workspace.onDidSaveTextDocument(onDidSave)
);
```

---

## Appendix C: Implementation Status

All features described in this specification are implemented in the VS Code extension as of v2.0.0:

| Feature | Module | Status |
|---------|--------|--------|
| Binary I/O via pure Python codec | `medGenerator.ts` | ✅ Implemented (with HxCfgFilConverter fallback) |
| Save trigger (.hsl + .sub) | `diagnostics.ts` | ✅ Implemented |
| `.sub` block marker parsing + sync | `medGenerator.ts` | ✅ Implemented |
| Cross-file row numbering | `medGenerator.ts` | ✅ Implemented (.hsl 1..N, .sub N+1..M) |
| Real-time validation (7-step) | `blockMarkerUx.ts` | ✅ Implemented (8 diagnostic codes BM001–BM008) |
| Transactional binary writes | `medGenerator.ts` | ✅ Implemented (tmp → bak → replace) |
| Folding provider | `blockMarkerUx.ts` | ✅ Implemented |
| Block marker deemphasis | `blockMarkerUx.ts` | ✅ Implemented (gray + italic decorations) |
| Sync status bar | `blockMarkerUx.ts` | ✅ Implemented (SYNCED/UNSYNCED/BROKEN/NO_BINARY) |
| Orphan cleanup | `medGenerator.ts` | ✅ Implicit (full .med rebuild from present GUIDs) |
| Checksum computation | `blockMarkers.ts` | ✅ Implemented (CRC-32) |
| Library file guards | `diagnostics.ts` | ✅ Implemented |

---

## Appendix D: High-Level Extension Workflow

```mermaid
flowchart TD
  S([Start]) --> CHOOSE{How does the user start?}

  CHOOSE -->|Generated .MED method| MED_START[Open existing .MED]
  CHOOSE -->|From scratch method set| SCRATCH_START[Create method set from scratch]
  CHOOSE -->|Existing .HSL library| HSL_LIB_START[Open existing library .HSL]
  CHOOSE -->|New .HSL library| HSL_LIB_NEW["Create library from scratch (.HSL)"]

  SCRATCH_START --> SCRATCH_FILES["Assemble required files:<br/>.MED + .LAY + .HSL + .SUB + .STP"]

  MED_START --> VSC["Bring files into VS Code (HSL Extension)"]
  SCRATCH_FILES --> VSC
  HSL_LIB_START --> VSC
  HSL_LIB_NEW --> VSC

  VSC --> DETECT{Extension evaluates file type}
  DETECT -->|.MED present| MED_FLOW
  DETECT -->|.HSL only| HSL_FLOW
  DETECT -->|.LAY/.SUB/.STP| OTHER_FLOW

  OTHER_FLOW["Adjust UI/interaction for<br/>layout/sub/config files"] --> EDIT_GENERIC[User edits content]
  HSL_FLOW[Adjust UI/interaction for .HSL] --> EDIT_HSL[User edits .HSL]

  EDIT_HSL --> SAVE_HOOK_HSL[On Save Hook]
  SAVE_HOOK_HSL --> BM_CHECK_HSL{Block markers present?}
  BM_CHECK_HSL -->|No| HSL_CHECKSUM["Checksum-only update"]
  BM_CHECK_HSL -->|Yes| MED_SAVE_PIPE

  MED_FLOW[".MED workflow"] --> CONVERT1["Convert .MED binary → ASCII"]
  CONVERT1 --> LINK_UI["Extension links .HSL ↔ .MED"]
  LINK_UI --> EDIT_MED[User edits linked .HSL] --> SAVE_HOOK_MED[On Save Hook]
  SAVE_HOOK_MED --> MED_SAVE_PIPE["Advanced save pipeline"]

  MED_SAVE_PIPE --> EVAL_ALIGN["Renumber block markers<br/>(.hsl rows 1..N, .sub rows N+1..M)"]
  EVAL_ALIGN --> APPLY_MODS["Sync .HSL+.SUB → .MED<br/>(pure Python codec)"]
  APPLY_MODS --> WRITE_MED["Transactional binary write<br/>(tmp → bak → replace)"]
  WRITE_MED --> CHECKSUM["Update checksums<br/>(.hsl, .med, .sub)"]
  CHECKSUM --> DONE([Done])

  EDIT_GENERIC --> SAVE_GENERIC[On Save Hook] --> GEN_CHECKSUM["Checksum update"] --> DONE
  HSL_CHECKSUM --> DONE
```
