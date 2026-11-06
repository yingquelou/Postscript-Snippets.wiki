# PostScript Programming Language

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/yingquelou.postscriptsnippets?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=yingquelou.postscriptsnippets)
[![Open VSX](https://img.shields.io/open-vsx/v/yingquelou/postscriptsnippets?label=Open%20VSX)](https://open-vsx.org/extension/yingquelou/postscriptsnippets)
[![License: LGPL-3.0](https://img.shields.io/badge/license-LGPL--3.0-blue)](https://github.com/yingquelou/Postscript-Snippets/blob/main/LICENSE)

<img src="images/icon.png" width="88" align="right" alt="Extension icon">

A Visual Studio Code extension for **PostScript** (Ghostscript): syntax highlighting, a language server with
intelligent completion, 460+ operator snippets, and a debugger that runs PostScript files with Ghostscript.

Works in **VS Code** as well as **VSCodium**, Eclipse Theia, Gitpod and other editors that use the Open VSX registry.

---

## Installation

**VS Code** — install from the [Marketplace](https://marketplace.visualstudio.com/items?itemName=yingquelou.postscriptsnippets), or from the command line:

```bash
code --install-extension yingquelou.postscriptsnippets
```

**VSCodium / Theia / Gitpod (Open VSX)** — install from [Open VSX](https://open-vsx.org/extension/yingquelou/postscriptsnippets), or from the command line:

```bash
codium --install-extension yingquelou.postscriptsnippets
```

Both registries receive the exact same VSIX. The extension is bundled with esbuild and ships all of its dependencies,
so nothing extra is downloaded at install time.

---

## Requirements

**Ghostscript** must be installed and available on `PATH`, or its full path specified in the settings. It is used by compilation, by the debugger, by `Validate with Ghostscript` and by `Generate Build Trace`.

Automatic detection order:

- **Windows**: `gswin64c` → `gswin32c` → `gs`
- **macOS/Linux**: `gs`

> Downloads and per-platform instructions: [Installation](Usage-Guide#installation) in the Usage Guide.

---

## Features

| Feature | Description |
|---------|-------------|
| ✨ **Syntax Highlighting** | PostScript grammar for `.ps` and `.eps` files (`source.postscript` scope, aliases PostScript / GhostScript) |
| 📑 **Document Outline** | Arrays, dictionaries, procedures, strings, names and numbers, from the built-in language server; mark-consuming operators keep their operands as children |
| 🔎 **Go to Definition** | Token-level index of `/name … def` pairs across the workspace; unsaved buffers are offered before the copy on disk |
| ✅ **Ghostscript Validation** | Run the file — or its whole build unit — through the real interpreter; failures land on the line that produced them |
| 🧭 **Build Trace** | Replay the configured build and record the real execution order in `.postscript/build-trace.json` |
| 📝 **Code Snippets** | 460+ snippets across 23 operator categories, plus error and custom entries |
| 🐞 **Debugger** | Ghostscript integration with breakpoints, stepping and debug console output |
| 🔧 **PostScript Compilation** | Compile from the editor title bar or the command palette into a dedicated terminal |
| 📁 **Project Configuration** | `postscript.config.json` for per-file dependencies, build arguments and custom interpreter paths |
| 🧠 **Intelligent Completion** | Enhanced sorting, subsequence matching and snippet integration |
| 🔍 **Enhanced Detection** | Ghostscript auto-detection with validation and fallback strategies |

---

## Quick Usage

1. Open a `.ps` or `.eps` file
2. Use the **Outline** view for document structure
3. Press **F5** to start debugging with Ghostscript
4. Click the compile button in the editor title bar to compile
5. Create `postscript.config.json` in your project root for custom build configuration
6. Run `PostScript: Validate with Ghostscript` to check the file against the interpreter
7. Run `PostScript: Generate Build Trace` to record the real execution order of the build

If a project closes marks with an operator the defaults do not know about (Ghostscript's own `pdfwrite` sources use `error` and `.dicttomark`), list it in `postscript.parser.markConsumingOperators`.

---

## Preview

![Debug UI Preview](images/panel.png)

![Drawing Debug Preview](images/draw.gif)

---

## 📚 Documentation

- [Usage Guide](Usage-Guide) — complete user guide (English)
- [使用指南](Usage-Guide-ZH) — 完整使用指南（中文）
- [Overview](README) — project overview
- [中文文档](README.zh-CN) — 项目概述（中文）

### Quick Links

- [Installation](Usage-Guide#installation)
- [PostScript Compilation](Usage-Guide#postscript-compilation)
- [Validating and Tracing a Build](Usage-Guide#validating-and-tracing-a-build)
- [Go to Definition](Usage-Guide#go-to-definition-and-workspace-symbols)
- [Project Configuration](Usage-Guide#project-configuration)
- [Debugging Tutorial](Usage-Guide#debugging-postscript)
- [Keyboard Shortcuts](Usage-Guide#keyboard-shortcuts)
- [FAQ](Usage-Guide#faq)
- [Troubleshooting](Usage-Guide#troubleshooting)

---

## ❓ Need Help?

- Check the [FAQ](Usage-Guide#faq) for common questions
- Review the [Troubleshooting](Usage-Guide#troubleshooting) guide
- [Open an issue](https://github.com/yingquelou/Postscript-Snippets/issues) on GitHub
