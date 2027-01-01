<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<h1 align="center">Antigravity IDE 韩语语言包补丁工具</h1>

<p align="center">
  <strong>Google Antigravity IDE 的韩语本地化（한글 패치 / 한국어 언어팩）：编辑器 UI、菜单以及 AI 智能体面板</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity_IDE-Korean_Patch-blue?style=for-the-badge&logo=visualstudiocode" alt="Antigravity IDE Korean patch" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D16-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js 16 or newer" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

**Antigravity IDE 韩语语言包补丁工具** 将 Google **Antigravity IDE** 翻译为韩语（Antigravity 한글화）。官方 VS Code 韩语语言包覆盖基础编辑器，但 Antigravity 自身的 AI 智能体界面仍为英语。此补丁工具先把 `ms-ceintl.vscode-language-pack-ko` 中的韩语译文写入编辑器的消息文件，再替换 workbench、Jetski Agent UI 以及内置 Antigravity 扩展中的 Antigravity 专用字符串。

它是文件补丁工具，不是 Marketplace 扩展：它会编辑 Antigravity IDE 安装目录中的文件，并为每个原始文件保留 `.bak` 副本，以便之后恢复英语。

## 功能

- **编辑器核心韩语化**：将已安装的 VS Code 韩语语言包中的译文写入 `out/nls.messages.json`（菜单、命令、对话框）。
- **智能体 UI 韩语化**：翻译 Agent 和 Cascade 面板文本、对话历史、Rules、Workflows、Skills、Plugins、Customizations 以及 MCP 服务器控件。
- **智能体安全设置韩语化**：Agent security mode（Full access、Sandboxed、Strict）、终端命令自动执行、审查策略以及文件访问标签。
- **内置扩展字符串**：翻译 `extensions/antigravity/package.json` 中的 Antigravity 命令标题、Workflow Editor 和 Rule Editor 名称，以及若干设置说明。
- **校验和更新**：修补后重新计算 `product.json` 中的 SHA-256 条目，这也是 *"installation appears to be corrupt"* 检查所比对的值。
- **备份与恢复**：在首次更改前保存 `.bak` 副本；`restore.bat` 会把它们复制回去。

## 要求

1. 已安装 **Antigravity IDE**（[antigravity.google](https://antigravity.google)）。
2. **Node.js 16 或更新版本**（`package.json` 声明 `"node": ">=16"`），并且可在 `PATH` 上以 `node` 调用。
3. 已在 Antigravity IDE 内安装 **Korean Language Pack for Visual Studio Code**：
   1. 打开 Antigravity IDE。
   2. 使用 `Ctrl + Shift + X` 打开 Extensions。
   3. 搜索 `Korean Language Pack for Visual Studio Code` 并安装。

核心步骤会在 `~/.antigravity-ide/extensions` 和 `~/.vscode/extensions` 下查找 `ms-ceintl.vscode-language-pack-ko-*/translations/main.i18n.json`。

一键脚本是 Windows 批处理文件。`src/lib/paths.js` 中的安装路径查找会检查以下 Windows 位置：

- `%LOCALAPPDATA%\Programs\Antigravity IDE\resources\app`
- `%ProgramFiles%\Antigravity IDE\resources\app`
- `%ProgramFiles(x86)%\Antigravity IDE\resources\app`

## 安装韩语补丁（Windows）

### 方式 A：`apply_all.bat`

1. 完全关闭 Antigravity IDE。
2. 获取仓库：

   ```bash
   git clone https://github.com/homesweetlove/antigravity-korean-langpack.git
   cd antigravity-korean-langpack
   ```

   或从 GitHub 下载 ZIP 并解压。
3. 双击 `apply_all.bat`，或从 Command Prompt 运行。
4. 当它打印 `[OK] Patch completed successfully!` 时，再次启动 Antigravity IDE，或从 Command Palette（`Ctrl + Shift + P`）运行 **Developer: Reload Window**。

### 方式 B：npm 或 Node.js

在 Antigravity IDE 已关闭的情况下，从仓库文件夹运行：

```bash
npm run patch
```

`npm run patch` 会运行 `node src/apply.js`，按顺序执行以下步骤，并在第一次失败时停止：

```bash
node src/patches/core.js
node src/patches/workbench.js
node src/patches/jetski.js
node src/patches/extension.js
node src/fix-checksums.js
```

若只刷新校验和：

```bash
npm run fix-checksums
```

## 卸载：恢复英语 UI

1. 关闭 Antigravity IDE。
2. 双击 `restore.bat`，或运行 `npm run restore`（与 `node src/restore.js` 相同）。
3. 再次启动 Antigravity IDE。

`src/restore.js` 会把每个已存在的 `.bak` 文件复制回已修补的文件之上，并打印恢复了多少个文件。它会保留 `.bak` 文件。如果缺少某个备份，则跳过该文件。

## 补丁的工作方式

```mermaid
flowchart LR
  A["apply_all.bat<br/>or npm run patch"] --> B["core.js<br/>nls.messages.json"]
  B --> C["workbench.js<br/>workbench.desktop.main.js"]
  C --> D["jetski.js<br/>jetskiAgent/main.js"]
  D --> E["extension.js<br/>antigravity/package.json"]
  E --> F["fix-checksums.js<br/>product.json"]
  F --> G["Restart or reload<br/>Antigravity IDE"]
```

| 组件 | IDE `resources/app` 文件夹下的文件 | 变更内容 |
| :--- | :--- | :--- |
| 核心消息 | `out/nls.messages.json` | 使用韩语语言包的基础编辑器命令、菜单和对话框 |
| Workbench | `out/vs/workbench/workbench.desktop.main.js` | 智能体面板、对话控件、Rules / Workflows / Skills 标签、审查和终端策略标签 |
| Jetski Agent | `out/jetskiAgent/main.js` | Agent security mode、终端自动执行、MCP 服务器、hooks、workspaces、登录标签 |
| 内置扩展 | `extensions/antigravity/package.json` | Antigravity 命令标题、编辑器名称、设置说明 |
| 完整性校验和 | `product.json` | 为已修改文件重新计算的 SHA-256 校验和 |

每个补丁步骤仅在尚不存在 `.bak` 时创建它，然后 **从该备份** 构建翻译后的文件，而不是从当前已安装的文件构建。

## 故障排除

<details>
<summary><strong>"The installation appears to be corrupt [Unsupported]" 横幅</strong></summary>

运行 `npm run fix-checksums`（或 `node src/fix-checksums.js`），或再次运行 `apply_all.bat`。脚本会重新计算 `product.json` 中列出的 SHA-256 校验和并写入新值。
</details>

<details>
<summary><strong>Antigravity IDE 更新后 UI 又变回英语，或看起来像旧版本</strong></summary>

IDE 更新会替换已修补的文件。由于每个补丁步骤都从首次运行时保存的 `.bak` 重建，因此更新后再次运行 `apply_all.bat` 会把翻译后的 **较旧** 备份版本写回去。

若要改为修补更新后的安装：

1. 关闭 Antigravity IDE。
2. 在 IDE 的 `resources/app` 文件夹中删除过期备份：`out/nls.messages.json.bak`、`out/vs/workbench/workbench.desktop.main.js.bak`、`out/jetskiAgent/main.js.bak`、`extensions/antigravity/package.json.bak` 和 `product.json.bak`。更新后这些文件保存的是先前版本，因此不要还原它们。
3. 再次运行 `apply_all.bat`。它会备份更新后的文件并翻译这些文件。
</details>

<details>
<summary><strong>核心补丁提示未找到韩语语言包</strong></summary>

日志显示 `Korean language pack extension (ms-ceintl.vscode-language-pack-ko) not found.`。请先在 Antigravity IDE 内安装 **Korean Language Pack for Visual Studio Code**，然后再次运行补丁工具。`src/apply.js` 在某一步失败时会停止，因此后续步骤尚未运行。
</details>

<details>
<summary><strong>找不到 Antigravity IDE 安装目录</strong></summary>

脚本会打印 `Antigravity IDE installation directory not found.` 并列出已搜索的路径。请确认 Antigravity IDE 安装在 [要求](#要求) 中列出的某个 Windows 位置。
</details>

<details>
<summary><strong>无法识别 `node`</strong></summary>

`apply_all.bat` 和 `restore.bat` 会调用 `node`。请安装 Node.js 16 或更新版本，并打开新的 Command Prompt，使 `node` 位于 `PATH` 上。
</details>

## 项目结构

```
antigravity-korean-langpack/
├── apply_all.bat          # One-click patch (Windows)
├── restore.bat            # One-click restore (Windows)
├── package.json           # npm scripts: patch / restore / fix-checksums
├── README.md              # English
├── README.ko.md           # 한국어
└── src/
    ├── apply.js           # Runs every patch step in order
    ├── restore.js         # Copies original files back from .bak backups
    ├── fix-checksums.js   # Recalculates product.json checksums
    ├── lib/
    │   └── paths.js       # Finds the IDE install and the Korean language pack
    └── patches/
        ├── core.js        # out/nls.messages.json
        ├── workbench.js   # out/vs/workbench/workbench.desktop.main.js
        ├── jetski.js      # out/jetskiAgent/main.js
        └── extension.js   # extensions/antigravity/package.json
```

## 贡献

欢迎提交翻译修正、错误报告以及更多 UI 字符串请求。请打开 [issue](https://github.com/homesweetlove/antigravity-korean-langpack/issues) 或 pull request。

## 许可证

[MIT License](LICENSE)。本项目与 Google 无关联。
