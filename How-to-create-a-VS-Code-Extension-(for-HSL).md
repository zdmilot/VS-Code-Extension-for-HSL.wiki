Below is a **from-scratch, working VS Code extension plan** for **HSL (Hamilton Standard Language)** that:

* adds **syntax highlighting** (TextMate grammar)
* enforces **“declarations must be at the top”** (custom diagnostics / lint)
* recognizes **HSL keywords / types / comments / preprocessor-ish directives**
* opens **.hsl**, **.hs_**, **.sub** as HSL
* adds **Run Current Method** that executes
  `"C:\Program Files (x86)\Hamilton\Bin\HxRun.exe" "<full path to current .hsl>"`

  <details>
  <summary>Why "New Extension" over "New Language Support"?</summary>
  
  It only generates the static editor pieces (TextMate grammar, language config, snippets, file associations). It won't give you diagnostics/lint rules, flow/program rules, a "Run with HxRun.exe" command, or language-server features. If you want behavior, not just highlighting, start with a New Extension (TypeScript).
  </details>


---

## 0) What we’re building (MVP → “full blown”)

**Phase A (MVP, 1–2 hrs):**

1. Language extension (syntax + brackets + comments)
2. File associations: `.hsl`, `.hs_`, `.sub`
3. Command: **HSL: Run Current Method** (calls HxRun.exe)
4. Lint rules (diagnostics):

   * **Method must exist exactly once** and **cannot have arguments** (HSL requirement) 
   * **Declarations must be at top of a block** (your requirement; also consistent with “declare before use”) 
   * **No global declarations after functions/method** (matches “includes → globals → functions → method” structure) 
   * (Optional heuristic) warn when `Trace(...)` appears to concatenate non-strings without `Translate(...)` / conversion.

**Phase B (Full-blown / language server):**

* Add an **LSP server** (Language Server Protocol) so you can do:

  * “Go to definition” for variables/functions
  * completions for keywords + library functions
  * deeper flow checks (your `Translate(...)` rule can become type-aware)
  * better parsing (Tree-sitter / Nearley / Chevrotain)

I’ll implement **Phase A fully** below, and I’ll structure it so **Phase B can be dropped in** cleanly.

---

## 1) Prereqs on your dev machine

Install:

* Node.js (LTS)
* VS Code
* Yeoman + VS Code extension generator

```bash
npm install -g yo generator-code vsce
```

---

## 2) Scaffold the extension

```bash
mkdir vscode-hsl
cd vscode-hsl
yo code
```

Pick:
**New Extension (TypeScript)**
* Name: `hsl-language-tools`
* Identifier: `hsl-language-tools`
* Description: `HSL syntax + diagnostics + run with HxRun`\
* Bundler: 'esbuild'
* Package Manager: 'npm'
*  Do you want to open the new folder with Visual
 Studio Code?: 'Open with `code`'

<details>
  <summary><b>Click to expand: Yeoman setup screenshots</b></summary>

  <br />

  <p align="center">
    <img
      src="https://github.com/user-attachments/assets/fe27fa7e-2521-43fe-b91a-a4b0f227565d"
      alt="yo code prompts for HSL extension scaffold"
      width="420"
    />
  </p>
</details>


---

## 3) Add the language contribution (syntax + file extensions)

Inside the extension root in VS Code, create the folders/directories and the files below:

### 3.1 `package.json` — language registration

Open `package.json` and add **contributes** entries like this (merge into existing JSON):

```json
{
  "name": "hsl-language-tools",
  "displayName": "HSL Language Tools",
  "description": "HSL syntax highlighting, diagnostics, and HxRun execution",
  "version": "0.0.1",
  "publisher": "Zachary Milot",
  "engines": {
    "vscode": "^1.80.0"
  },
  "categories": [
    "Programming Languages"
  ],
  "main": "./dist/extension.js",
  "contributes": {
    "languages": [
      {
        "id": "hsl",
        "aliases": [
          "HSL",
          "Hamilton Standard Language"
        ],
        "extensions": [
          ".hsl",
          ".hs_",
          ".sub"
        ],
        "configuration": "./language/language-configuration.json"
      }
    ],
    "grammars": [
      {
        "language": "hsl",
        "scopeName": "source.hsl",
        "path": "./syntaxes/hsl.tmLanguage.json"
      }
    ],
    "snippets": [
      {
        "language": "hsl",
        "path": "./snippets/hsl.json"
      }
    ],
    "commands": [
      {
        "command": "hsl.runCurrentMethod",
        "title": "HSL: Run Current Method (HxRun.exe)",
        "icon": "$(play)"
      }
    ],
    "menus": {
      "editor/title": [
        {
          "command": "hsl.runCurrentMethod",
          "group": "navigation",
          "when": "resourceLangId == hsl"
        }
      ]
    }
  },
  "scripts": {
    "vscode:prepublish": "npm run package",
    "compile": "node esbuild.js",
    "watch": "node esbuild.js --watch",
    "package": "node esbuild.js --minify",
    "check-types": "tsc --noEmit",
    "lint": "eslint src --ext ts",
    "test": "node ./out/test/runTest.js"
  },
  "devDependencies": {
    "@types/vscode": "^1.80.0",
    "@types/node": "18.x",
    "@typescript-eslint/eslint-plugin": "^6.7.0",
    "@typescript-eslint/parser": "^6.7.0",
    "eslint": "^8.49.0",
    "typescript": "^5.2.2",
    "ts-loader": "^9.4.4",
    "vscode-test": "^1.6.1",
    "esbuild": "^0.19.2"
  }
}
```

**Notes**

* `.hsl` and `.hs_` are standard HSL source extensions 
* `.sub` is your additional requirement (we’ll support it).

### 3.2 Language configuration (comments, brackets, autoclose)

Create `language/language-configuration.json`:

```json
{
  "comments": {
    "lineComment": "//",
    "blockComment": [ "/*", "*/" ]
  },
  "brackets": [
    ["{", "}"],
    ["[", "]"],
    ["(", ")"]
  ],
  "autoClosingPairs": [
    { "open": "{", "close": "}" },
    { "open": "[", "close": "]" },
    { "open": "(", "close": ")" },
    { "open": "\"", "close": "\"", "notIn": ["string", "comment"] }
  ],
  "surroundingPairs": [
    ["{", "}"],
    ["[", "]"],
    ["(", ")"],
    ["\"", "\""]
  ]
}
```

HSL comments are `//` and `/* ... */` (C-like) 



### 3.3 Syntax highlighting (TextMate grammar)

Create `syntaxes/hsl.tmLanguage.json`:

```json
{
  "scopeName": "source.hsl",
  "name": "HSL",
  "patterns": [
    { "include": "#comments" },
    { "include": "#preprocessor" },
    { "include": "#strings" },
    { "include": "#numbers" },
    { "include": "#keywords" },
    { "include": "#types" },
    { "include": "#functions" }
  ],
  "repository": {
    "comments": {
      "patterns": [
        {
          "name": "comment.block.hsl",
          "begin": "/\\*",
          "end": "\\*/"
        },
        {
          "name": "comment.line.double-slash.hsl",
          "match": "//.*$"
        }
      ]
    },

    "preprocessor": {
      "patterns": [
        {
          "name": "keyword.control.directive.hsl",
          "match": "^\\s*#\\s*(include|define|ifdef|ifndef|endif|pragma)\\b"
        },
        {
          "name": "string.quoted.double.hsl",
          "match": "(?<=#\\s*include\\s+)\"[^\"]*\""
        }
      ]
    },

    "strings": {
      "patterns": [
        {
          "name": "string.quoted.double.hsl",
          "begin": "\"",
          "end": "\"",
          "patterns": [
            { "name": "constant.character.escape.hsl", "match": "\\\\(n|t|r|v|f|a|b|\\\\|\"|'|x[0-9A-Fa-f]{2}|[0-9]{3})" }
          ]
        },
        { "name": "string.quoted.single.hsl", "match": "'([^'\\\\]|\\\\.)*'" }
      ]
    },

    "numbers": {
      "patterns": [
        { "name": "constant.numeric.hex.hsl", "match": "\\b0x[0-9A-Fa-f]+\\b" },
        { "name": "constant.numeric.float.hsl", "match": "\\b-?\\d+\\.\\d+([Ee]-?\\d+)?\\b" },
        { "name": "constant.numeric.int.hsl", "match": "\\b-?\\d+\\b" }
      ]
    },

    "keywords": {
      "patterns": [
        {
          "name": "keyword.control.hsl",
          "match": "\\b(abort|goto|resume|break|if|for|while|else|return|pause|next|loop|once|onerror)\\b"
        },
        {
          "name": "keyword.other.hsl",
          "match": "\\b(method|function|namespace|include|define|ifdef|ifndef|endif|pragma|static|global|private|debug|lock|unlock|synchronized)\\b"
        }
      ]
    },

    "types": {
      "patterns": [
        {
          "name": "storage.type.hsl",
          "match": "\\b(variable|string|sequence|device|dialog|object|timer|event|file|error|void|char|short|long|float|const|struct)\\b"
        },
        {
          "name": "constant.language.hsl",
          "match": "\\b(hslTrue|hslFalse|hslInfinite|hslRead|hslWrite|hslAppend|hslShow|hslHide|hslSynchronous|hslAsynchronous)\\b"
        }
      ]
    },

    "functions": {
      "patterns": [
        {
          "name": "support.function.hsl",
          "match": "\\b(Trace|Translate|IStr|FStr|IVal|FVal|MessageBox|InputBox|Shell)\\b"
        },
        {
          "name": "entity.name.function.hsl",
          "match": "\\b([A-Za-z_][A-Za-z0-9_]*)\\s*(?=\\()"
        }
      ]
    }
  }
}
```

Why these keywords/types?

* HSL reserved words list includes `method`, `function`, `namespace`, `variable`, `string`, `sequence`, etc. 
* It’s C-like statements/blocks with `;` and `{}` 


### 3.4 Tasks

Edit `.vscode/tasks.json`:

```json
// See https://go.microsoft.com/fwlink/?LinkId=733558
// for the documentation about the tasks.json format
{
	"version": "2.0.0",
	"tasks": [
		{
            "label": "watch",
            "dependsOn": [
                "npm: watch:tsc",
                "npm: watch:esbuild"
            ],
            "presentation": {
                "reveal": "never"
            },
            "group": {
                "kind": "build",
                "isDefault": true
            }
        },
        {
            "type": "npm",
            "script": "watch:esbuild",
            "group": "build",
            "problemMatcher": "$tsc-watch",
            "isBackground": true,
            "label": "npm: watch:esbuild",
            "presentation": {
                "group": "watch",
                "reveal": "never"
            }
        },
		{
            "type": "npm",
            "script": "watch:tsc",
            "group": "build",
            "problemMatcher": "$tsc-watch",
            "isBackground": true,
            "label": "npm: watch:tsc",
            "presentation": {
                "group": "watch",
                "reveal": "never"
            }
        },
		{
			"type": "npm",
			"script": "watch-tests",
			"problemMatcher": "$tsc-watch",
			"isBackground": true,
			"presentation": {
				"reveal": "never",
				"group": "watchers"
			},
			"group": "build"
		},
		{
			"label": "tasks: watch-tests",
			"dependsOn": [
				"npm: watch",
				"npm: watch-tests"
			],
			"problemMatcher": []
		}
	]
}

```

Most importantly the ```problemMatcher: $esbuild-watch```  needs to be replaced with the standard TypeScript matcher: ```problemMatcher: $tsc-watch```



### 3.4 Snippets (Trace, method skeleton, include)

Create `snippets/hsl.json`:

```json
{
  "Trace": {
    "prefix": "trace",
    "body": ["Trace(\"$1\");"],
    "description": "Trace a message"
  },
  "Method skeleton": {
    "prefix": "method",
    "body": [
      "namespace _Method {",
      "  method ${1:main}() void {",
      "    $0",
      "    return;",
      "  }",
      "}"
    ],
    "description": "Create an HSL method skeleton"
  },
  "Include": {
    "prefix": "inc",
    "body": ["namespace _Method { #include \"${1:Library\\\\Library.hsl}\" }"],
    "description": "Include an HSL library"
  }
}
```

---

## 4) Add “Run Current Method” (HxRun.exe)

HSL can shell out to run HxRun.exe (docs show HXRUN.EXE usage) . You want the fixed path:

`C:\Program Files (x86)\Hamilton\Bin\HxRun.exe`

### 4.1 Implement the command in `src/extension.ts`

  <details>
  <summary>Handling '''src/test/extensions.test.ts'''</summary>
  
 Eventually this will need to be changed, but leave it for now. This file is for automated testing (ensuring your code doesn't break later):
*Short term: Ignore it. It won't stop your extension from working.
*Long term: Don't delete it. If you decide to write tests (e.g., "does my linter correctly catch a declaration in the middle of a block?"), you'll want this file.
  </details>

Replace your generated `activate()` with this (or merge carefully):

```ts
import * as vscode from "vscode";
import * as cp from "child_process";
import * as path from "path";

const LANGUAGE_ID = "hsl";

// HSL declaration keywords (docs list these as types) :contentReference[oaicite:8]{index=8}
const DECL_KEYWORDS = new Set([
  "variable", "string", "sequence", "device", "dialog", "object", "timer", "event", "file", "error",
  "char", "short", "long", "float", "const", "struct"
]);

export function activate(context: vscode.ExtensionContext) {
  const diag = vscode.languages.createDiagnosticCollection("hsl");
  context.subscriptions.push(diag);

  // Lint on open/change/save
  context.subscriptions.push(
    vscode.workspace.onDidOpenTextDocument(doc => lintDocument(doc, diag)),
    vscode.workspace.onDidChangeTextDocument(e => lintDocument(e.document, diag)),
    vscode.workspace.onDidSaveTextDocument(doc => lintDocument(doc, diag))
  );

  // Run Current Method
  context.subscriptions.push(
    vscode.commands.registerCommand("hsl.runCurrentMethod", async () => {
      const editor = vscode.window.activeTextEditor;
      if (!editor) return;

      const doc = editor.document;
      if (doc.languageId !== LANGUAGE_ID) {
        vscode.window.showWarningMessage("Active file is not an HSL document.");
        return;
      }

      if (doc.isUntitled) {
        vscode.window.showWarningMessage("Please save the file before running.");
        return;
      }

      const hxRunPath = "C:\\Program Files (x86)\\Hamilton\\Bin\\HxRun.exe";
      const filePath = doc.fileName;

      // Create/Reuse a terminal for output
      const termName = "HSL HxRun";
      const term =
        vscode.window.terminals.find(t => t.name === termName) ||
        vscode.window.createTerminal(termName);

      term.show(true);

      // Quote paths to survive spaces
      const cmd = `"${hxRunPath}" "${filePath}"`;
      term.sendText(cmd);
    })
  );

  // Lint already-open docs on activation
  for (const doc of vscode.workspace.textDocuments) {
    lintDocument(doc, diag);
  }
}

function lintDocument(doc: vscode.TextDocument, diag: vscode.DiagnosticCollection) {
  if (doc.languageId !== LANGUAGE_ID) return;

  const text = doc.getText();
  const diagnostics: vscode.Diagnostic[] = [];

  // 1) Exactly one method, no args (HSL requires exactly one, and method cannot have args) :contentReference[oaicite:9]{index=9}
  const methodRegex = /\bmethod\s+([A-Za-z_][A-Za-z0-9_]*)\s*\(([^)]*)\)/g;
  let methodCount = 0;
  let m: RegExpExecArray | null;

  while ((m = methodRegex.exec(text)) !== null) {
    methodCount++;
    const methodArgs = (m[2] ?? "").trim();
    if (methodArgs.length > 0) {
      const start = doc.positionAt(m.index);
      const end = doc.positionAt(m.index + m[0].length);
      diagnostics.push(
        new vscode.Diagnostic(
          new vscode.Range(start, end),
          `HSL method must not have arguments (found: "${methodArgs}").`,
          vscode.DiagnosticSeverity.Error
        )
      );
    }
  }

  if (methodCount === 0) {
    diagnostics.push(
      new vscode.Diagnostic(
        new vscode.Range(new vscode.Position(0, 0), new vscode.Position(0, 1)),
        "No method found. An HSL program must have exactly one method.",
        vscode.DiagnosticSeverity.Error
      )
    );
  } else if (methodCount > 1) {
    diagnostics.push(
      new vscode.Diagnostic(
        new vscode.Range(new vscode.Position(0, 0), new vscode.Position(0, 1)),
        `Multiple methods found (${methodCount}). An HSL program must have exactly one method.`,
        vscode.DiagnosticSeverity.Error
      )
    );
  }

  // 2) Declarations must be at top of blocks + no global decls after function/method
  //    (matches your rule + typical structure: includes/globals/functions/method) :contentReference[oaicite:10]{index=10}
  lintDeclarationPlacement(doc, diagnostics);

  // 3) Optional heuristic: Trace concatenation should prefer Translate(...) for non-string
  //    (Your rule; not type-safe yet, but useful early)
  lintTraceTranslateHeuristic(doc, diagnostics);

  diag.set(doc.uri, diagnostics);
}

function lintDeclarationPlacement(doc: vscode.TextDocument, diagnostics: vscode.Diagnostic[]) {
  const lines = doc.getText().split(/\r?\n/);

  let braceDepth = 0;
  const seenNonDeclAtDepth = new Map<number, boolean>();

  // Track top-level order: once we see function/method at depth 0, disallow later top-level declarations
  let topLevelSeenCallable = false;

  for (let i = 0; i < lines.length; i++) {
    const raw = lines[i];
    const line = stripLineComments(raw).trim();
    if (!line) {
      braceDepth = updateBraceDepth(braceDepth, raw);
      continue;
    }

    // depth-0 ordering check
    if (braceDepth === 0) {
      if (/\b(function|method)\b/.test(line)) topLevelSeenCallable = true;

      if (topLevelSeenCallable && startsWithDecl(line)) {
        diagnostics.push(
          new vscode.Diagnostic(
            new vscode.Range(new vscode.Position(i, 0), new vscode.Position(i, raw.length)),
            "Global/namespace declarations should appear before any function/method definitions.",
            vscode.DiagnosticSeverity.Warning
          )
        );
      }
    }

    // block-level decl placement: once first non-declaration statement occurs in a block, flag later decls
    const seenNonDecl = seenNonDeclAtDepth.get(braceDepth) ?? false;
    const isDecl = startsWithDecl(line);

    if (!seenNonDecl) {
      if (!isDecl && !isBlockHeader(line)) {
        // first real statement at this depth
        seenNonDeclAtDepth.set(braceDepth, true);
      }
    } else {
      if (isDecl) {
        diagnostics.push(
          new vscode.Diagnostic(
            new vscode.Range(new vscode.Position(i, 0), new vscode.Position(i, raw.length)),
            "Declarations must appear before any executable statements in this block.",
            vscode.DiagnosticSeverity.Error
          )
        );
      }
    }

    braceDepth = updateBraceDepth(braceDepth, raw);

    // If we just entered a deeper block, reset state for that depth
    if (!seenNonDeclAtDepth.has(braceDepth)) {
      seenNonDeclAtDepth.set(braceDepth, false);
    }
  }
}

function lintTraceTranslateHeuristic(doc: vscode.TextDocument, diagnostics: vscode.Diagnostic[]) {
  const lines = doc.getText().split(/\r?\n/);

  for (let i = 0; i < lines.length; i++) {
    const raw = lines[i];
    const line = stripLineComments(raw);

    // Basic: Trace(...)
    const idx = line.indexOf("Trace(");
    if (idx < 0) continue;

    // Heuristic: if Trace has commas or '+' with bare identifiers, suggest Translate/IStr
    // Example from docs shows string building uses IStr() conversions :contentReference[oaicite:11]{index=11}
    const suspicious =
      /Trace\s*\(\s*[^"]*[A-Za-z_][A-Za-z0-9_]*\s*(\+|,)/.test(line) &&
      !/Translate\s*\(/.test(line) &&
      !/\b(IStr|FStr)\s*\(/.test(line);

    if (suspicious) {
      diagnostics.push(
        new vscode.Diagnostic(
          new vscode.Range(new vscode.Position(i, 0), new vscode.Position(i, raw.length)),
          "Trace appears to use non-string expressions. Consider wrapping with Translate(...) or using IStr()/FStr() conversions.",
          vscode.DiagnosticSeverity.Information
        )
      );
    }
  }
}

function stripLineComments(line: string) {
  const ix = line.indexOf("//");
  return ix >= 0 ? line.slice(0, ix) : line;
}

function startsWithDecl(trimmedLine: string) {
  const m = /^([A-Za-z_][A-Za-z0-9_]*)\b/.exec(trimmedLine);
  if (!m) return false;
  return DECL_KEYWORDS.has(m[1]);
}

function isBlockHeader(trimmedLine: string) {
  // Don’t treat these as “first executable statement”
  return /^(if|for|while|else|method|function|namespace)\b/.test(trimmedLine) ||
    /^\s*#\s*(include|define|ifdef|ifndef|endif|pragma)\b/.test(trimmedLine);
}

function updateBraceDepth(current: number, rawLine: string) {
  // naive but works well enough for MVP; later replace with real parser
  let depth = current;
  for (const ch of rawLine) {
    if (ch === "{") depth++;
    else if (ch === "}") depth = Math.max(0, depth - 1);
  }
  return depth;
}

export function deactivate() {}
```

What this gives you immediately:

* diagnostics enforcing:

  * **exactly one method** and **no args** 
  * **no declarations after executable statements in a block** (your rule)
  * **top-level declarations before any function/method** (matches the structure shown in docs) 
* a command that runs exactly:

  * `"C:\Program Files (x86)\Hamilton\Bin\HxRun.exe" "<current file path>"`


The final Folder structure should look like this
```plaintext
hsl-language-tools/
├── language/
│   └── language-configuration.json
├── syntaxes/
│   └── hsl.tmLanguage.json
├── snippets/
│   └── hsl.json
├── src/
│   └── extension.ts
└── package.json
```
---

## 5) How to Save, Package, and Install (The Workflow)
To Test Locally (Development Mode)
You don't "install" it while you are building it. You use the Extension Development Host:

In your project folder, press **F5** in VS Code (Run Extension) or go to the "Run and Debug" tab and click the Play button.
A new VS Code window will open. This window has your extension "side-loaded." In the new “Extension Development Host” window:

* open your `Method.hsl`
* ensure language mode is **HSL**: That should highlight and check syntax immediately.
* run command palette → **HSL: Run Current Method (HxRun.exe)**


<details>
  <summary>Do I have to reinstall every time I change code?</summary>
  
 No, but you have to restart the "Host" window.

Make your changes in src/extension.ts.

Save the file.

If you are debugging (F5), click the Green Arrow/Reload icon on the small floating debug toolbar (or press Ctrl+Shift+F5).

The "Extension Development Host" window will refresh with your new code. Note: If you only changed the tmLanguage.json (syntax), you usually have to reload the window (Developer: Reload Window in the command palette) to see changes.
  </details>
---

## 6) To Package (.vsix)
If you want to use the extension in VS Code without running the debugger:

1. Open your terminal in the project root.

2. Run: '''npx vsce package'''
*This creates a file named hsl-language-tools-0.0.1.vsix.

3. To install it: Open VS Code -> Extensions Tab -> Click the ... (top right) -> Install from VSIX...

**NOTE**: To Distribute to Others: Just send them the .vsix file. They can install it manually using the step above.



---

## 7) What we should do next to make it “full blown” (LSP roadmap)

Once MVP feels good, the next big win is a **real parser** + symbol table:

### LSP features to add

1. Parse `#include` graph (HSL uses includes heavily)
2. Build symbol tables per namespace (HSL namespace rules exist and are strict about being at global scope) 
3. Type inference:

   * `string`, `sequence`, etc. (core HSL data types) 
5. Make your `Translate(x)` rule type-aware:

   * warn when non-string is passed where a localized string is expected
6. Sequence-aware helpers:

   * completions for common sequence element functions
   * warnings for suspicious sequence usage patterns

### Parser options (best → simplest)

* **Tree-sitter** (best long-term for editor tooling)
* **Chevrotain** (TypeScript parser toolkit; great control)
* **Regex/state machine** (what we did now; good MVP but not enough forever)