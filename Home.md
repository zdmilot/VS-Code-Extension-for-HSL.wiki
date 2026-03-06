# HSL (Hamilton) Language Support — Wiki

Welcome to the wiki for the **HSL (Hamilton) Language Support** VS Code extension. This extension provides full language support for **HSL (Hamilton Standard Language)** — the programming language used to control Hamilton liquid handling robots (VANTAGE, STAR, STAR-V, Nimbus, and others). HSL is the scripting backbone of the Hamilton VENUS software environment, and this extension brings modern IDE capabilities to HSL development directly inside VS Code.

---

## Why This Extension?

HSL development has historically been confined to the Hamilton Method Editor. This VS Code extension bridges that gap by transforming VS Code into a powerful HSL editor with:

- **Syntax highlighting** — full TextMate grammar for HSL keywords, types, operators, comments, strings, preprocessor directives, and more
- **Intelligent code completion** — auto-complete for 100+ built-in functions, element methods, keywords, and library-discovered functions
- **Real-time diagnostics** — static analysis that catches common HSL mistakes as you type
- **Signature help** — parameter hints shown as you type function arguments
- **Hover documentation** — inline documentation when hovering over function names
- **Code snippets** — pre-built templates for common HSL patterns
- **Automatic checksum generation** — Hamilton file validation checksums are updated on every save
- **Library indexing** — recursive discovery and parsing of all HSL libraries on the machine
- **AI code-editor integration** — with a formal grammar available to language models, AI assistants can read, generate, and refactor HSL code more reliably

---

## Quick Start

1. Install the extension from the VS Code Marketplace (search for "HSL Language Support" by Zachary Milot)
2. Open or create a file with a `.hsl`, `.hs_`, or `.sub` extension
3. Syntax highlighting activates automatically
4. Press `Ctrl+Space` to explore auto-completions
5. Type a snippet prefix (e.g. `hslfunc`) and press `Tab` to insert a template
6. Save the file — the Hamilton checksum is updated automatically

---

## What's in This Wiki?

This wiki serves three purposes:

1. **HSL Reference Guide** — A comprehensive reference for HSL syntax, grammar, data types, operators, control flow, functions, methods, libraries, runtime errors, and file formats. Use it as both a learning resource and the authoritative specification for the language. See the [[HSL Reference Guide]] for the full guide.

2. **VS Code Extension Documentation** — Detailed documentation for every feature, configuration option, and internal mechanism of the extension. See [[HSL Extension Docs]] for installation, feature guides, and troubleshooting.

3. **Block Marker Specification & SDK** — A complete reverse-engineered specification of Hamilton's block marker format, the `.med` binary file format, the CRC-32 checksum algorithm, GUID/CLSID conventions, and the on-save auto-correction system. This is the authoritative reference for understanding how Hamilton's Method Editor maps GUI steps to generated HSL code. See [[Hamilton HSL Block Marker Specification & SDK]] for the full specification.

4. **Instrument Step Markers** — A complete reverse-engineered specification of how Hamilton encodes device step parameters (volumes, liquid classes, LLD settings, mix cycles, etc.) in binary `.stp` files, how HSL code links to these parameters via CLSIDs and instance GUIDs, and the decoded numeric field ID mapping. See [[Instrument Step Markers]] for the full specification, or the [Instrument Step Markers](https://github.com/zdmilot/VS-Code-Extension-for-HSL/tree/main/Instrument%20Step%20Markers) directory in the repository for detailed documentation.

---

## HSL Fundamentals

Hamilton Standard Language (HSL) is a C-like, text-based language organized into statements, blocks, functions, one method entry point, and comments. Inside statements, you work with variables, literals (strings/numbers), and expressions.

- HSL can be used to write either:
	- **Methods** (single method entry point plus supporting code), or
	- **Libraries** (reusable functions/constants/variables).
- HSL provides reserved keywords and predefined constants that cannot be reassigned.
- Operators are documented in detail in [4. Operators](HSL Reference Guide.md#4-operators).
- Scope is primarily:
	- **Global** (accessible throughout the translation unit/program context), and
	- **Local** (accessible only in the declaring block/function context).

For full structure and syntax rules, see [2. Syntax](HSL Reference Guide.md#2-syntax). For method-specific structure, see [8. Writing Methods](HSL Reference Guide.md#8-writing-methods). For library structure, see [9. Writing Libraries](HSL Reference Guide.md#9-writing-libraries).

---

## How the Extension Was Built

For a detailed, from-scratch walkthrough of how this VS Code extension was designed and implemented — including the TextMate grammar, diagnostics engine, code-completion provider, checksum generation, and more — see [[Creating a VS Code Extension (for HSL)]].

---

## Extension Metadata

| Property | Value |
|----------|-------|
| **Name** | `hsl-language-support` |
| **Display Name** | HSL (Hamilton) Language Support |
| **Publisher** | ZacharyMilot |
| **Version** | 1.8.3 |
| **VS Code Engine** | ^1.85.0 |
| **Categories** | Programming Languages, Linters, Other |
| **Language ID** | `hsl` |
| **Activation** | On opening any file with language ID `hsl` |
| **Repository** | [GitHub](https://github.com/zdmilot/VS-Code-Extension-for-HSL) |

---

## Additional Resources

- [[HSL Reference Guide]] — Complete HSL language reference (syntax, types, operators, control flow, functions, errors, and more).
- [[HSL Extension Docs]] — Full extension documentation (installation, features, configuration, troubleshooting).
- [[Hamilton HSL Block Marker Specification & SDK]] — Reverse-engineered specification of block markers, `.med` file format, CRC-32 checksums, CLSID registry, and method file structure.
- [[Creating a VS Code Extension (for HSL)]] — Technical notes on how this extension was built.
- [2. Syntax](HSL Reference Guide.md#2-syntax) — Core language structure and syntax fundamentals.
- [12. Saving and Exporting](HSL Reference Guide.md#12-saving-and-exporting) — Best practices for versioning, backups, and package export.
- [8. Writing Methods](HSL Reference Guide.md#8-writing-methods) — Recommended structure, style, and maintainability practices for HSL methods.

---

## Contributors

- **Zachary Milot** — Author and primary maintainer
- **Huajiang Wei** — [GitHub](https://github.com/weihuajiang) · [Lab Automation Forum](https://labautomation.io/u/huajiang/summary)
