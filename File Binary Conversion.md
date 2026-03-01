# File Binary Conversion

## 1) Direct Answer to Requirement (No COM / No external converter)

**Confirmed:** the pure-Python codec now converts `.med` files **to and from binary** without COM objects and without non-Python executables.

- Implementation: `solutionToBlockMarkers/hxcfgfile_codec.py`
- Standard library only: `argparse`, `re`, `struct`, `dataclasses`, `pathlib`
- No dependency on `HxCfgFilConverter.exe` for conversion

Validation artifact:

- `solutionToBlockMarkers/binary_conversion_tests/pure_python_codec_results.json`

Current test status (3 real Hamilton files):

- `pure_python_roundtrip_text_equal = true` for all three
- `binary -> text -> binary -> text` is stable

---

## 2) Conversion Algorithm (Actual mechanism)

This section describes the implemented binary/text algorithm, not just CLI usage.

### 2.1 Binary container layout (reverse-engineered)

`HxCfgFile v3` binary structure parsed by `hxcfgfile_codec.py`:

1. `u16le` file version = `3`
2. ActivityData header block:
   - `u16le` section type = `1`
   - `u32le` section-name count = `1`
   - short-string: `ActivityData,ActivityData`
   - `u16le` field type = `1`
   - `u32le` field count = `1`
   - short-string key: `ActivityDocument`
   - var-string value: base64 blob
3. `u8` HxPars section count
4. `3-byte` pad (`00 00 00`)
5. Repeated HxPars sections (count times):
   - short-string section name: `HxPars,<key>`
   - `u16le` pars version = `3`
   - `u32le` token count
   - repeated var-string tokens
6. `\r\n` + footer line:
   - `* $$author=...$$valid=...$$time=...$$checksum=...$$length=...$$`

### 2.2 Primitive string encodings

- **short-string**: `u8 length` + bytes (latin1)
- **var-string**:
  - if length <= 254: `u8 length` + bytes
  - if length >= 255: `0xFF` + `u16le length` + bytes

### 2.3 Textual form generated

The binary model is rendered to standard HxCfg text:

- `HxCfgFile,3;`
- `ConfigIsValid,Y;`
- `DataDef,ActivityData,1,ActivityData, { ... };`
- repeated `DataDef,HxPars,3,<key>, [ "token", ... ];`
- checksum footer line

### 2.4 Binary writer ("be-binarying")

Text parse model -> binary writer steps:

1. Parse ActivityDocument and all HxPars sections from text
2. Preserve token ordering and section ordering
3. Serialize header and ActivityData block with typed fields
4. Serialize each HxPars section with token count + var-strings
5. Append footer line

---

## 3) Mermaid Diagram (Route taken)

```mermaid
flowchart TD
    A[Collect real MED binaries] --> B[Run HxCfgFilConverter /t only for baseline inspection]
    B --> C[Hex-level diff + offset mapping]
    C --> D[Infer container primitives
    u16/u32 + short-string + var-string]
    D --> E[Implement pure Python parser
    parse_binary_med]
    E --> F[Implement pure Python writer
    build_binary_med]
    F --> G[Implement text parser/renderer
    parse_text_med + build_text_med]
    G --> H[Roundtrip test
    binary -> text -> binary -> text]
    H --> I[Pass on 3 production files
    no COM / no external exe]
```

---

## 4) Files added/updated for this solution

- `solutionToBlockMarkers/hxcfgfile_codec.py`
- `solutionToBlockMarkers/binary_conversion_tests/test_pure_python_codec.py`
- `solutionToBlockMarkers/binary_conversion_tests/pure_python_codec_results.json`

---

## 5) Usage (pure Python)

From `solutionToBlockMarkers`:

```powershell
python .\hxcfgfile_codec.py to-text  "input_binary.med" "output_text.med"
python .\hxcfgfile_codec.py to-binary "input_text.med"   "output_binary.med"
```

Run validation:

```powershell
python .\binary_conversion_tests\test_pure_python_codec.py
```

---

## 6) Important scope note

This codec targets the `HxCfgFile v3` MED patterns validated in the test set and used by your current pathway (ActivityData + HxPars sections + footer). The implementation is deterministic and standalone in Python for those files and does not require COM or `HxCfgFilConverter.exe`.
