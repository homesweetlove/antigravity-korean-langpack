<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<h1 align="center">Parcheador del paquete de idioma coreano de Antigravity IDE</h1>

<p align="center">
  <strong>Localización al coreano (한글 패치 / 한국어 언어팩) para Google Antigravity IDE: interfaz del editor, menús y paneles del agente de IA</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity_IDE-Korean_Patch-blue?style=for-the-badge&logo=visualstudiocode" alt="Antigravity IDE Korean patch" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D16-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js 16 or newer" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

**Antigravity IDE Korean Language Pack Patcher** traduce Google **Antigravity IDE** al coreano (Antigravity 한글화). El paquete de idioma coreano oficial de VS Code cubre el editor base, pero las pantallas propias del agente de IA de Antigravity permanecen en inglés. Este parcheador rellena las traducciones al coreano de `ms-ceintl.vscode-language-pack-ko` en el archivo de mensajes del editor y, a continuación, sustituye las cadenas específicas de Antigravity en el workbench, la interfaz de Jetski Agent y la extensión integrada de Antigravity.

Es un parcheador de archivos, no una extensión de Marketplace: edita archivos dentro de la instalación de Antigravity IDE y conserva una copia `.bak` de cada original para que pueda restaurar el inglés más adelante.

## Características

- **Núcleo del editor en coreano**: escribe las traducciones del paquete de idioma coreano de VS Code instalado en `out/nls.messages.json` (menús, comandos, diálogos).
- **Interfaz del agente en coreano**: traduce el texto de los paneles Agent y Cascade, el historial de conversación, Rules, Workflows, Skills, Plugins, Customizations y los controles del servidor MCP.
- **Ajustes de seguridad del agente en coreano**: Agent security mode (Full access, Sandboxed, Strict), ejecución automática de comandos de terminal, política de revisión y etiquetas de acceso a archivos.
- **Cadenas de la extensión integrada**: traduce los títulos de comandos de Antigravity, los nombres de Workflow Editor y Rule Editor, y varias descripciones de ajustes en `extensions/antigravity/package.json`.
- **Actualización de sumas de comprobación**: recalcula las entradas SHA-256 de `product.json` después del parche, que es lo que compara la comprobación *"installation appears to be corrupt"*.
- **Copia de seguridad y restauración**: guarda copias `.bak` antes del primer cambio; `restore.bat` las vuelve a copiar.

## Requisitos

1. **Antigravity IDE** instalado ([antigravity.google](https://antigravity.google)).
2. **Node.js 16 o posterior** (`package.json` declara `"node": ">=16"`), disponible como `node` en `PATH`.
3. **Korean Language Pack for Visual Studio Code** instalado dentro de Antigravity IDE:
   1. Abra Antigravity IDE.
   2. Abra Extensions con `Ctrl + Shift + X`.
   3. Busque `Korean Language Pack for Visual Studio Code` e instálelo.

El paso del núcleo busca `ms-ceintl.vscode-language-pack-ko-*/translations/main.i18n.json` en `~/.antigravity-ide/extensions` y `~/.vscode/extensions`.

Los scripts de un clic son archivos por lotes de Windows. La búsqueda de la ruta de instalación en `src/lib/paths.js` comprueba estas ubicaciones de Windows:

- `%LOCALAPPDATA%\Programs\Antigravity IDE\resources\app`
- `%ProgramFiles%\Antigravity IDE\resources\app`
- `%ProgramFiles(x86)%\Antigravity IDE\resources\app`

## Instalar el parche en coreano (Windows)

### Opción A: `apply_all.bat`

1. Cierre Antigravity IDE por completo.
2. Obtenga el repositorio:

   ```bash
   git clone https://github.com/homesweetlove/antigravity-korean-langpack.git
   cd antigravity-korean-langpack
   ```

   O descargue el ZIP desde GitHub y extráigalo.
3. Haga doble clic en `apply_all.bat`, o ejecútelo desde Command Prompt.
4. Cuando imprima `[OK] Patch completed successfully!`, vuelva a iniciar Antigravity IDE, o ejecute **Developer: Reload Window** desde Command Palette (`Ctrl + Shift + P`).

### Opción B: npm o Node.js

Desde la carpeta del repositorio, con Antigravity IDE cerrado:

```bash
npm run patch
```

`npm run patch` ejecuta `node src/apply.js`, que ejecuta estos pasos en orden y se detiene en el primer fallo:

```bash
node src/patches/core.js
node src/patches/workbench.js
node src/patches/jetski.js
node src/patches/extension.js
node src/fix-checksums.js
```

Para actualizar solo las sumas de comprobación:

```bash
npm run fix-checksums
```

## Desinstalación: restaurar la interfaz en inglés

1. Cierre Antigravity IDE.
2. Haga doble clic en `restore.bat`, o ejecute `npm run restore` (igual que `node src/restore.js`).
3. Vuelva a iniciar Antigravity IDE.

`src/restore.js` copia cada archivo `.bak` existente de nuevo sobre el archivo parcheado e imprime cuántos archivos restauró. Deja los archivos `.bak` en su sitio. Si falta una copia de seguridad, se omite ese archivo.

## Cómo funciona el parche

```mermaid
flowchart LR
  A["apply_all.bat<br/>or npm run patch"] --> B["core.js<br/>nls.messages.json"]
  B --> C["workbench.js<br/>workbench.desktop.main.js"]
  C --> D["jetski.js<br/>jetskiAgent/main.js"]
  D --> E["extension.js<br/>antigravity/package.json"]
  E --> F["fix-checksums.js<br/>product.json"]
  F --> G["Restart or reload<br/>Antigravity IDE"]
```

| Componente | Archivo bajo la carpeta `resources/app` del IDE | Qué cambia |
| :--- | :--- | :--- |
| Mensajes del núcleo | `out/nls.messages.json` | Comandos, menús y diálogos del editor base, usando el paquete de idioma coreano |
| Workbench | `out/vs/workbench/workbench.desktop.main.js` | Paneles del agente, controles de conversación, etiquetas de Rules / Workflows / Skills, etiquetas de política de revisión y de terminal |
| Jetski Agent | `out/jetskiAgent/main.js` | Agent security mode, ejecución automática de terminal, servidores MCP, hooks, workspaces, etiquetas de inicio de sesión |
| Extensión integrada | `extensions/antigravity/package.json` | Títulos de comandos de Antigravity, nombres de editores, descripciones de ajustes |
| Sumas de comprobación de integridad | `product.json` | Sumas de comprobación SHA-256 recalculadas para los archivos modificados |

Cada paso del parche crea su `.bak` solo si aún no existe y, a continuación, construye el archivo traducido **a partir de esa copia de seguridad**, no del archivo instalado en ese momento.

## Solución de problemas

<details>
<summary><strong>Banner "The installation appears to be corrupt [Unsupported]"</strong></summary>

Ejecute `npm run fix-checksums` (o `node src/fix-checksums.js`), o vuelva a ejecutar `apply_all.bat`. El script recalcula las sumas de comprobación SHA-256 enumeradas en `product.json` y escribe los nuevos valores.
</details>

<details>
<summary><strong>Antigravity IDE se actualizó y la interfaz volvió a estar en inglés, o parece la versión anterior</strong></summary>

Una actualización del IDE sustituye los archivos parcheados. Como cada paso del parche se reconstruye a partir del `.bak` guardado en la primera ejecución, volver a ejecutar `apply_all.bat` después de una actualización escribe de nuevo la versión **anterior** de la copia de seguridad, ya traducida.

Para parchear en su lugar la instalación actualizada:

1. Cierre Antigravity IDE.
2. En la carpeta `resources/app` del IDE, elimine las copias de seguridad obsoletas: `out/nls.messages.json.bak`, `out/vs/workbench/workbench.desktop.main.js.bak`, `out/jetskiAgent/main.js.bak`, `extensions/antigravity/package.json.bak` y `product.json.bak`. Tras una actualización, estas contienen la versión anterior, así que no las restaure.
3. Vuelva a ejecutar `apply_all.bat`. Hace copia de seguridad de los archivos actualizados y los traduce.
</details>

<details>
<summary><strong>El parche del núcleo indica que no se encontró el paquete de idioma coreano</strong></summary>

El registro muestra `Korean language pack extension (ms-ceintl.vscode-language-pack-ko) not found.` Instale **Korean Language Pack for Visual Studio Code** dentro de Antigravity IDE y vuelva a ejecutar el parcheador. `src/apply.js` se detiene cuando un paso falla, por lo que los pasos posteriores aún no se han ejecutado.
</details>

<details>
<summary><strong>No se encontró el directorio de instalación de Antigravity IDE</strong></summary>

Los scripts imprimen `Antigravity IDE installation directory not found.` y enumeran las rutas que buscaron. Confirme que Antigravity IDE está instalado en una de las ubicaciones de Windows enumeradas en [Requisitos](#requisitos).
</details>

<details>
<summary><strong>No se reconoce `node`</strong></summary>

`apply_all.bat` y `restore.bat` llaman a `node`. Instale Node.js 16 o posterior y abra un nuevo Command Prompt para que `node` esté en `PATH`.
</details>

## Estructura del proyecto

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

## Contribuciones

Se aceptan correcciones de traducción, informes de errores y solicitudes de más cadenas de la interfaz. Abra un [issue](https://github.com/homesweetlove/antigravity-korean-langpack/issues) o un pull request.

## Licencia

[MIT License](LICENSE). Este proyecto no está afiliado a Google.
