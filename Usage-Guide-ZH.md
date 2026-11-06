# PostScript 扩展使用指南

本文档面向 PostScript VSCode 扩展的最终用户，提供完整的使用说明与操作指南。

---

## 目录
- [系统要求](#系统要求)
- [安装扩展](#安装扩展)
- [语法高亮](#语法高亮)
- [代码大纲](#代码大纲文档符号)
- [跳转到定义与工作区符号](#跳转到定义与工作区符号)
- [代码片段](#代码片段)
- [PostScript 编译](#postscript-编译)
- [校验与构建追踪](#校验与构建追踪)
- [项目配置](#项目配置)
- [调试运行 PostScript](#调试运行-postscript)
- [快捷键列表](#快捷键列表)
- [扩展配置](#扩展配置)
- [常见问题](#常见问题)
- [故障排除](#故障排除)

---

## 系统要求

### 软件要求
- **Visual Studio Code**: 版本 1.70.3 或更高
- **Ghostscript**: 调试功能必需
  - **Windows**: `gswin64c.exe` 或 `gswin32c.exe`
  - **macOS/Linux**: `gs`

### 支持的文件类型
- `.ps` - PostScript 源文件
- `.eps` - Encapsulated PostScript 文件

---

## 安装扩展

### VS Code 市场安装（推荐）
1. 打开 Visual Studio Code
2. 打开扩展面板（**Ctrl+Shift+X** / **Cmd+Shift+X**）
3. 搜索 `PostScript Programming Language`
4. 点击 **安装**
5. 提示时重新加载 VS Code

或使用命令行：

```bash
code --install-extension yingquelou.postscriptsnippets
```

### Open VSX 安装（VSCodium / Theia / Gitpod）
两个注册表发布的是同一个 VSIX，功能完全一致。

1. 打开扩展面板，搜索 `PostScript Programming Language`
2. 从 [Open VSX](https://open-vsx.org/extension/yingquelou/postscriptsnippets) 安装

或使用命令行：

```bash
codium --install-extension yingquelou.postscriptsnippets
```

### 安装 Ghostscript

#### Windows
1. 从 [ghostscript.com](https://ghostscript.com/releases/gsdnld.html) 下载 Ghostscript
2. 运行安装程序
3. 安装时选择 "Add Ghostscript to the system PATH"
4. 重启 VSCode

#### macOS
```bash
# 使用 Homebrew（推荐）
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

## 语法高亮

### 功能特性
- ✅ **运算符关键字高亮**: 所有 PostScript 运算符都有高亮显示
- ✅ **字符串和数字识别**: 字符串(三种形式)和数字
- ✅ **注释支持**: 以 `%` 开头的注释正确高亮
- ✅ **嵌套语法**: 字典 `{ }`、数组 `[ ]` 和过程都有高亮
- ✅ **Ghostscript 扩展**: 支持额外的 Ghostscript 运算符

### 自动激活
打开 `.ps` 或 `.eps` 文件时自动启用语法高亮。手动设置语言模式：
1. 点击右下角的语言指示器
2. 从列表中选择 **PostScript**

---

## 代码大纲（文档符号）

### 概述
扩展提供结构化的文档大纲视图，帮助您快速导航复杂的 `PostScript` 文件。

会消费 mark 的算子（`cleartomark`、`pdfmark`）将从 mark 起收集的操作数保留为算子的子节点，因此常见的 pdfmark 写法 `[ /Title (x) /DOCINFO pdfmark` 会显示为完整的结构，而不是未闭合数组。若项目使用默认表不认识的算子闭合 mark，在 `postscript.parser.markConsumingOperators` 中声明即可（见[扩展配置](#扩展配置)）。

### 支持的符号类型
| 符号类型 | 图标 | 说明 | 示例 |
|---------|------|------|------|
| 数组 | 📦 | PostScript 数组定义 | `[ 1 2 3 ]` |
| 字典 | 📘 | 字典与键值对 | `{ /key value }` |
| 过程 | ƒ | 过程定义 | `{ ... } bind def` |
| 字符串 | 📝 | 字符串常量 | `(Hello World)` |
| 名称 | 🏷️ | 命名定义 | `/myVar` |
| 数字 | 🔢 | 数值常量 | `42`, `3.14` |

### 使用方法
1. 打开 `PostScript` 文件
2. 打开侧边栏的 **大纲** 面板（**Ctrl+Shift+O** / **Cmd+Shift+O**）
3. 点击任意符号直接跳转到其位置
4. 使用折叠/展开箭头导航层级结构

### 导航快捷键
- **Ctrl+Shift+O**: 打开大纲面板
- **输入搜索**: 过滤符号
- **Enter**: 跳转到选中的符号

---

## 跳转到定义与工作区符号

### 概述
语言服务器维护一份工作区内所有 `/name … def` 对的词元级索引，因此从一个文件中调用的过程可以追溯到定义它的文件。

### 使用方法
1. 光标置于名称上，按 **F12**（或 **Ctrl+点击** / **Cmd+点击**）跳转到定义
2. 按 **Ctrl+T** / **Cmd+T** 输入名称，跨工作区搜索符号

**未保存的缓冲区**中的定义会优先于磁盘上的副本列出，因此刚写完的过程无需保存即可被解析。

### 索引跟踪什么、不跟踪什么
- 匹配以 `def`、`bind def` 或 `load def` 形式写出的名称
- 不执行程序：运行期通过 `exec` 建立的别名、经 `put` 移动的值、由 `bind` 生成的定义，都属于静态索引看不到的部分
- 当静态视图与解释器不一致时，以 `PostScript: Validate with Ghostscript` 为准——它运行真实解释器并报告实际发生的结果

---

## 代码片段

### 概述
包含 460+ 个 PostScript 代码片段，由运算符表生成并归入 23 个运算符类别，另有错误处理与自定义条目。
片段通过语言服务器的补全列表提供，与运算符文档出现在同一个 `Ctrl+Space` 菜单中。

### 代码片段分类
| 分类 | 说明 | 示例 |
|------|------|------|
| 🔢 堆栈操作 | 堆栈操作和算术运算 | `dup`, `exch`, `add`, `mul`,... |
| 📚 字典／数组操作 | 字典、数组与紧缩数组操作 | `dict`, `begin`, `end`, `put`,... |
| 📜 字符串处理 | 字符串操作与类型转换 | `length`, `getinterval`, `search`,... |
| 🎮 流程控制 | 控制结构 | `if`, `ifelse`, `for`, `loop`,... |
| 🖼️ 图形绘制 | 路径构造、绘制、表单与图案 | `moveto`, `lineto`, `stroke`, `fill` ,...|
| 🔤 字体操作 | 字形与字体操作 | `findfont`, `scalefont`, `setfont`,... |
| ⚙️ 内存与资源 | 虚拟内存与资源管理 | `save`, `restore`, `defineresource`,... |
| 📄 文件与设备 | 文件读写、设备设置、解释器参数 | `file`, `setpagedevice`, `setuserparams`,... |
| 🐛 调试处理 | 错误处理和调试 | `stop`, `quit`, `error`,...|

### 使用步骤
1. 在 `PostScript` 文件中输入运算符前缀
2. 按 **Ctrl+Space** 触发自动补全
3. 使用箭头键选择所需的代码片段
4. 按 **Tab** 插入代码片段
5. 再次按 **Tab** 在占位符之间导航

### 示例
```ps
% 输入 "for" 然后按 Ctrl+Space
for  % 展开为:
     % { for } for
```

---

## PostScript 编译

### 概述
扩展提供了一种在编辑器中直接编译 PostScript 文件的便捷方式，无需使用终端。

### 快速编译
1. **打开 PostScript 文件** (`.ps` 或 `.eps`)
2. **点击编辑器标题栏的编译按钮** (🎯 运行图标)
3. 编译将在专用的 "PostScript Compiler" 终端中执行
4. 在终端面板中查看编译输出

### 通过命令面板编译
1. 按 **Ctrl+Shift+P** 打开命令面板
2. 输入 "Compile PostScript"
3. 选择 "PostScript: Compile PostScript"（命令 ID：`postscriptsnippets.compilePostscript`）

### 工作原理
- 使用您配置的或自动检测到的 Ghostscript 可执行文件
- 为非交互模式追加 `-dBATCH`（精确顺序见[参数顺序](#参数顺序)）
- 通过项目配置支持额外的参数
- 默认从工作区根目录运行；若匹配的配置项定义了 `workingDirectory`，则从该目录运行

### 参数顺序
Ghostscript 接收操作数的顺序是固定的，最后一个文件始终是当前编译的目标文件：

1. 匹配到的 `dependencies` 条目中的 `buildArgs`
2. `-dBATCH`（仅当 `buildArgs` 中尚未出现 `-dBATCH` 时追加，比较时不区分大小写）
3. `globalDependencies`（相对配置文件解析）
4. `workspaceDependencies`
5. 匹配到的 `dependencies` 条目中的 `inputs`
6. 编辑器中当前打开的文件

命令会被发送到一个名为 **PostScript Compiler** 的终端，后续编译复用同一个终端。

---

## 校验与构建追踪

### 概述
编译告诉你执行了哪条命令，这两个命令告诉你解释器实际做了什么。两者的项目配置解析方式与编译器完全一致，因此运行的是同一个构建单元——当前文件，或它所属的 `postscript.config.json` 条目。

### 用 Ghostscript 校验
从命令面板运行 **PostScript: Validate with Ghostscript**（`postscriptsnippets.validateWithGhostscript`）。

每次运行会先被分类，分类结果决定你看到什么：

| 运行结果 | 报告方式 |
|---------|---------|
| 干净运行 | 无诊断 |
| 被 `quit` 提前结束 | 视为成功，并标注为有意截断 |
| 结构化错误（`/undefined in foo`、`--stackunderflow--`） | 在产生错误的那一行给出诊断 |
| 仅有人类可读的错误信息 | 携带解释器消息的诊断 |
| 失败但无法归因 | 如实报告为无法归因，而不是钉到一个猜测的位置 |
| 解释器崩溃 | 报告为崩溃，与 PostScript 错误区分 |

栈上残留的 mark 与干净的栈分开报告——退出时留下的未闭合 `[` 和保持平衡的栈是两回事。

语言服务器的结构警告会依据这些证据分级：当解释器对**当前这份文档版本**干净运行时，未闭合 mark 的警告降为**提示**（`PS014`）；当该结构在合并后的构建流中平衡时降为**提示**（`PS012`）；只有静态层与解释器都无法背书时才是**警告**（`PS009`）。解析错误永不降级（`PS001`）。

### 生成构建追踪
运行 **PostScript: Generate Build Trace**（`postscriptsnippets.generateBuildTrace`）。

扩展会在 `userdict` 层遮蔽 `run` 并重放配置的构建，结果写入 `.postscript/build-trace.json`。追踪信息来自 stderr，因此**条目顺序就是真实执行顺序**，包括嵌套的 `run` 调用——这是静态依赖列表无法表达的。

### 按本地约定配置
若项目使用默认表不认识的算子闭合 mark，显式声明它。Ghostscript 自带的 pdfwrite 实现（发行版中 8335 行的 `ghostscript.ps`）是典型例子：它用 `error` 与 `.dicttomark` 闭合 mark，开箱即产生 62 条结构警告。加上两条即可消除其中 57 条：

```jsonc
// .vscode/settings.json
"postscript.parser.markConsumingOperators": [
  "cleartomark", "pdfmark", "error", ".dicttomark"
]
```

只写裸名即可——`//error` 会命中同一条目，因为立即名与裸名是同一个算子。剩余 5 条警告是静态层有意不建模的形状，由上面的分级机制交给解释器裁决。

---

## 项目配置

### 概述
在项目根目录创建 `postscript.config.json` 文件，以定义自定义构建设置、依赖项和每个文件的配置。

### 配置文件结构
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

### 配置选项

| 选项 | 类型 | 说明 |
|------|------|------|
| `dependencies` | 数组 | 每个文件的编译配置 |
| `workspaceDependencies` | 数组 | 此工作区所有编译包含的文件 |
| `globalDependencies` | 数组 | 所有编译包含的系统级文件 |

### 每个文件的依赖配置
`dependencies` 中的每个条目可以有：
- `file`：目标 PostScript 文件模式或精确路径
- `inputs`：在主文件之前包含的额外 PostScript 文件
- `buildArgs`：此文件的自定义 Ghostscript 参数
- `executable`：覆盖此文件的 Ghostscript 可执行文件路径
- `workingDirectory`：编译的自定义工作目录

### JSON Schema 验证
扩展为 `postscript.config.json` 文件提供了 JSON schema 验证，内置了自动补全和验证功能。

### 配置监视器
扩展会自动检测 `postscript.config.json` 的更改并重新加载配置。应用更改时会显示信息提示。

### 配置示例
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

## 调试运行 PostScript

### 前置要求
✅ **必须安装 Ghostscript** 并且在系统 PATH 中可用。

> 下载 Ghostscript: [https://ghostscript.com/releases/gsdnld.html](https://ghostscript.com/releases/gsdnld.html)

### 快速调试设置
1. 打开要调试的 `.ps` 文件
2. 打开 **运行和调试** 面板（**Ctrl+Shift+D** / **Cmd+Shift+D**）
3. 点击 **创建 launch.json 文件**
4. 从下拉菜单中选择 **PostScript (Ghostscript) Debugger**
5. 按 **F5** 开始调试

### 启动配置
`launch.json` 文件支持以下选项：

| 选项 | 类型 | 默认值 | 说明 |
|------|------|---------|------|
| `program` | string | `${file}` | 要运行的 PostScript 文件 |
| `ghostscriptPath` | string | 自动检测 | Ghostscript 可执行文件路径 |
| `cwd` | string | `${workspaceFolder}` | 工作目录 |
| `stopOnEntry` | boolean | false | 是否在入口点停止 |
| `args` | array | [] | 传递给 `GhostScript` 解释器的额外参数 |

注意:部分`GhostScript`解释器命令行参数会干扰扩展调试器的工作,请在需要调试时不要在`args`配置它们。例如:`-dBATCH`.

### 调试操作
| 操作 | 快捷键 | 说明 |
|------|--------|------|
| **设置断点** | F9 | 在当前行切换断点 |
| **继续** | F5 | 运行到下一个断点 |
| **单步跳过** | F10 | 执行下一条语句 |
| **停止调试** | Shift+F5 | 终止调试器 |
| **重启** | Ctrl+Shift+F5 | 重启调试会话 |

### 运行与调试面板

- 变量面板

  仅包含三个主要的`PostScript`栈：操作数栈、执行栈、字典栈

- 监视面板

  其它`PostScript`标准栈或变量可以添加在监视面板以预览其内容.
  例如：`statusdict`,`errordict`,`$error`,...

- 其它

### 调试输出
所有 `GhostScript` 的 stdout/stderr 输出显示在 **调试控制台** 面板中。您可以查看：
- 程序输出
- 错误消息
- 堆栈跟踪信息

注意：调试控制台交互输入的`PostScript`代码时的行为与监视面板一致,即仅预览变量

### 调试错误捕获

如果`PostScript`代码有错误,调试器将抛出错误,并指示发生错误的`PostScript token`及相关错误信息。注意如果错误发生在一个`PostScript`过程内部,将仅指示发生该错误的最外层`PostScript`过程。

### 调试拓展

- 当你的解释器参数指定了`GhostScript`的输出设备,通过扩展的调试功能你可以观察`PostScript`代码渲染过程中每一步的视图变化,诊断渲染结果不符合预期的原因。
- ...

---

## 快捷键列表

### 通用快捷键
| 操作 | Windows/Linux | macOS |
|------|--------------|-------|
| 打开扩展面板 | Ctrl+Shift+X | Cmd+Shift+X |
| 打开命令面板 | Ctrl+Shift+P | Cmd+Shift+P |
| 打开设置 | Ctrl+, | Cmd+, |

### 导航快捷键
| 操作 | Windows/Linux | macOS |
|------|--------------|-------|
| 打开大纲 | Ctrl+Shift+O | Cmd+Shift+O |
| 跳转到符号 | Ctrl+T | Cmd+T |

### 调试快捷键
| 操作 | Windows/Linux | macOS |
|------|--------------|-------|
| 开始/继续调试 | F5 | F5 |
| 设置断点 | F9 | F9 |
| 单步跳过 | F10 | F10 |
| 停止调试 | Shift+F5 | Shift+F5 |
| 重启 | Ctrl+Shift+F5 | Cmd+Shift+F5 |

### 编辑器快捷键
| 操作 | Windows/Linux | macOS |
|------|--------------|-------|
| 触发自动补全 | Ctrl+Space | Ctrl+Space |
| 打开运行和调试面板 | Ctrl+Shift+D | Cmd+Shift+D |

> 扩展本身不提供文档格式化器，因此「格式化文档」仅在另行安装了 PostScript 格式化扩展时才有意义。

---

## 扩展配置

### 全局设置
打开设置（**Ctrl+,** / **Cmd+,**）并搜索 `postscript` 来配置扩展。

| 设置项 | 类型 | 默认值 | 说明 |
|--------|------|---------|------|
| `postscript.interpreter.executable` | string | 自动检测 | Ghostscript 可执行文件路径 |
| `postscript.parser.markConsumingOperators` | string[] | `["cleartomark", "pdfmark"]` | 把栈弹到并包含最近一个 mark 的算子 |
| `postscript.parser.markSuspendingOperators` | string[] | `["clear"]` | 丢弃待处理 mark 而不消费它们的算子 |

### Mark 算子表
- **消费型**——算子闭合最近的 mark，从该 mark 起收集的内容归属于算子，不再报为未闭合数组；大纲中这些内容作为算子的子节点保留。
- **挂起型**——算子丢弃待处理的 mark，之前的 mark 不再被报告。

两张表都同时接受裸名与立即名（`//name` 命中同一条目）。默认表只收录语义上就是"闭合 mark"的算子。绑定到自定义过程的算子，例如 `/dupclose { ] ] } def`，闭合几个 mark 取决于运行期它指向的过程体，因此靠声明而非猜测，声明覆盖不到的部分交给 `Validate with Ghostscript` 裁决。

两个设置均为工作区级（`window` 作用域）：多根工作区中各文件夹的覆盖设置不会被读取。

### Ghostscript 检测优先级
扩展按以下顺序搜索 Ghostscript：
1. `launch.json` 中配置的 `ghostscriptPath`
2. VSCode 全局设置中的可执行路径
3. 自动 PATH 检测：
   - **Windows**: `gswin64c` → `gswin32c` → `gs`
   - **macOS/Linux**: `gs`

### 手动配置示例
```json
// .vscode/settings.json
{
  "postscript.interpreter.executable": "/usr/local/bin/gs"
}
```

### 启动配置示例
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

## 常见问题

### Q: 为什么大纲视图不显示内容？
> 大纲视图需要纯文本格式的 PostScript 文件。包含二进制数据或嵌入图像的 EPS 文件无法解析。语法高亮仍可正常工作。

### Q: 调试时提示找不到 Ghostscript？
> 通过在终端运行 `gs --version` 确认 Ghostscript 是否已正确安装。如果正常工作，尝试重启 VSCode。如果不行，在设置中手动指定完整的可执行文件路径。

### Q: 设置断点后调试不停下来？
> 请确保断点设置在可执行代码行。注释（以 `%` 开头的行）、空行以及`PostScript`过程内部即便设置了断点也不会起效。

### Q: 可以调试压缩的 PostScript 文件吗？
> 支持标准 PostScript 代码。经过极度压缩或混淆的代码可能无法正确识别行位置，导致调试困难。

### Q: 如何为 `.eps` 文件启用语法高亮？
> 扩展会自动识别 `.eps` 文件。如果高亮不工作，点击右下角的语言指示器并选择 **PostScript**。

### Q: 如何使用代码片段？
> 输入运算符名称（或前缀）并按 **Ctrl+Space** 查看可用的代码片段。使用箭头键选择并按 **Tab** 插入。

### Q: 可以添加自定义代码片段吗？
> 是的！在 `.vscode` 文件夹中创建 `.code-snippets` 文件或使用 VSCode 的用户代码片段功能。

### Q: 扩展支持远程开发吗？
> 是的，扩展支持 VSCode 远程开发。确保在远程机器上安装了 Ghostscript。

### Q: 可以在 VSCodium、Theia 或 Gitpod 中使用吗？
> 可以。这些编辑器读取 Open VSX 注册表，同一个 VSIX 已发布在那里 —— 见[安装扩展](#安装扩展)。
> 功能完全一致，仅更新渠道不同。

### Q: 如何更新扩展？
> 交给编辑器处理：**扩展**面板 → 该扩展 → **更新**。Open VSX 与 Marketplace 的检查是独立的，
> 因此短时间内两个渠道显示的版本可能不同。

### Q: 如何使用编译功能？
> 打开 PostScript 文件后，点击编辑器标题栏的运行图标，或使用命令面板中的"Compile PostScript"命令。

### Q: 什么是 postscript.config.json？
> 这是项目配置文件，用于定义项目级别的构建设置、依赖项和每个文件的自定义配置。

### Q: 如何自定义编译参数？
> 在 `postscript.config.json` 中，通过 `buildArgs` 数组添加 Ghostscript 命令行参数。

### Q: 编译功能使用哪个 Ghostscript？
> 与调试功能使用相同的检测机制：先检查配置中的路径，再自动检测系统 PATH 中的 Ghostscript。

### Q: 可以为不同的文件配置不同的构建设置吗？
> 可以！在 `dependencies` 数组中为每个文件模式或确切文件路径配置自定义设置。

### Q: 为什么 pdfmark 序列被报为未闭合数组？
> 它开启的 mark 由 `pdfmark` 闭合，而 `pdfmark` 已在默认消费表中。若项目用自定义算子闭合 mark，把该名称加入 `postscript.parser.markConsumingOperators`——例如 Ghostscript 自带 pdfwrite 使用的 `error` 与 `.dicttomark`。若实际运行是干净的，该警告会降级为提示而不会显示为错误。

### Q: 构建追踪文件写到哪里？
> 工作区内的 `.postscript/build-trace.json`。条目按 stderr 顺序排列，即真实执行顺序，包含嵌套的 `run` 调用。

---

## 故障排除

### 调试启动失败

**症状**: 调试器无法启动，显示错误消息。

**解决方案**:
1. **验证 Ghostscript 安装**: 在终端运行 `gs --version` 确认 Ghostscript 是否已安装。
2. **检查 PATH 配置**: 确保 Ghostscript 在系统 PATH 中，或在设置中手动指定路径。
3. **重启 VSCode**: 有时 VSCode 需要重启才能识别新的 PATH 条目。
4. **检查开发人员工具**: 打开 **帮助 > 切换开发人员工具** 并检查控制台中的错误消息。
5. **验证文件扩展名**: 确保文件有 `.ps` 扩展名且不是二进制文件。

### 语法高亮不工作

**症状**: 代码显示为纯文本，没有颜色。

**解决方案**:
1. **检查文件扩展名**: 确保文件以 `.ps` 或 `.eps` 结尾。
2. **验证语言模式**: 点击右下角的语言指示器并选择 **PostScript**。
3. **重新加载窗口**: 按 **Ctrl+Shift+P** 并选择 **重新加载窗口**。
4. **检查冲突**: 禁用可能冲突的其他 PostScript 扩展。

### 大纲视图为空

**症状**: 大纲面板显示 "未找到符号"。

**解决方案**:
1. **检查文件类型**: 文件必须是纯文本 PostScript（不是二进制 EPS）。
2. **验证文件内容**: 确保文件包含有效的 PostScript 代码。
3. **重新加载窗口**: 按 **Ctrl+Shift+P**，选择 **开发人员: 重新加载窗口** —— 这会连同扩展宿主一起重启语言服务器。

### 代码片段不显示

**症状**: 自动补全不显示 PostScript 代码片段。

**解决方案**:
1. **检查语言模式**: 确保文件设置为 PostScript 语言模式。
2. **触发自动补全**: 按 **Ctrl+Space** 手动触发自动补全。
3. **检查代码片段设置**: 转到 **设置 > 文本编辑器 > 建议** 并确保启用了代码片段。

### 调试时 Ghostscript 报错

**症状**: 执行过程中 Ghostscript 报告错误。

**解决方案**:
1. **检查 PostScript 语法**: 验证代码是否有语法错误。
2. **直接使用 Ghostscript 测试**: 在终端运行 `gs yourfile.ps` 查看详细的错误消息。
3. **使用 Ghostscript 标志**: 在启动配置的 `args` 数组中添加 `-dSAFER` 或其他标志。

---

## 相关资源

- **Ghostscript 文档**: [https://www.ghostscript.com/doc/current/](https://www.ghostscript.com/doc/current/)
- **VSCode 调试指南**: [https://code.visualstudio.com/docs/editor/debugging](https://code.visualstudio.com/docs/editor/debugging)

---

🔗 English Documentation: [Usage-Guide](Usage-Guide)