Welcome to the wiki for the **VS Code Extension for HSL**. This extension brings full grammar and syntax support for [Hamilton Standard Language (HSL)](https://www.hamiltoncompany.com/) into Visual Studio Code, enabling modern editor features such as syntax highlighting, syntax error detection, and seamless integration with AI-powered code editors.

---

## Why This Extension?

HSL is the programming language used to author methods and libraries for Hamilton liquid-handling robots. Historically, development has been confined to the Hamilton Method Editor. This VS Code extension bridges that gap by providing:

- **Syntax & grammar definitions** so VS Code can parse `.hsl` files correctly.
- **Error detection** — syntax errors and runtime error references are documented here to accelerate debugging.
- **AI code-editor integration** — with a formal grammar available to language models, AI assistants can read, generate, and refactor HSL code more reliably.
- **Library development support** — everything you need to understand, write, and debug custom HSL libraries in a modern editor.

---

## What's in This Wiki?

This wiki is the comprehensive reference for HSL syntax, grammar, usage patterns, and expected file formats. Use it both as a learning resource and as the authoritative specification that underpins the extension's language support.

---

## HSL Fundamentals

Hamilton Standard Language (HSL) is a text-based language organized into statements, blocks, functions, one method entry point, and comments. Inside statements, you work with variables, literals (strings/numbers), and expressions. In many ways, it is C-like, with HSL-specific behavior and rules.

- HSL can be used to write either:
	- **Methods** (single method entry point plus supporting code), or
	- **Libraries** (reusable functions/constants/variables).
- HSL provides reserved keywords and predefined constants that cannot be reassigned.
- Operators are documented in detail in [[4. Operators]].
- Scope is primarily:
	- **Global** (accessible throughout the translation unit/program context), and
	- **Local** (accessible only in the declaring block/function context).

For full structure and syntax rules, see [[2. Syntax]]. For method-specific structure, see [[8. Writing Methods]]. For library structure, see [[9. Writing Libraries]].

---

## Conventions

HSL supports several team conventions that are not always compiler-required, but are strongly recommended for readability, maintenance, and editor/tool integration.

- Naming conventions for variables and parameters are documented in [[3. Data Types]].
- Method structure and style conventions are documented in [[8. Writing Methods]].
- Library packaging/help/icon conventions are documented in [[9. Writing Libraries]].
- Operator, scope, and syntax specifics are documented in [[2. Syntax]] and [[4. Operators]].

Use this page as a high-level index, and the linked pages above for implementation details.

---

## Additional Resources

- [[Creating a VS Code Extension (for HSL)]] — Technical notes on how this extension was built.
- [[1. A Quick Guide to Getting Started]] — End-to-end process guide for method development.
- [[12. Saving and Exporting]] — Standalone best practices for versioning, backups, and package export.
- [[8. Writing Methods]] — Recommended structure, style, and maintainability practices for HSL methods.
