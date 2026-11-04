# PostScript Extension Usage Guide

Complete user documentation for the PostScript VSCode extension.

---

## 📋 Table of Contents
- [System Requirements](#system-requirements)
- [Installation](#installation)
- [Syntax Highlighting](#syntax-highlighting)
- [Document Outline](#document-outline)
- [Code Snippets](#code-snippets)
- [PostScript Compilation](#postscript-compilation)
- [Project Configuration](#project-configuration)
- [Debugging PostScript](#debugging-postscript)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Extension Configuration](#extension-configuration)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)

---

## 📦 System Requirements

### Software Requirements
- **Visual Studio Code**: Version 1.70.3 or later
- **Ghostscript**: Required for debugging functionality
  - **Windows**: `gswin64c.exe` or `gswin32c.exe`
  - **macOS/Linux**: `gs`

### Supported File Types
- `.ps` - PostScript source files
- `.eps` - Encapsulated PostScript files

---

## 🔧 Installation

### VS Code Marketplace (Recommended)
1. Open Visual Studio Code
2. Open the Extensions panel (**Ctrl+Shift+X** / **Cmd+Shift+X**)
3. Search for `PostScript Programming Language`
4. Click **Install**
5. Reload VS Code when prompted

Or from the command line:

```bash
code --install-extension yingquelou.postscriptsnippets
```

### Open VSX (VSCodium / Theia / Gitpod)
Both registries receive the exact same VSIX, so the two builds are identical.

1. Open the Extensions panel and search for `PostScript Programming Language`
2. Install from [Open VSX](https://open-vsx.org/extension/yingquelou/postscriptsnippets)

Or from the command line:

```bash
codium --install-extension yingquelou.postscriptsnippets
```

### Installing Ghostscript

#### Windows
1. Download Ghostscript from [ghostscript.com](https://ghostscript.com/releases/gsdnld.html)
2. Run the installer
3. Choose "Add Ghostscript to the system PATH" during installation
4. Restart VSCode

#### macOS
```bash
# Using Homebrew (recommended)
brew install ghostscript
```

#### Linux (Ubuntu/Debian)
```bash
sudo apt-get install ghostscript
```

#### Linux (Fedora/RHEL)
```bash
sudo dnf install ghostscript
```

---

## ✨ Syntax Highlighting

### Features
- ✅ **Operator Keyword Highlighting**: All PostScript operators are highlighted
- ✅ **String and Number Recognition**: Strings (three forms) and numbers
- ✅ **Comment Support**: Comments starting with `%` are properly highlighted
- ✅ **Nested Syntax**: Dictionaries `{ }`, arrays `[ ]`, and procedures are highlighted
- ✅ **Ghostscript Extensions**: Additional Ghostscript operators are supported

### Automatic Activation
Syntax highlighting is automatically enabled when opening `.ps` or `.eps` files. To manually set the language mode:
1. Click the language indicator in the bottom-right corner
2. Select **PostScript** from the list

---

## 📑 Document Outline

### Overview
The extension provides a structured document outline view to help you navigate complex PostScript files quickly.

### Supported Symbols
| Symbol Type | Icon | Description | Example |
|-------------|------|-------------|---------|
| Array | 📦 | PostScript array definitions | `[ 1 2 3 ]` |
| Dictionary | 📘 | Dictionaries and key-value pairs | `{ /key value }` |
| Procedure | ƒ | Procedure definitions | `{ ... } bind def` |
| String | 📝 | String literals | `(Hello World)` |
| Name | 🏷️ | Named definitions | `/myVar` |
| Number | 🔢 | Numeric constants | `42`, `3.14` |

### Usage
1. Open a PostScript file
2. Open the **Outline** panel on the sidebar (**Ctrl+Shift+O** / **Cmd+Shift+O**)
3. Click any symbol to jump directly to its location
4. Use the fold/unfold arrows to navigate the hierarchy

### Navigation Shortcuts
- **Ctrl+Shift+O**: Open outline panel
- **Type to filter**: Search for symbols
- **Enter**: Jump to selected symbol

---

## 📝 Code Snippets

### Overview
460+ PostScript snippets are included, generated from the operator tables and grouped into 23 operator categories
plus the error and custom entries. They are offered through the language server's completion list, so they appear
under the same `Ctrl+Space` menu as the operator documentation.

### Snippet Categories
| Category | Description | Examples |
|----------|-------------|----------|
| 🔢 Stack Operations | Stack manipulation and arithmetic | `dup`, `exch`, `add`, `mul`,... |
| 📚 Dictionary / Array Ops | Dictionary, array and packed array operations | `dict`, `begin`, `end`, `put`,... |
| 📜 String Handling | String manipulation and conversion | `length`, `getinterval`, `search`,... |
| 🎮 Flow Control | Control structures | `if`, `ifelse`, `for`, `loop`,... |
| 🖼️ Graphics | Path construction, painting, forms and patterns | `moveto`, `lineto`, `stroke`, `fill`,... |
| 🔤 Fonts | Glyph and font operations | `findfont`, `scalefont`, `setfont`,... |
| ⚙️ Memory & Resources | Virtual memory and resource management | `save`, `restore`, `defineresource`,... |
| 📄 Files & Devices | File I/O, device setup, interpreter parameters | `file`, `setpagedevice`, `setuserparams`,... |
| 🐛 Errors & Debugging | Error handling and debugging | `stop`, `quit`, `error`,... |

### Usage Steps
1. Type an operator prefix in your PostScript file
2. Press **Ctrl+Space** to trigger autocomplete
3. Use arrow keys to select the desired snippet
4. Press **Tab** to insert the snippet
5. Press **Tab** again to navigate between placeholders

### Example
```ps
% Type "for" then press Ctrl+Space
for  % Expands to:
     % { for } for
```

---

## 🔧 PostScript Compilation

### Overview
The extension provides a convenient way to compile PostScript files directly from the editor without needing to use the terminal.

### Quick Compilation
1. **Open a PostScript file** (`.ps` or `.eps`)
2. **Click the compile button** in the editor title bar (🎯 Run icon)
3. The compilation will execute in a dedicated "PostScript Compiler" terminal
4. View compilation output in the terminal panel

### Compile via Command Palette
1. Press **Ctrl+Shift+P** to open the Command Palette
2. Type "Compile PostScript"
3. Select "PostScript: Compile PostScript" (`postscriptsnippets.compilePostscript`)

### How It Works
- Uses your configured or automatically detected Ghostscript executable
- Adds `-dBATCH` for non-interactive mode (see [Argument Order](#argument-order) for the exact sequence)
- Supports additional arguments via project configuration
- Runs from your workspace root by default, or from `workingDirectory` when the matching entry defines one

### Argument Order
Ghostscript receives its operands in a fixed sequence, so the last file is always the one being compiled:

1. `buildArgs` from the matching `dependencies` entry
2. `-dBATCH` (added unless `-dBATCH` already appears in `buildArgs`, compared case-insensitively)
3. `globalDependencies` (resolved relative to the config file)
4. `workspaceDependencies`
5. `inputs` from the matching `dependencies` entry
6. The file currently open in the editor

The command is echoed into a terminal named **PostScript Compiler**, which is reused on subsequent runs.

---

## 📁 Project Configuration

### Overview
Create a `postscript.config.json` file in your project root to define custom build settings, dependencies, and per-file configurations.

### Configuration File Structure
```json
{
  "dependencies": [
    {
      "file": "main.ps",
      "inputs": ["lib1.ps", "lib2.ps"],
      "buildArgs": ["-dSAFER", "-dNOPAUSE"],
      "executable": "/path/to/gs",
      "workingDirectory": "./build"
    }
  ],
  "workspaceDependencies": [
    "shared-utils.ps",
    "constants.ps"
  ],
  "globalDependencies": [
    "/usr/local/share/ps/standard-lib.ps"
  ]
}
```

### Configuration Options

| Option | Type | Description |
|--------|------|-------------|
| `dependencies` | Array | Per-file compilation configuration |
| `workspaceDependencies` | Array | Files included for all compilations in this workspace |
| `globalDependencies` | Array | System-wide files included in all compilations |

### Per-File Dependency Configuration
Each entry in `dependencies` can have:
- `file`: The target PostScript file pattern or exact path
- `inputs`: Additional PostScript files to include before the main file
- `buildArgs`: Custom Ghostscript arguments for this file
- `executable`: Override Ghostscript executable path for this file
- `workingDirectory`: Custom working directory for compilation

### JSON Schema Validation
The extension provides JSON schema validation for `postscript.config.json` files, with autocompletion and validation built-in.

### Configuration Watcher
The extension automatically detects changes to `postscript.config.json` and reloads the configuration. You'll see an information message when changes are applied.

### Example Configuration
```json
{
  "dependencies": [
    {
      "file": "main.ps",
      "inputs": ["header.ps", "definitions.ps"],
      "buildArgs": ["-sDEVICE=pdfwrite", "-ooutput.pdf"],
      "workingDirectory": "./output"
    }
  ],
  "workspaceDependencies": ["common.ps"]
}
```

---

## 🐞 Debugging PostScript

### Prerequisites
✅ **Ghostscript must be installed** and available on the system PATH.

> Download Ghostscript: [https://ghostscript.com/releases/gsdnld.html](https://ghostscript.com/releases/gsdnld.html)

### Quick Debug Setup
1. Open the `.ps` file you want to debug
2. Open the **Run and Debug** panel (**Ctrl+Shift+D** / **Cmd+Shift+D**)
3. Click **create a launch.json file**
4. Select **PostScript (Ghostscript) Debugger** from the dropdown
5. Press **F5** to start debugging

### Launch Configuration
The `launch.json` file supports the following options:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `program` | string | `${file}` | PostScript file to run |
| `ghostscriptPath` | string | auto-detect | Ghostscript executable path |
| `cwd` | string | `${workspaceFolder}` | Working directory |
| `stopOnEntry` | boolean | false | Stop at entry point |
| `args` | array | [] | Additional arguments passed to GhostScript interpreter |

**Note**: Some GhostScript command line arguments may interfere with the extension debugger. Do not include them in `args` when debugging, for example: `-dBATCH`.

### Debug Operations
| Operation | Shortcut | Description |
|-----------|----------|-------------|
| **Set Breakpoint** | F9 | Toggle breakpoint on current line |
| **Continue** | F5 | Run until next breakpoint |
| **Step Over** | F10 | Execute next statement |
| **Stop Debugging** | Shift+F5 | Terminate the debugger |
| **Restart** | Ctrl+Shift+F5 | Restart debugging session |

### Run and Debug Panel

- **Variables Panel**
  
  Contains only three main PostScript stacks: operand stack, execution stack, and dictionary stack.

- **Watch Panel**
  
  Other PostScript standard stacks or variables can be added to the watch panel to preview their contents.
  For example: `statusdict`, `errordict`, `$error`,...

- **Others**

### Debug Output
All GhostScript stdout/stderr output appears in the **Debug Console** panel. You can view:
- Program output
- Error messages
- Stack trace information

**Note**: When typing PostScript code in the debug console, the behavior is the same as the watch panel - it only previews variables.

### Debug Error Capture

If there is an error in the PostScript code, the debugger will throw an error and indicate the PostScript token where the error occurred along with relevant error information. Note that if an error occurs inside a PostScript procedure, only the outermost PostScript procedure where the error occurred will be indicated.

### Debug Extension

- When your interpreter parameters specify a GhostScript output device, you can observe the view changes at each step during PostScript code rendering through the extension's debugging feature, diagnosing why the rendering result does not meet expectations.
- ...

---

## ⌨️ Keyboard Shortcuts

### General Shortcuts
| Action | Windows/Linux | macOS |
|--------|--------------|-------|
| Open Extensions Panel | Ctrl+Shift+X | Cmd+Shift+X |
| Open Command Palette | Ctrl+Shift+P | Cmd+Shift+P |
| Open Settings | Ctrl+, | Cmd+, |

### Navigation Shortcuts
| Action | Windows/Linux | macOS |
|--------|--------------|-------|
| Open Outline | Ctrl+Shift+O | Cmd+Shift+O |
| Go to Symbol | Ctrl+T | Cmd+T |

### Debug Shortcuts
| Action | Windows/Linux | macOS |
|--------|--------------|-------|
| Start/Continue Debugging | F5 | F5 |
| Set Breakpoint | F9 | F9 |
| Step Over | F10 | F10 |
| Stop Debugging | Shift+F5 | Shift+F5 |
| Restart | Ctrl+Shift+F5 | Cmd+Shift+F5 |

### Editor Shortcuts
| Action | Windows/Linux | macOS |
|--------|--------------|-------|
| Trigger Autocomplete | Ctrl+Space | Ctrl+Space |
| Open Run and Debug Panel | Ctrl+Shift+D | Cmd+Shift+D |

> The extension does not ship a document formatter, so **Format Document** is only meaningful if a separate
> PostScript formatter extension is installed.

---

## ⚙️ Extension Configuration

### Global Settings
Open Settings (**Ctrl+,** / **Cmd+,**) and search for `postscript` to configure the extension.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `postscript.interpreter.executable` | string | Auto-detect | Ghostscript executable path |

### Ghostscript Detection Priority
The extension searches for Ghostscript in the following order:
1. `ghostscriptPath` configured in `launch.json`
2. Executable path from VSCode global settings
3. Automatic PATH detection:
   - **Windows**: `gswin64c` → `gswin32c` → `gs`
   - **macOS/Linux**: `gs`

### Manual Configuration Example
```json
// .vscode/settings.json
{
  "postscript.interpreter.executable": "/usr/local/bin/gs"
}
```

### Launch Configuration Example
```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "postscript",
      "request": "launch",
      "name": "Launch PostScript",
      "program": "${file}",
      "cwd": "${workspaceFolder}",
      "ghostscriptPath": "/usr/local/bin/gs",
      "stopOnEntry": false,
      "args": ["-dSAFER"]
    }
  ]
}
```

---

## ❓ FAQ

### Q: Why doesn't the outline view show anything?
> The outline view requires plain text PostScript files. EPS files with binary data or embedded images cannot be parsed. Syntax highlighting will still work correctly.

### Q: Debug says Ghostscript not found?
> Verify Ghostscript is installed correctly by running `gs --version` in the terminal. If it works, try restarting VSCode. If not, manually specify the full executable path in the settings.

### Q: Breakpoints don't stop during debugging?
> Ensure breakpoints are set on executable code lines. Breakpoints set in comments (lines starting with `%`), blank lines, or inside PostScript procedures will not work.

### Q: Can I debug minified PostScript files?
> Standard PostScript code is supported. Heavily compressed or obfuscated code may not have correct line position mapping, making debugging difficult.

### Q: How do I enable syntax highlighting for `.eps` files?
> The extension automatically recognizes `.eps` files. If highlighting doesn't work, click the language indicator in the bottom-right corner and select **PostScript**.

### Q: How do I use code snippets?
> Type the operator name (or prefix) and press **Ctrl+Space** to see available snippets. Use arrow keys to select and **Tab** to insert.

### Q: Can I add custom snippets?
> Yes! Create a `.code-snippets` file in your `.vscode` folder or use the User Snippets feature in VSCode.

### Q: Does the extension support remote development?
> Yes, the extension works with VSCode Remote Development. Ensure Ghostscript is installed on the remote machine.

### Q: Can I use it in VSCodium, Theia or Gitpod?
> Yes. Those editors read the Open VSX registry, and the same VSIX is published there — see [Installation](#installation).
> The feature set is identical; only the update channel differs.

### Q: How do I update the extension?
> Let the editor handle it: **Extensions** panel → the extension → **Update**. Open VSX and the Marketplace are
> polled independently, so the two channels may briefly show different versions.

### Q: How do I use the compilation feature?
> After opening a PostScript file, click the run icon in the editor title bar, or use the "Compile PostScript" command from the command palette.

### Q: What is postscript.config.json?
> This is the project configuration file for defining project-level build settings, dependencies, and per-file custom configurations.

### Q: How do I customize compilation arguments?
> Add Ghostscript command-line arguments via the `buildArgs` array in your `postscript.config.json`.

### Q: Which Ghostscript is used for compilation?
> Same detection mechanism as debugging: checks configured path first, then auto-detects from system PATH.

### Q: Can I configure different build settings for different files?
> Yes! Configure custom settings per file pattern or exact file path in the `dependencies` array.

---

## 🆘 Troubleshooting

### Debug fails to start

**Symptom**: Debugger doesn't launch, shows error message.

**Solutions**:
1. **Verify Ghostscript Installation**: Run `gs --version` in the terminal to confirm Ghostscript is installed.
2. **Check PATH Configuration**: Ensure Ghostscript is in your system PATH or manually specify the path in settings.
3. **Restart VSCode**: Sometimes VSCode needs a restart to recognize new PATH entries.
4. **Check Developer Tools**: Open **Help > Toggle Developer Tools** and check the console for error messages.
5. **Verify File Extension**: Ensure the file has `.ps` extension and is not binary.

### Syntax highlighting not working

**Symptom**: Code appears in plain text without colors.

**Solutions**:
1. **Check File Extension**: Ensure the file ends with `.ps` or `.eps`.
2. **Verify Language Mode**: Click the language indicator in the bottom-right corner and select **PostScript**.
3. **Reload Window**: Press **Ctrl+Shift+P** and select **Reload Window**.
4. **Check for Conflicts**: Disable other PostScript extensions that may conflict.

### Outline view is empty

**Symptom**: Outline panel shows "No symbols found".

**Solutions**:
1. **Check File Type**: The file must be plain text PostScript (not binary EPS).
2. **Verify File Content**: Ensure the file contains valid PostScript code.
3. **Reload the Window**: Press **Ctrl+Shift+P**, select **Developer: Reload Window** — this restarts the language server along with the extension host.

### Code snippets not appearing

**Symptom**: Autocomplete doesn't show PostScript snippets.

**Solutions**:
1. **Check Language Mode**: Ensure the file is set to PostScript language mode.
2. **Trigger Autocomplete**: Press **Ctrl+Space** to manually trigger autocomplete.
3. **Check Snippet Settings**: Go to **Settings > Text Editor > Suggestions** and ensure snippets are enabled.

### Ghostscript errors during debugging

**Symptom**: Ghostscript reports errors during execution.

**Solutions**:
1. **Check PostScript Syntax**: Verify your code for syntax errors.
2. **Test with Ghostscript Directly**: Run `gs yourfile.ps` in the terminal to see detailed error messages.
3. **Use Ghostscript Flags**: Add `-dSAFER` or other flags in the `args` array of your launch configuration.

---

## 📚 Additional Resources

- **Ghostscript Documentation**: [https://www.ghostscript.com/doc/current/](https://www.ghostscript.com/doc/current/)
- **VSCode Debugging Guide**: [https://code.visualstudio.com/docs/editor/debugging](https://code.visualstudio.com/docs/editor/debugging)

---

🔗 Chinese Documentation: [Usage-Guide-ZH](Usage-Guide-ZH)