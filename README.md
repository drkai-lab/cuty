# 🎀 Kawaii — A Pastel Pink Theme for OpenCode

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A cute, pastel pink & cream yellow color theme for [OpenCode](https://opencode.ai) — inspired by kawaii aesthetics and Japanese rounded typography. Both **dark** and **light** modes included.

---

<p align="center">
  <img src="https://via.placeholder.com/800x450/fff9fc/2e202f?text=🌷+Kawaii+Light+Mode" alt="Kawaii Light Mode" width="80%">
</p>
<p align="center">
  <img src="https://via.placeholder.com/800x450/1f141b/f0e0ea?text=🌙+Kawaii+Dark+Mode" alt="Kawaii Dark Mode" width="80%">
</p>

---

## English

### Features

- 🌸 **Pastel pink** base with cream yellow accents
- 🌗 **Dark & light modes** — automatically follows your system preference
- 👁️ **WCAG AA** compliant contrast (4.5:1+)
- 🎨 **Full customisation** — 50+ colour properties tuned (UI, syntax, diff, markdown)
- 🖥️ **Terminal-native** — no IDE required, works in any truecolor terminal

### Installation

#### Step 0: Clone this repository

```bash
git clone https://github.com/drkai-lab/cuty.git
cd cuty
```

#### Option 1: Quick install (recommended)

Copy the theme file to your OpenCode config:

```bash
# macOS / Linux
mkdir -p ~/.config/opencode/themes
cp kawaii.json ~/.config/opencode/themes/

# Windows PowerShell
$dir = "$env:USERPROFILE\.config\opencode\themes"
New-Item -ItemType Directory -Path $dir -Force
Copy-Item kawaii.json -Destination $dir
```

Then add to your `opencode.json`:

```json
"theme": "kawaii"
```

#### Option 2: Manual

1. Open OpenCode command palette (`/theme`)
2. Select `kawaii` from the list

> If `kawaii` doesn't appear, make sure the file is in `~/.config/opencode/themes/` and restart OpenCode.

### Font Recommendation

For the full kawaii experience, use a rounded font:

| Language | Recommended Font |
|---|---|
| Japanese | [M PLUS Rounded 1c](https://fonts.google.com/specimen/M+PLUS+Rounded+1c) |
| General | [Nunito](https://fonts.google.com/specimen/Nunito) |
| Code | [Cascadia Code](https://github.com/microsoft/cascadia-code) (rounds well) |

Set it in your terminal emulator's font settings.

### Credits

- Created by **AppWizz Kai**
- Inspired by [Antigravity kawaii customisation](https://qiita.com/kaxxxx02/items/4d8cb42974a873e2b78d)
- Built for [OpenCode](https://opencode.ai) — the open source AI coding agent

---

## 日本語

### 特徴

- 🌸 **パステルピンク**基調にクリームイエローのアクセント
- 🌗 **ダーク／ライト両対応** — システム設定に自動追従
- 👁️ **WCAG AA**準拠のコントラスト比（4.5:1以上）
- 🎨 **フルカスタマイズ** — UI・シンタックス・diff・マークダウンなど60色以上を調整済み
- 🖥️ **ターミナルネイティブ** — IDE不要、truecolor対応ターミナルで動作

### インストール方法

#### 手順0：リポジトリをクローン

```bash
git clone https://github.com/drkai-lab/cuty.git
cd cuty
```

#### 方法1：クイックインストール（推奨）

テーマファイルをOpenCodeの設定ディレクトリにコピー：

```bash
# macOS / Linux
mkdir -p ~/.config/opencode/themes
cp kawaii.json ~/.config/opencode/themes/

# Windows PowerShell
$dir = "$env:USERPROFILE\.config\opencode\themes"
New-Item -ItemType Directory -Path $dir -Force
Copy-Item kawaii.json -Destination $dir
```

`opencode.json`に以下を追加：

```json
"theme": "kawaii"
```

#### 方法2：手動選択

1. OpenCodeのコマンドパレットを開く（`/theme`）
2. 一覧から `kawaii` を選択

> `kawaii` が表示されない場合は、`~/.config/opencode/themes/` にファイルがあるか確認し、OpenCodeを再起動してください。

### フォントのおすすめ

可愛さを最大限に引き出すには、丸ゴシックフォントがおすすめです：

| 言語 | 推奨フォント |
|---|---|
| 日本語 | [M PLUS Rounded 1c](https://fonts.google.com/specimen/M+PLUS+Rounded+1c) |
| 英語 | [Nunito](https://fonts.google.com/specimen/Nunito) |
| コード | [Cascadia Code](https://github.com/microsoft/cascadia-code) |

ターミナルのフォント設定で指定してください。

### クレジット

- 作成者：**AppWizz Kai**
- インスパイア元：[Antigravityを可愛くしてみた](https://qiita.com/kaxxxx02/items/4d8cb42974a873e2b78d)
- [OpenCode](https://opencode.ai)用に開発 — オープンソースAIコーディングエージェント

---

## 中文

### 特点

- 🌸 **粉彩粉红**基调搭配奶油黄点缀
- 🌗 **深色/浅色双模式** — 跟随系统设置自动切换
- 👁️ **WCAG AA**对比度标准（4.5:1以上）
- 🎨 **全面定制** — 已调整60+色彩属性（UI、语法高亮、diff、Markdown）
- 🖥️ **终端原生** — 无需IDE，支持truecolor的终端即可使用

### 安装方法

#### 步骤0：克隆仓库

```bash
git clone https://github.com/drkai-lab/cuty.git
cd cuty
```

#### 方式1：快速安装（推荐）

将主题文件复制到OpenCode配置目录：

```bash
# macOS / Linux
mkdir -p ~/.config/opencode/themes
cp kawaii.json ~/.config/opencode/themes/

# Windows PowerShell
$dir = "$env:USERPROFILE\.config\opencode\themes"
New-Item -ItemType Directory -Path $dir -Force
Copy-Item kawaii.json -Destination $dir
```

在 `opencode.json` 中添加：

```json
"theme": "kawaii"
```

#### 方式2：手动选择

1. 打开OpenCode命令面板（`/theme`）
2. 从列表中选择 `kawaii`

> 如果 `kawaii` 未出现，请确认文件在 `~/.config/opencode/themes/` 目录下，并重启OpenCode。

### 字体推荐

搭配圆润字体效果更佳：

| 语言 | 推荐字体 |
|---|---|
| 中文/日文 | [M PLUS Rounded 1c](https://fonts.google.com/specimen/M+PLUS+Rounded+1c) |
| 英文 | [Nunito](https://fonts.google.com/specimen/Nunito) |
| 代码 | [Cascadia Code](https://github.com/microsoft/cascadia-code) |

在终端模拟器的字体设置中配置。

### 致谢

- 作者：**AppWizz Kai**
- 灵感来源：[Antigravity可爱化改造](https://qiita.com/kaxxxx02/items/4d8cb42974a873e2b78d)
- 为 [OpenCode](https://opencode.ai) 开发 — 开源AI编程助手

---

## Español

### Características

- 🌸 **Base rosa pastel** con acentos en amarillo crema
- 🌗 **Modos oscuro y claro** — sigue automáticamente la configuración del sistema
- 👁️ **Contraste WCAG AA** (4.5:1+)
- 🎨 **Personalización completa** — más de 50 propiedades de color ajustadas (UI, sintaxis, diff, markdown)
- 🖥️ **Nativo de terminal** — no requiere IDE, funciona en cualquier terminal truecolor

### Instalación

#### Paso 0: Clonar el repositorio

```bash
git clone https://github.com/drkai-lab/cuty.git
cd cuty
```

#### Opción 1: Instalación rápida (recomendada)

Copia el archivo del tema a la configuración de OpenCode:

```bash
# macOS / Linux
mkdir -p ~/.config/opencode/themes
cp kawaii.json ~/.config/opencode/themes/

# Windows PowerShell
$dir = "$env:USERPROFILE\.config\opencode\themes"
New-Item -ItemType Directory -Path $dir -Force
Copy-Item kawaii.json -Destination $dir
```

Añade a tu `opencode.json`:

```json
"theme": "kawaii"
```

#### Opción 2: Manual

1. Abre la paleta de comandos de OpenCode (`/theme`)
2. Selecciona `kawaii` de la lista

> Si `kawaii` no aparece, asegúrate de que el archivo esté en `~/.config/opencode/themes/` y reinicia OpenCode.

### Fuente recomendada

Para la experiencia kawaii completa, usa una fuente redondeada:

| Idioma | Fuente recomendada |
|---|---|
| General | [Nunito](https://fonts.google.com/specimen/Nunito) |
| Código | [Cascadia Code](https://github.com/microsoft/cascadia-code) |

Configúrala en los ajustes de fuente de tu emulador de terminal.

### Créditos

- Creado por **AppWizz Kai**
- Inspirado por [Antigravity kawaii customisation](https://qiita.com/kaxxxx02/items/4d8cb42974a873e2b78d)
- Desarrollado para [OpenCode](https://opencode.ai) — el agente de codificación AI de código abierto

---

## Русский

### Особенности

- 🌸 **Пастельно-розовая** основа с кремово-жёлтыми акцентами
- 🌗 **Тёмный и светлый режимы** — автоматически跟随 настройкам системы
- 👁️ **Контрастность WCAG AA** (4.5:1+)
- 🎨 **Полная настройка** — более 50 цветовых свойств (UI, синтаксис, diff, Markdown)
- 🖥️ **Работает в терминале** — не требует IDE, поддерживает truecolor

### Установка

#### Шаг 0: Клонировать репозиторий

```bash
git clone https://github.com/drkai-lab/cuty.git
cd cuty
```

#### Способ 1: Быстрая установка (рекомендуется)

Скопируйте файл темы в конфигурацию OpenCode:

```bash
# macOS / Linux
mkdir -p ~/.config/opencode/themes
cp kawaii.json ~/.config/opencode/themes/

# Windows PowerShell
$dir = "$env:USERPROFILE\.config\opencode\themes"
New-Item -ItemType Directory -Path $dir -Force
Copy-Item kawaii.json -Destination $dir
```

Добавьте в `opencode.json`:

```json
"theme": "kawaii"
```

#### Способ 2: Ручной выбор

1. Откройте палитру команд OpenCode (`/theme`)
2. Выберите `kawaii` из списка

> Если `kawaii` не отображается, убедитесь, что файл находится в `~/.config/opencode/themes/`, и перезапустите OpenCode.

### Рекомендуемый шрифт

Для полного kawaii-опыта используйте округлый шрифт:

| Язык | Рекомендуемый шрифт |
|---|---|
| Основной | [Nunito](https://fonts.google.com/specimen/Nunito) |
| Код | [Cascadia Code](https://github.com/microsoft/cascadia-code) |

Настройте в параметрах шрифта вашего терминала.

### Благодарности

- Создано **AppWizz Kai**
- Вдохновлено [кастомизацией Antigravity](https://qiita.com/kaxxxx02/items/4d8cb42974a873e2b78d)
- Разработано для [OpenCode](https://opencode.ai) — опенсорсного AI-агента для программирования

---

## 📦 File Structure

```
kawaii-opencode-theme/
├── README.md           # This file (multi-language)
├── LICENSE             # MIT License
└── kawaii.json         # OpenCode theme file
```
