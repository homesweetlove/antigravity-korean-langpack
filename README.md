<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<h1 align="center">Antigravity IDE Korean Language Pack Patcher</h1>

<p align="center">
  <strong>Korean localization (한글 패치 / 한국어 언어팩) for Google Antigravity IDE: editor UI, menus, and the AI agent panels</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity_IDE-Korean_Patch-blue?style=for-the-badge&logo=visualstudiocode" alt="Antigravity IDE Korean patch" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D16-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js 16 or newer" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

**Antigravity IDE Korean Language Pack Patcher** translates Google **Antigravity IDE** into Korean (Antigravity 한글화). The official VS Code Korean language pack covers the base editor, but Antigravity's own AI agent screens stay in English. This patcher fills the Korean translations from `ms-ceintl.vscode-language-pack-ko` into the editor's message file, then replaces Antigravity-specific strings in the workbench, the Jetski Agent UI, and the built-in Antigravity extension.

It is a file patcher, not a Marketplace extension: it edits files inside the Antigravity IDE installation and keeps a `.bak` copy of each original so you can restore English later.

## Features

- **Editor core in Korean**: writes the translations from the installed VS Code Korean language pack into `out/nls.messages.json` (menus, commands, dialogs).
- **Agent UI in Korean**: translates Agent and Cascade panel text, conversation history, Rules, Workflows, Skills, Plugins, Customizations, and MCP server controls.
- **Agent security settings in Korean**: Agent security mode (Full access, Sandboxed, Strict), terminal command auto execution, review policy, and file access labels.
- **Built-in extension strings**: translates Antigravity command titles, the Workflow Editor and Rule Editor names, and several setting descriptions in `extensions/antigravity/package.json`.
- **Checksum update**: recalculates the SHA-256 entries in `product.json` after patching, which is what the *"installation appears to be corrupt"* check compares against.
- **Backup and restore**: saves `.bak` copies before the first change; `restore.bat` copies them back.

## Requirements

1. **Antigravity IDE** installed ([antigravity.google](https://antigravity.google)).
2. **Node.js 16 or newer** (`package.json` declares `"node": ">=16"`), available as `node` on `PATH`.
3. **Korean Language Pack for Visual Studio Code** installed inside Antigravity IDE:
   1. Open Antigravity IDE.
   2. Open Extensions with `Ctrl + Shift + X`.
   3. Search for `Korean Language Pack for Visual Studio Code` and install it.

The core step looks for `ms-ceintl.vscode-language-pack-ko-*/translations/main.i18n.json` under `~/.antigravity-ide/extensions` and `~/.vscode/extensions`.

The one-click scripts are Windows batch files. The install-path lookup in `src/lib/paths.js` checks these Windows locations:

- `%LOCALAPPDATA%\Programs\Antigravity IDE\resources\app`
- `%ProgramFiles%\Antigravity IDE\resources\app`
- `%ProgramFiles(x86)%\Antigravity IDE\resources\app`

## Install the Korean patch (Windows)

### Option A: `apply_all.bat`

1. Close Antigravity IDE completely.
2. Get the repository:

   ```bash
   git clone https://github.com/homesweetlove/antigravity-korean-langpack.git
   cd antigravity-korean-langpack
   ```

   Or download the ZIP from GitHub and extract it.
3. Double-click `apply_all.bat`, or run it from Command Prompt.
4. When it prints `[OK] Patch completed successfully!`, start Antigravity IDE again, or run **Developer: Reload Window** from the Command Palette (`Ctrl + Shift + P`).

### Option B: npm or Node.js

From the repository folder, with Antigravity IDE closed:

```bash
npm run patch
```

`npm run patch` runs `node src/apply.js`, which runs these steps in order and stops at the first failure:

```bash
node src/patches/core.js
node src/patches/workbench.js
node src/patches/jetski.js
node src/patches/extension.js
node src/fix-checksums.js
```

To refresh only the checksums:

```bash
npm run fix-checksums
```

## Uninstall: restore the English UI

1. Close Antigravity IDE.
2. Double-click `restore.bat`, or run `npm run restore` (same as `node src/restore.js`).
3. Start Antigravity IDE again.

`src/restore.js` copies each existing `.bak` file back over the patched file and prints how many files it restored. It leaves the `.bak` files in place. If a backup is missing, that file is skipped.

## How the patch works

```mermaid
flowchart LR
  A["apply_all.bat<br/>or npm run patch"] --> B["core.js<br/>nls.messages.json"]
  B --> C["workbench.js<br/>workbench.desktop.main.js"]
  C --> D["jetski.js<br/>jetskiAgent/main.js"]
  D --> E["extension.js<br/>antigravity/package.json"]
  E --> F["fix-checksums.js<br/>product.json"]
  F --> G["Restart or reload<br/>Antigravity IDE"]
```

| Component | File under the IDE `resources/app` folder | What changes |
| :--- | :--- | :--- |
| Core messages | `out/nls.messages.json` | Base editor commands, menus, and dialogs, using the Korean language pack |
| Workbench | `out/vs/workbench/workbench.desktop.main.js` | Agent panels, conversation controls, Rules / Workflows / Skills labels, review and terminal policy labels |
| Jetski Agent | `out/jetskiAgent/main.js` | Agent security mode, terminal auto execution, MCP servers, hooks, workspaces, sign-in labels |
| Built-in extension | `extensions/antigravity/package.json` | Antigravity command titles, editor names, setting descriptions |
| Integrity checksums | `product.json` | SHA-256 checksums recalculated for the modified files |

Each patch step creates its `.bak` only if one does not already exist, and then builds the translated file **from that backup**, not from the file currently installed.

## Troubleshooting

<details>
<summary><strong>"The installation appears to be corrupt [Unsupported]" banner</strong></summary>

Run `npm run fix-checksums` (or `node src/fix-checksums.js`), or run `apply_all.bat` again. The script recomputes the SHA-256 checksums listed in `product.json` and writes the new values.
</details>

<details>
<summary><strong>Antigravity IDE updated and the UI is English again, or looks like the old version</strong></summary>

An IDE update replaces the patched files. Because every patch step rebuilds from the `.bak` saved on the first run, running `apply_all.bat` again after an update writes the **older** backed-up version back, translated.

To patch the updated install instead:

1. Close Antigravity IDE.
2. In the IDE's `resources/app` folder, delete the stale backups: `out/nls.messages.json.bak`, `out/vs/workbench/workbench.desktop.main.js.bak`, `out/jetskiAgent/main.js.bak`, `extensions/antigravity/package.json.bak`, and `product.json.bak`. After an update these hold the previous version, so do not restore them.
3. Run `apply_all.bat` again. It backs up the updated files and translates those.
</details>

<details>
<summary><strong>Core patch says the Korean language pack was not found</strong></summary>

The log reads `Korean language pack extension (ms-ceintl.vscode-language-pack-ko) not found.` Install **Korean Language Pack for Visual Studio Code** inside Antigravity IDE, then run the patcher again. `src/apply.js` stops when a step fails, so the later steps have not run yet.
</details>

<details>
<summary><strong>Antigravity IDE installation directory not found</strong></summary>

The scripts print `Antigravity IDE installation directory not found.` and list the paths they searched. Confirm Antigravity IDE is installed in one of the Windows locations listed under [Requirements](#requirements).
</details>

<details>
<summary><strong>`node` is not recognized</strong></summary>

`apply_all.bat` and `restore.bat` call `node`. Install Node.js 16 or newer and open a new Command Prompt so `node` is on `PATH`.
</details>

## Project structure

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

## Contributing

Translation fixes, bug reports, and requests for more UI strings are welcome. Open an [issue](https://github.com/homesweetlove/antigravity-korean-langpack/issues) or a pull request.

## License

[MIT License](LICENSE). This project is not affiliated with Google.
