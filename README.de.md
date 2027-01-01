<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

<h1 align="center">Antigravity IDE Korean Language Pack Patcher</h1>

<p align="center">
  <strong>Koreanische Lokalisierung (한글 패치 / 한국어 언어팩) für Google Antigravity IDE: Editor-Oberfläche, Menüs und die KI-Agenten-Panels</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity_IDE-Korean_Patch-blue?style=for-the-badge&logo=visualstudiocode" alt="Antigravity IDE Korean patch" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D16-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js 16 or newer" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

**Antigravity IDE Korean Language Pack Patcher** übersetzt Google **Antigravity IDE** ins Koreanische (Antigravity 한글화). Das offizielle koreanische VS-Code-Sprachpaket deckt den Basis-Editor ab, die eigenen KI-Agenten-Bildschirme von Antigravity bleiben jedoch auf Englisch. Dieser Patcher überträgt die koreanischen Übersetzungen aus `ms-ceintl.vscode-language-pack-ko` in die Nachrichtendatei des Editors und ersetzt anschließend Antigravity-spezifische Zeichenfolgen in der Workbench, der Jetski-Agent-Oberfläche und der integrierten Antigravity-Erweiterung.

Es handelt sich um einen Datei-Patcher, nicht um eine Marketplace-Erweiterung: Er bearbeitet Dateien in der Antigravity-IDE-Installation und behält eine `.bak`-Kopie jedes Originals, damit Sie später wieder Englisch herstellen können.

## Funktionen

- **Editor-Kern auf Koreanisch**: schreibt die Übersetzungen aus dem installierten koreanischen VS-Code-Sprachpaket nach `out/nls.messages.json` (Menüs, Befehle, Dialoge).
- **Agenten-Oberfläche auf Koreanisch**: übersetzt Texte der Agent- und Cascade-Panels, den Gesprächsverlauf, Rules, Workflows, Skills, Plugins, Customizations und MCP-Server-Steuerelemente.
- **Agenten-Sicherheitseinstellungen auf Koreanisch**: Agent security mode (Full access, Sandboxed, Strict), automatische Ausführung von Terminalbefehlen, Review-Richtlinie und Dateizugriffsbeschriftungen.
- **Zeichenfolgen der integrierten Erweiterung**: übersetzt Antigravity-Befehlstitel, die Namen von Workflow Editor und Rule Editor sowie mehrere Einstellungsbeschreibungen in `extensions/antigravity/package.json`.
- **Prüfsummenaktualisierung**: berechnet die SHA-256-Einträge in `product.json` nach dem Patchen neu; genau diese Werte vergleicht die Prüfung *"installation appears to be corrupt"*.
- **Sicherung und Wiederherstellung**: speichert `.bak`-Kopien vor der ersten Änderung; `restore.bat` kopiert sie zurück.

## Voraussetzungen

1. **Antigravity IDE** ist installiert ([antigravity.google](https://antigravity.google)).
2. **Node.js 16 oder neuer** (`package.json` deklariert `"node": ">=16"`), verfügbar als `node` in `PATH`.
3. **Korean Language Pack for Visual Studio Code** ist in Antigravity IDE installiert:
   1. Öffnen Sie Antigravity IDE.
   2. Öffnen Sie Extensions mit `Ctrl + Shift + X`.
   3. Suchen Sie nach `Korean Language Pack for Visual Studio Code` und installieren Sie es.

Der Kernschritt sucht nach `ms-ceintl.vscode-language-pack-ko-*/translations/main.i18n.json` unter `~/.antigravity-ide/extensions` und `~/.vscode/extensions`.

Die Ein-Klick-Skripte sind Windows-Batchdateien. Die Installationspfadsuche in `src/lib/paths.js` prüft diese Windows-Speicherorte:

- `%LOCALAPPDATA%\Programs\Antigravity IDE\resources\app`
- `%ProgramFiles%\Antigravity IDE\resources\app`
- `%ProgramFiles(x86)%\Antigravity IDE\resources\app`

## Koreanischen Patch installieren (Windows)

### Option A: `apply_all.bat`

1. Schließen Sie Antigravity IDE vollständig.
2. Holen Sie das Repository:

   ```bash
   git clone https://github.com/homesweetlove/antigravity-korean-langpack.git
   cd antigravity-korean-langpack
   ```

   Oder laden Sie das ZIP von GitHub herunter und entpacken Sie es.
3. Doppelklicken Sie auf `apply_all.bat`, oder führen Sie es über Command Prompt aus.
4. Wenn `[OK] Patch completed successfully!` ausgegeben wird, starten Sie Antigravity IDE erneut, oder führen Sie **Developer: Reload Window** über die Command Palette (`Ctrl + Shift + P`) aus.

### Option B: npm oder Node.js

Aus dem Repository-Ordner, bei geschlossener Antigravity IDE:

```bash
npm run patch
```

`npm run patch` führt `node src/apply.js` aus, das diese Schritte der Reihe nach ausführt und beim ersten Fehler stoppt:

```bash
node src/patches/core.js
node src/patches/workbench.js
node src/patches/jetski.js
node src/patches/extension.js
node src/fix-checksums.js
```

Um nur die Prüfsummen zu aktualisieren:

```bash
npm run fix-checksums
```

## Deinstallation: englische Oberfläche wiederherstellen

1. Schließen Sie Antigravity IDE.
2. Doppelklicken Sie auf `restore.bat`, oder führen Sie `npm run restore` aus (entspricht `node src/restore.js`).
3. Starten Sie Antigravity IDE erneut.

`src/restore.js` kopiert jede vorhandene `.bak`-Datei zurück über die gepatchte Datei und gibt aus, wie viele Dateien wiederhergestellt wurden. Die `.bak`-Dateien bleiben erhalten. Fehlt eine Sicherung, wird diese Datei übersprungen.

## So funktioniert der Patch

```mermaid
flowchart LR
  A["apply_all.bat<br/>or npm run patch"] --> B["core.js<br/>nls.messages.json"]
  B --> C["workbench.js<br/>workbench.desktop.main.js"]
  C --> D["jetski.js<br/>jetskiAgent/main.js"]
  D --> E["extension.js<br/>antigravity/package.json"]
  E --> F["fix-checksums.js<br/>product.json"]
  F --> G["Restart or reload<br/>Antigravity IDE"]
```

| Komponente | Datei unter dem IDE-Ordner `resources/app` | Was sich ändert |
| :--- | :--- | :--- |
| Kernnachrichten | `out/nls.messages.json` | Befehle, Menüs und Dialoge des Basis-Editors unter Verwendung des koreanischen Sprachpakets |
| Workbench | `out/vs/workbench/workbench.desktop.main.js` | Agenten-Panels, Gesprächssteuerung, Beschriftungen für Rules / Workflows / Skills, Beschriftungen für Review- und Terminalrichtlinie |
| Jetski Agent | `out/jetskiAgent/main.js` | Agent security mode, automatische Terminalausführung, MCP-Server, hooks, workspaces, Anmeldebeschriftungen |
| Integrierte Erweiterung | `extensions/antigravity/package.json` | Antigravity-Befehlstitel, Editornamen, Einstellungsbeschreibungen |
| Integritätsprüfsummen | `product.json` | Für die geänderten Dateien neu berechnete SHA-256-Prüfsummen |

Jeder Patch-Schritt erstellt seine `.bak` nur, wenn noch keine existiert, und baut die übersetzte Datei anschließend **aus dieser Sicherung**, nicht aus der aktuell installierten Datei.

## Fehlerbehebung

<details>
<summary><strong>Banner "The installation appears to be corrupt [Unsupported]"</strong></summary>

Führen Sie `npm run fix-checksums` (oder `node src/fix-checksums.js`) aus, oder führen Sie `apply_all.bat` erneut aus. Das Skript berechnet die in `product.json` aufgeführten SHA-256-Prüfsummen neu und schreibt die neuen Werte.
</details>

<details>
<summary><strong>Antigravity IDE wurde aktualisiert und die Oberfläche ist wieder Englisch oder sieht wie die alte Version aus</strong></summary>

Ein IDE-Update ersetzt die gepatchten Dateien. Da jeder Patch-Schritt aus der beim ersten Lauf gespeicherten `.bak` neu aufbaut, schreibt ein erneutes Ausführen von `apply_all.bat` nach einem Update die **ältere** gesicherte Version übersetzt zurück.

So patchen Sie stattdessen die aktualisierte Installation:

1. Schließen Sie Antigravity IDE.
2. Löschen Sie im Ordner `resources/app` der IDE die veralteten Sicherungen: `out/nls.messages.json.bak`, `out/vs/workbench/workbench.desktop.main.js.bak`, `out/jetskiAgent/main.js.bak`, `extensions/antigravity/package.json.bak` und `product.json.bak`. Nach einem Update enthalten diese die vorherige Version, stellen Sie sie daher nicht wieder her.
3. Führen Sie `apply_all.bat` erneut aus. Es sichert die aktualisierten Dateien und übersetzt diese.
</details>

<details>
<summary><strong>Der Kern-Patch meldet, dass das koreanische Sprachpaket nicht gefunden wurde</strong></summary>

Das Protokoll lautet `Korean language pack extension (ms-ceintl.vscode-language-pack-ko) not found.` Installieren Sie **Korean Language Pack for Visual Studio Code** in Antigravity IDE und führen Sie den Patcher erneut aus. `src/apply.js` stoppt, wenn ein Schritt fehlschlägt, daher sind die späteren Schritte noch nicht gelaufen.
</details>

<details>
<summary><strong>Installationsverzeichnis von Antigravity IDE nicht gefunden</strong></summary>

Die Skripte geben `Antigravity IDE installation directory not found.` aus und listen die durchsuchten Pfade auf. Bestätigen Sie, dass Antigravity IDE an einem der unter [Voraussetzungen](#voraussetzungen) aufgeführten Windows-Speicherorte installiert ist.
</details>

<details>
<summary><strong>`node` wird nicht erkannt</strong></summary>

`apply_all.bat` und `restore.bat` rufen `node` auf. Installieren Sie Node.js 16 oder neuer und öffnen Sie eine neue Command Prompt, damit `node` in `PATH` liegt.
</details>

## Projektstruktur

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

## Mitwirken

Übersetzungskorrekturen, Fehlerberichte und Anfragen nach weiteren UI-Zeichenfolgen sind willkommen. Öffnen Sie ein [Issue](https://github.com/homesweetlove/antigravity-korean-langpack/issues) oder einen Pull Request.

## Lizenz

[MIT License](LICENSE). Dieses Projekt steht in keiner Verbindung zu Google.
