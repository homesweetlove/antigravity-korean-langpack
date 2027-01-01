<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

<h1 align="center">Correcteur du pack de langue coréen d'Antigravity IDE</h1>

<p align="center">
  <strong>Localisation en coréen (한글 패치 / 한국어 언어팩) pour Google Antigravity IDE : interface de l'éditeur, menus et panneaux de l'agent IA</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity_IDE-Korean_Patch-blue?style=for-the-badge&logo=visualstudiocode" alt="Antigravity IDE Korean patch" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D16-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js 16 or newer" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

**Antigravity IDE Korean Language Pack Patcher** traduit Google **Antigravity IDE** en coréen (Antigravity 한글화). Le pack de langue coréen officiel de VS Code couvre l'éditeur de base, mais les écrans propres à l'agent IA d'Antigravity restent en anglais. Ce correcteur inscrit les traductions coréennes de `ms-ceintl.vscode-language-pack-ko` dans le fichier de messages de l'éditeur, puis remplace les chaînes propres à Antigravity dans le workbench, l'interface Jetski Agent et l'extension Antigravity intégrée.

Il s'agit d'un correcteur de fichiers, et non d'une extension Marketplace : il modifie des fichiers dans l'installation d'Antigravity IDE et conserve une copie `.bak` de chaque original afin que vous puissiez rétablir l'anglais plus tard.

## Fonctionnalités

- **Cœur de l'éditeur en coréen** : écrit les traductions du pack de langue coréen VS Code installé dans `out/nls.messages.json` (menus, commandes, boîtes de dialogue).
- **Interface de l'agent en coréen** : traduit le texte des panneaux Agent et Cascade, l'historique des conversations, Rules, Workflows, Skills, Plugins, Customizations et les contrôles du serveur MCP.
- **Paramètres de sécurité de l'agent en coréen** : Agent security mode (Full access, Sandboxed, Strict), exécution automatique des commandes du terminal, politique de revue et libellés d'accès aux fichiers.
- **Chaînes de l'extension intégrée** : traduit les titres de commandes Antigravity, les noms de Workflow Editor et Rule Editor, ainsi que plusieurs descriptions de paramètres dans `extensions/antigravity/package.json`.
- **Mise à jour des sommes de contrôle** : recalcule les entrées SHA-256 dans `product.json` après le correctif, ce que la vérification *"installation appears to be corrupt"* compare.
- **Sauvegarde et restauration** : enregistre des copies `.bak` avant la première modification ; `restore.bat` les recopie.

## Prérequis

1. **Antigravity IDE** installé ([antigravity.google](https://antigravity.google)).
2. **Node.js 16 ou plus récent** (`package.json` déclare `"node": ">=16"`), disponible en tant que `node` dans `PATH`.
3. **Korean Language Pack for Visual Studio Code** installé dans Antigravity IDE :
   1. Ouvrez Antigravity IDE.
   2. Ouvrez Extensions avec `Ctrl + Shift + X`.
   3. Recherchez `Korean Language Pack for Visual Studio Code` et installez-le.

L'étape du cœur recherche `ms-ceintl.vscode-language-pack-ko-*/translations/main.i18n.json` sous `~/.antigravity-ide/extensions` et `~/.vscode/extensions`.

Les scripts en un clic sont des fichiers batch Windows. La recherche du chemin d'installation dans `src/lib/paths.js` vérifie ces emplacements Windows :

- `%LOCALAPPDATA%\Programs\Antigravity IDE\resources\app`
- `%ProgramFiles%\Antigravity IDE\resources\app`
- `%ProgramFiles(x86)%\Antigravity IDE\resources\app`

## Installer le correctif coréen (Windows)

### Option A : `apply_all.bat`

1. Fermez complètement Antigravity IDE.
2. Récupérez le dépôt :

   ```bash
   git clone https://github.com/homesweetlove/antigravity-korean-langpack.git
   cd antigravity-korean-langpack
   ```

   Ou téléchargez le ZIP depuis GitHub et extrayez-le.
3. Double-cliquez sur `apply_all.bat`, ou exécutez-le depuis Command Prompt.
4. Lorsqu'il affiche `[OK] Patch completed successfully!`, relancez Antigravity IDE, ou exécutez **Developer: Reload Window** depuis la Command Palette (`Ctrl + Shift + P`).

### Option B : npm ou Node.js

Depuis le dossier du dépôt, Antigravity IDE étant fermé :

```bash
npm run patch
```

`npm run patch` exécute `node src/apply.js`, qui lance ces étapes dans l'ordre et s'arrête au premier échec :

```bash
node src/patches/core.js
node src/patches/workbench.js
node src/patches/jetski.js
node src/patches/extension.js
node src/fix-checksums.js
```

Pour actualiser uniquement les sommes de contrôle :

```bash
npm run fix-checksums
```

## Désinstallation : rétablir l'interface en anglais

1. Fermez Antigravity IDE.
2. Double-cliquez sur `restore.bat`, ou exécutez `npm run restore` (équivalent à `node src/restore.js`).
3. Relancez Antigravity IDE.

`src/restore.js` recopie chaque fichier `.bak` existant par-dessus le fichier corrigé et affiche le nombre de fichiers restaurés. Il laisse les fichiers `.bak` en place. Si une sauvegarde est absente, ce fichier est ignoré.

## Fonctionnement du correctif

```mermaid
flowchart LR
  A["apply_all.bat<br/>or npm run patch"] --> B["core.js<br/>nls.messages.json"]
  B --> C["workbench.js<br/>workbench.desktop.main.js"]
  C --> D["jetski.js<br/>jetskiAgent/main.js"]
  D --> E["extension.js<br/>antigravity/package.json"]
  E --> F["fix-checksums.js<br/>product.json"]
  F --> G["Restart or reload<br/>Antigravity IDE"]
```

| Composant | Fichier sous le dossier `resources/app` de l'IDE | Ce qui change |
| :--- | :--- | :--- |
| Messages du cœur | `out/nls.messages.json` | Commandes, menus et boîtes de dialogue de l'éditeur de base, à l'aide du pack de langue coréen |
| Workbench | `out/vs/workbench/workbench.desktop.main.js` | Panneaux de l'agent, contrôles de conversation, libellés Rules / Workflows / Skills, libellés de politique de revue et de terminal |
| Jetski Agent | `out/jetskiAgent/main.js` | Agent security mode, exécution automatique du terminal, serveurs MCP, hooks, workspaces, libellés de connexion |
| Extension intégrée | `extensions/antigravity/package.json` | Titres de commandes Antigravity, noms d'éditeurs, descriptions de paramètres |
| Sommes de contrôle d'intégrité | `product.json` | Sommes de contrôle SHA-256 recalculées pour les fichiers modifiés |

Chaque étape du correctif crée son `.bak` uniquement s'il n'existe pas déjà, puis construit le fichier traduit **à partir de cette sauvegarde**, et non à partir du fichier actuellement installé.

## Dépannage

<details>
<summary><strong>Bannière "The installation appears to be corrupt [Unsupported]"</strong></summary>

Exécutez `npm run fix-checksums` (ou `node src/fix-checksums.js`), ou relancez `apply_all.bat`. Le script recalcule les sommes de contrôle SHA-256 listées dans `product.json` et écrit les nouvelles valeurs.
</details>

<details>
<summary><strong>Antigravity IDE a été mis à jour et l'interface est de nouveau en anglais, ou ressemble à l'ancienne version</strong></summary>

Une mise à jour de l'IDE remplace les fichiers corrigés. Comme chaque étape du correctif reconstruit à partir du `.bak` enregistré lors de la première exécution, relancer `apply_all.bat` après une mise à jour réécrit la version **plus ancienne** sauvegardée, traduite.

Pour corriger plutôt l'installation mise à jour :

1. Fermez Antigravity IDE.
2. Dans le dossier `resources/app` de l'IDE, supprimez les sauvegardes obsolètes : `out/nls.messages.json.bak`, `out/vs/workbench/workbench.desktop.main.js.bak`, `out/jetskiAgent/main.js.bak`, `extensions/antigravity/package.json.bak` et `product.json.bak`. Après une mise à jour, elles contiennent la version précédente ; ne les restaurez donc pas.
3. Relancez `apply_all.bat`. Il sauvegarde les fichiers mis à jour et les traduit.
</details>

<details>
<summary><strong>Le correctif du cœur indique que le pack de langue coréen est introuvable</strong></summary>

Le journal affiche `Korean language pack extension (ms-ceintl.vscode-language-pack-ko) not found.` Installez **Korean Language Pack for Visual Studio Code** dans Antigravity IDE, puis relancez le correcteur. `src/apply.js` s'arrête lorsqu'une étape échoue, donc les étapes suivantes n'ont pas encore été exécutées.
</details>

<details>
<summary><strong>Répertoire d'installation d'Antigravity IDE introuvable</strong></summary>

Les scripts affichent `Antigravity IDE installation directory not found.` et listent les chemins recherchés. Vérifiez qu'Antigravity IDE est installé dans l'un des emplacements Windows listés sous [Prérequis](#prérequis).
</details>

<details>
<summary><strong>`node` n'est pas reconnu</strong></summary>

`apply_all.bat` et `restore.bat` appellent `node`. Installez Node.js 16 ou plus récent et ouvrez une nouvelle Command Prompt afin que `node` soit dans `PATH`.
</details>

## Structure du projet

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

## Contribution

Les corrections de traduction, les rapports de bogues et les demandes de chaînes d'interface supplémentaires sont les bienvenus. Ouvrez une [issue](https://github.com/homesweetlove/antigravity-korean-langpack/issues) ou une pull request.

## Licence

[MIT License](LICENSE). Ce projet n'est pas affilié à Google.
