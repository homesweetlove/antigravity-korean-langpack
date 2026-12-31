<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<h1 align="center">Antigravity IDE 韓国語言語パックパッチャー</h1>

<p align="center">
  <strong>Google Antigravity IDE の韓国語ローカライズ（한글 패치 / 한국어 언어팩）: エディター UI、メニュー、AI エージェントパネル</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity_IDE-Korean_Patch-blue?style=for-the-badge&logo=visualstudiocode" alt="Antigravity IDE Korean patch" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D16-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js 16 or newer" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

**Antigravity IDE 韓国語言語パックパッチャー**は、Google **Antigravity IDE** を韓国語に翻訳します（Antigravity 한글화）。公式の VS Code 韓国語言語パックはベースエディターをカバーしますが、Antigravity 独自の AI エージェント画面は英語のままです。このパッチャーは `ms-ceintl.vscode-language-pack-ko` の韓国語訳をエディターのメッセージファイルに書き込み、続けて workbench、Jetski Agent UI、組み込み Antigravity 拡張の Antigravity 固有文字列を置き換えます。

Marketplace 拡張ではなく、ファイルパッチャーです。Antigravity IDE のインストール内のファイルを編集し、後から英語に戻せるよう各オリジナルの `.bak` コピーを保持します。

## 機能

- **エディターコアを韓国語化**: インストール済みの VS Code 韓国語言語パックの翻訳を `out/nls.messages.json` に書き込みます（メニュー、コマンド、ダイアログ）。
- **エージェント UI を韓国語化**: Agent および Cascade パネルのテキスト、会話履歴、Rules、Workflows、Skills、Plugins、Customizations、MCP サーバーのコントロールを翻訳します。
- **エージェントのセキュリティ設定を韓国語化**: Agent security mode（Full access、Sandboxed、Strict）、ターミナルコマンドの自動実行、レビューポリシー、ファイルアクセスのラベル。
- **組み込み拡張の文字列**: `extensions/antigravity/package.json` 内の Antigravity コマンドタイトル、Workflow Editor および Rule Editor の名前、いくつかの設定説明を翻訳します。
- **チェックサム更新**: パッチ後に `product.json` の SHA-256 エントリを再計算します。*"installation appears to be corrupt"* チェックが照合する値です。
- **バックアップと復元**: 最初の変更前に `.bak` コピーを保存し、`restore.bat` がそれらを書き戻します。

## 要件

1. **Antigravity IDE** がインストールされていること（[antigravity.google](https://antigravity.google)）。
2. **Node.js 16 以降**（`package.json` は `"node": ">=16"` を宣言）が `PATH` 上で `node` として利用できること。
3. Antigravity IDE 内に **Korean Language Pack for Visual Studio Code** がインストールされていること:
   1. Antigravity IDE を開きます。
   2. `Ctrl + Shift + X` で Extensions を開きます。
   3. `Korean Language Pack for Visual Studio Code` を検索してインストールします。

コア手順は `~/.antigravity-ide/extensions` および `~/.vscode/extensions` 配下の `ms-ceintl.vscode-language-pack-ko-*/translations/main.i18n.json` を探します。

ワンクリックスクリプトは Windows のバッチファイルです。`src/lib/paths.js` のインストールパス検索は、次の Windows の場所を確認します:

- `%LOCALAPPDATA%\Programs\Antigravity IDE\resources\app`
- `%ProgramFiles%\Antigravity IDE\resources\app`
- `%ProgramFiles(x86)%\Antigravity IDE\resources\app`

## 韓国語パッチのインストール（Windows）

### オプション A: `apply_all.bat`

1. Antigravity IDE を完全に終了します。
2. リポジトリを取得します:

   ```bash
   git clone https://github.com/homesweetlove/antigravity-korean-langpack.git
   cd antigravity-korean-langpack
   ```

   または GitHub から ZIP をダウンロードして展開します。
3. `apply_all.bat` をダブルクリックするか、Command Prompt から実行します。
4. `[OK] Patch completed successfully!` と表示されたら、Antigravity IDE を再度起動するか、Command Palette（`Ctrl + Shift + P`）から **Developer: Reload Window** を実行します。

### オプション B: npm または Node.js

Antigravity IDE を終了した状態で、リポジトリフォルダーから:

```bash
npm run patch
```

`npm run patch` は `node src/apply.js` を実行し、次の手順を順に実行して最初の失敗で停止します:

```bash
node src/patches/core.js
node src/patches/workbench.js
node src/patches/jetski.js
node src/patches/extension.js
node src/fix-checksums.js
```

チェックサムだけを更新する場合:

```bash
npm run fix-checksums
```

## アンインストール: 英語 UI の復元

1. Antigravity IDE を終了します。
2. `restore.bat` をダブルクリックするか、`npm run restore` を実行します（`node src/restore.js` と同じ）。
3. Antigravity IDE を再度起動します。

`src/restore.js` は存在する各 `.bak` ファイルをパッチ済みファイルに上書きコピーし、復元したファイル数を表示します。`.bak` ファイルはそのまま残します。バックアップがない場合、そのファイルはスキップされます。

## パッチの仕組み

```mermaid
flowchart LR
  A["apply_all.bat<br/>or npm run patch"] --> B["core.js<br/>nls.messages.json"]
  B --> C["workbench.js<br/>workbench.desktop.main.js"]
  C --> D["jetski.js<br/>jetskiAgent/main.js"]
  D --> E["extension.js<br/>antigravity/package.json"]
  E --> F["fix-checksums.js<br/>product.json"]
  F --> G["Restart or reload<br/>Antigravity IDE"]
```

| コンポーネント | IDE の `resources/app` フォルダー配下のファイル | 変更内容 |
| :--- | :--- | :--- |
| コアメッセージ | `out/nls.messages.json` | 韓国語言語パックを使ったベースエディターのコマンド、メニュー、ダイアログ |
| Workbench | `out/vs/workbench/workbench.desktop.main.js` | エージェントパネル、会話コントロール、Rules / Workflows / Skills のラベル、レビューおよびターミナルポリシーのラベル |
| Jetski Agent | `out/jetskiAgent/main.js` | Agent security mode、ターミナルの自動実行、MCP サーバー、hooks、workspaces、サインインのラベル |
| 組み込み拡張 | `extensions/antigravity/package.json` | Antigravity のコマンドタイトル、エディター名、設定の説明 |
| 整合性チェックサム | `product.json` | 変更したファイルについて再計算された SHA-256 チェックサム |

各パッチ手順は `.bak` がまだ存在しない場合にのみ作成し、現在インストールされているファイルではなく **そのバックアップから** 翻訳済みファイルを構築します。

## トラブルシューティング

<details>
<summary><strong>"The installation appears to be corrupt [Unsupported]" バナー</strong></summary>

`npm run fix-checksums`（または `node src/fix-checksums.js`）を実行するか、`apply_all.bat` を再度実行してください。スクリプトは `product.json` に記載された SHA-256 チェックサムを再計算し、新しい値を書き込みます。
</details>

<details>
<summary><strong>Antigravity IDE を更新したら UI が再び英語になった、または古いバージョンのように見える</strong></summary>

IDE の更新はパッチ済みファイルを置き換えます。各パッチ手順は初回実行時に保存した `.bak` から再構築するため、更新後に `apply_all.bat` を再度実行すると、翻訳された **古い** バックアップ版が書き戻されます。

更新後のインストールをパッチするには:

1. Antigravity IDE を終了します。
2. IDE の `resources/app` フォルダーで、古いバックアップを削除します: `out/nls.messages.json.bak`、`out/vs/workbench/workbench.desktop.main.js.bak`、`out/jetskiAgent/main.js.bak`、`extensions/antigravity/package.json.bak`、`product.json.bak`。更新後はこれらが以前のバージョンを保持しているため、復元しないでください。
3. `apply_all.bat` を再度実行します。更新されたファイルをバックアップし、それらを翻訳します。
</details>

<details>
<summary><strong>コアパッチが韓国語言語パックが見つからないと表示する</strong></summary>

ログには `Korean language pack extension (ms-ceintl.vscode-language-pack-ko) not found.` と出ます。Antigravity IDE 内に **Korean Language Pack for Visual Studio Code** をインストールしてから、パッチャーを再度実行してください。`src/apply.js` は手順が失敗すると停止するため、後続の手順はまだ実行されていません。
</details>

<details>
<summary><strong>Antigravity IDE のインストールディレクトリが見つからない</strong></summary>

スクリプトは `Antigravity IDE installation directory not found.` と表示し、検索したパスを列挙します。Antigravity IDE が [要件](#要件) に記載された Windows の場所のいずれかにインストールされていることを確認してください。
</details>

<details>
<summary><strong>`node` が認識されない</strong></summary>

`apply_all.bat` と `restore.bat` は `node` を呼び出します。Node.js 16 以降をインストールし、新しい Command Prompt を開いて `node` が `PATH` 上にあるようにしてください。
</details>

## プロジェクト構成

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

## 貢献

翻訳の修正、バグ報告、追加の UI 文字列のリクエストを歓迎します。[issue](https://github.com/homesweetlove/antigravity-korean-langpack/issues) または pull request を開いてください。

## ライセンス

[MIT License](LICENSE)。このプロジェクトは Google とは提携していません。
