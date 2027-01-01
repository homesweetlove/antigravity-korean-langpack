<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<h1 align="center">Antigravity IDE 한국어 언어팩 패처</h1>

<p align="center">
  <strong>Google Antigravity IDE용 한국어 현지화 (한글 패치 / 한국어 언어팩): 에디터 UI, 메뉴, AI 에이전트 패널</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity_IDE-Korean_Patch-blue?style=for-the-badge&logo=visualstudiocode" alt="Antigravity IDE Korean patch" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D16-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js 16 or newer" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

**Antigravity IDE 한국어 언어팩 패처**는 Google **Antigravity IDE**를 한국어로 번역합니다 (Antigravity 한글화). 공식 VS Code 한국어 언어팩은 기본 에디터를 다루지만, Antigravity 자체의 AI 에이전트 화면은 영어로 남습니다. 이 패처는 `ms-ceintl.vscode-language-pack-ko`의 한국어 번역을 에디터 메시지 파일에 채운 뒤, 워크벤치, Jetski Agent UI, 내장 Antigravity 확장에서 Antigravity 전용 문자열을 바꿉니다.

Marketplace 확장이 아니라 파일 패처입니다. Antigravity IDE 설치 안의 파일을 수정하고, 나중에 영어로 되돌릴 수 있도록 각 원본의 `.bak` 복사본을 보관합니다.

## 기능

- **에디터 코어 한국어화**: 설치된 VS Code 한국어 언어팩의 번역을 `out/nls.messages.json`에 기록합니다 (메뉴, 명령, 대화 상자).
- **에이전트 UI 한국어화**: Agent 및 Cascade 패널 텍스트, 대화 기록, Rules, Workflows, Skills, Plugins, Customizations, MCP 서버 컨트롤을 번역합니다.
- **에이전트 보안 설정 한국어화**: Agent security mode (Full access, Sandboxed, Strict), 터미널 명령 자동 실행, 검토 정책, 파일 접근 레이블.
- **내장 확장 문자열**: `extensions/antigravity/package.json`의 Antigravity 명령 제목, Workflow Editor 및 Rule Editor 이름, 여러 설정 설명을 번역합니다.
- **체크섬 갱신**: 패치 후 `product.json`의 SHA-256 항목을 다시 계산합니다. *"installation appears to be corrupt"* 검사가 비교하는 값이 이것입니다.
- **백업 및 복원**: 첫 변경 전에 `.bak` 복사본을 저장하고, `restore.bat`가 이를 다시 복사합니다.

## 요구 사항

1. **Antigravity IDE**가 설치되어 있어야 합니다 ([antigravity.google](https://antigravity.google)).
2. **Node.js 16 이상** (`package.json`에 `"node": ">=16"`으로 선언됨)이 `PATH`에서 `node`로 실행 가능해야 합니다.
3. Antigravity IDE 안에 **Korean Language Pack for Visual Studio Code**가 설치되어 있어야 합니다:
   1. Antigravity IDE를 엽니다.
   2. `Ctrl + Shift + X`로 Extensions를 엽니다.
   3. `Korean Language Pack for Visual Studio Code`를 검색해 설치합니다.

코어 단계는 `~/.antigravity-ide/extensions` 및 `~/.vscode/extensions` 아래에서 `ms-ceintl.vscode-language-pack-ko-*/translations/main.i18n.json`을 찾습니다.

원클릭 스크립트는 Windows 배치 파일입니다. `src/lib/paths.js`의 설치 경로 조회는 다음 Windows 위치를 확인합니다:

- `%LOCALAPPDATA%\Programs\Antigravity IDE\resources\app`
- `%ProgramFiles%\Antigravity IDE\resources\app`
- `%ProgramFiles(x86)%\Antigravity IDE\resources\app`

## 한국어 패치 설치 (Windows)

### 방법 A: `apply_all.bat`

1. Antigravity IDE를 완전히 종료합니다.
2. 저장소를 가져옵니다:

   ```bash
   git clone https://github.com/homesweetlove/antigravity-korean-langpack.git
   cd antigravity-korean-langpack
   ```

   또는 GitHub에서 ZIP을 내려받아 압축을 풉니다.
3. `apply_all.bat`를 더블 클릭하거나 Command Prompt에서 실행합니다.
4. `[OK] Patch completed successfully!`가 출력되면 Antigravity IDE를 다시 시작하거나, Command Palette (`Ctrl + Shift + P`)에서 **Developer: Reload Window**를 실행합니다.

### 방법 B: npm 또는 Node.js

Antigravity IDE를 종료한 상태에서 저장소 폴더에서:

```bash
npm run patch
```

`npm run patch`는 `node src/apply.js`를 실행하며, 다음 단계를 순서대로 실행하고 첫 실패에서 멈춥니다:

```bash
node src/patches/core.js
node src/patches/workbench.js
node src/patches/jetski.js
node src/patches/extension.js
node src/fix-checksums.js
```

체크섬만 새로 고치려면:

```bash
npm run fix-checksums
```

## 제거: 영어 UI 복원

1. Antigravity IDE를 종료합니다.
2. `restore.bat`를 더블 클릭하거나 `npm run restore`를 실행합니다 (`node src/restore.js`와 동일).
3. Antigravity IDE를 다시 시작합니다.

`src/restore.js`는 존재하는 각 `.bak` 파일을 패치된 파일 위에 다시 복사하고, 복원한 파일 수를 출력합니다. `.bak` 파일은 그대로 둡니다. 백업이 없으면 해당 파일은 건너뜁니다.

## 패치 동작 방식

```mermaid
flowchart LR
  A["apply_all.bat<br/>or npm run patch"] --> B["core.js<br/>nls.messages.json"]
  B --> C["workbench.js<br/>workbench.desktop.main.js"]
  C --> D["jetski.js<br/>jetskiAgent/main.js"]
  D --> E["extension.js<br/>antigravity/package.json"]
  E --> F["fix-checksums.js<br/>product.json"]
  F --> G["Restart or reload<br/>Antigravity IDE"]
```

| 구성 요소 | IDE `resources/app` 폴더 아래 파일 | 변경 내용 |
| :--- | :--- | :--- |
| 코어 메시지 | `out/nls.messages.json` | 한국어 언어팩을 사용한 기본 에디터 명령, 메뉴, 대화 상자 |
| 워크벤치 | `out/vs/workbench/workbench.desktop.main.js` | 에이전트 패널, 대화 컨트롤, Rules / Workflows / Skills 레이블, 검토 및 터미널 정책 레이블 |
| Jetski Agent | `out/jetskiAgent/main.js` | Agent security mode, 터미널 자동 실행, MCP 서버, hooks, workspaces, 로그인 레이블 |
| 내장 확장 | `extensions/antigravity/package.json` | Antigravity 명령 제목, 에디터 이름, 설정 설명 |
| 무결성 체크섬 | `product.json` | 수정된 파일에 대해 다시 계산된 SHA-256 체크섬 |

각 패치 단계는 `.bak`가 아직 없을 때만 만들고, 현재 설치된 파일이 아니라 **그 백업에서** 번역된 파일을 만듭니다.

## 문제 해결

<details>
<summary><strong>"The installation appears to be corrupt [Unsupported]" 배너</strong></summary>

`npm run fix-checksums` (또는 `node src/fix-checksums.js`)를 실행하거나 `apply_all.bat`를 다시 실행하세요. 스크립트는 `product.json`에 나열된 SHA-256 체크섬을 다시 계산하고 새 값을 기록합니다.
</details>

<details>
<summary><strong>Antigravity IDE를 업데이트했더니 UI가 다시 영어이거나 이전 버전처럼 보입니다</strong></summary>

IDE 업데이트는 패치된 파일을 교체합니다. 모든 패치 단계는 첫 실행 때 저장한 `.bak`에서 다시 만들기 때문에, 업데이트 후 `apply_all.bat`를 다시 실행하면 번역된 **이전** 백업 버전이 다시 기록됩니다.

업데이트된 설치를 패치하려면:

1. Antigravity IDE를 종료합니다.
2. IDE의 `resources/app` 폴더에서 오래된 백업을 삭제합니다: `out/nls.messages.json.bak`, `out/vs/workbench/workbench.desktop.main.js.bak`, `out/jetskiAgent/main.js.bak`, `extensions/antigravity/package.json.bak`, `product.json.bak`. 업데이트 후에는 이전 버전을 담고 있으므로 복원하지 마세요.
3. `apply_all.bat`를 다시 실행합니다. 업데이트된 파일을 백업하고 그 파일을 번역합니다.
</details>

<details>
<summary><strong>코어 패치가 한국어 언어팩을 찾지 못했다고 합니다</strong></summary>

로그에는 `Korean language pack extension (ms-ceintl.vscode-language-pack-ko) not found.`가 표시됩니다. Antigravity IDE 안에 **Korean Language Pack for Visual Studio Code**를 설치한 뒤 패처를 다시 실행하세요. `src/apply.js`는 한 단계가 실패하면 멈추므로, 이후 단계는 아직 실행되지 않은 상태입니다.
</details>

<details>
<summary><strong>Antigravity IDE 설치 디렉터리를 찾을 수 없습니다</strong></summary>

스크립트는 `Antigravity IDE installation directory not found.`를 출력하고 검색한 경로를 나열합니다. Antigravity IDE가 [요구 사항](#요구-사항)에 나열된 Windows 위치 중 하나에 설치되어 있는지 확인하세요.
</details>

<details>
<summary><strong>`node`를 인식할 수 없습니다</strong></summary>

`apply_all.bat`와 `restore.bat`는 `node`를 호출합니다. Node.js 16 이상을 설치하고 새 Command Prompt를 열어 `node`가 `PATH`에 있도록 하세요.
</details>

## 프로젝트 구조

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

## 기여

번역 수정, 버그 제보, 추가 UI 문자열 요청을 환영합니다. [issue](https://github.com/homesweetlove/antigravity-korean-langpack/issues) 또는 pull request를 열어 주세요.

## 라이선스

[MIT License](LICENSE). 이 프로젝트는 Google과 제휴되어 있지 않습니다.
