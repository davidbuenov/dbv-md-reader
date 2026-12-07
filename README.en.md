# DBV Markdown Reader

**[🇪🇸 Español](./README.md) · 🇬🇧 English**

[![Release](https://img.shields.io/github/v/release/davidbuenov/dbv-md-reader?display_name=tag&sort=semver)](https://github.com/davidbuenov/dbv-md-reader/releases)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-available-0078D4?logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9n7bmdzgcp0s)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Rust](https://img.shields.io/badge/Rust-1.76+-000000?logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-v2-FFC131?logo=tauri&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6?logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-.deb%20%2F%20AppImage-FCC624?logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-unsigned%20.dmg-000000?logo=apple&logoColor=white)
![Android](https://img.shields.io/badge/Android-7.0%2B%20%2F%20Google%20Play-3DDC84?logo=android&logoColor=white)
![Status](https://img.shields.io/badge/status-active-success)
[![Last Update](https://img.shields.io/github/last-commit/davidbuenov/dbv-md-reader?label=last%20update)](https://github.com/davidbuenov/dbv-md-reader/commits/master)
[![Framework](https://img.shields.io/badge/framework-dbv--specs--ops-111827?logo=github&logoColor=white)](https://github.com/davidbuenov/dbv-specs-ops)

> Native Markdown (`.md`) reader and editor — ultra-lightweight, secure and fast for Windows, Linux, macOS and Android, built with Rust and Tauri v2.

**[🌐 View the project website](https://davidbuenov.github.io/dbv-md-reader/en/)**

![Animated demo of dbv-md-reader: real-color syntax highlighting, switching between Light/Dark/Sepia themes and Table of Contents navigation](docs/assets/screenshots/demo_v_0_8.gif)

---

## 📑 Table of Contents

- [Download & Install](#-download--install)
  - [Windows](#-windows)
  - [Linux](#-linux)
  - [macOS](#-macos)
  - [Android](#-android)
- [About the project](#-about-the-project)
- [Key Features](#-key-features)
- [Keyboard Shortcuts](#-keyboard-shortcuts)
- [For developers](#-for-developers)
- [Project Structure](#-project-structure)
- [Changelog](#-changelog)
- [Contributing](#-contributing)
- [Fun fact: a natural fit for Microsoft PowerToys](#-fun-fact-a-natural-fit-for-microsoft-powertoys)
- [Support the project](#-did-this-app-save-you-hours-of-work)
- [License](#-license)
- [Author & Credits](#-author--credits)

---

## 🚀 Download & Install

**You don't need to install Rust, Node.js, or any development tooling.** The **DBV Markdown Reader** installer bundles everything it needs — including Windows' own rendering engine (WebView2) — and associates `.md` files with itself automatically.

### 🪟 Windows

**[🛒 Get it on Microsoft Store](https://apps.microsoft.com/detail/9n7bmdzgcp0s)**

As of `v0.16.0`, Microsoft Store is the **only** installation channel for Windows (same as Android via Google Play): the package is signed by the Store itself, installs in one click, and updates itself, with no SmartScreen warning at all. The `.exe` installer from GitHub Releases is discontinued — if you had it installed that way, install from the Store to keep getting updates (they're two separate app identities, so they'll briefly coexist as two entries under "Installed apps" until you uninstall the old one).

### 🐧 Linux

**[⬇️ Download the `.deb` or the `.AppImage` from Releases](https://github.com/davidbuenov/dbv-md-reader/releases)** — built automatically for every version.

- **`.deb` (Debian, Ubuntu, Linux Mint and derivatives):** `sudo dpkg -i dbv-md-reader_x.y.z_amd64.deb` (or double-click it from your file manager). This is the recommended option — it installs the app system-wide and registers the `.md` association.
- **`.AppImage` (any distribution):** make it executable (`chmod +x dbv-md-reader_x.y.z_amd64.AppImage`) and run it directly. It's portable (no installation required), but it does **not** automatically associate with `.md` files — for that you need an additional tool like [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher).

> **Note:** the Linux channel doesn't have built-in update checking yet (the "Check for updates" button in the "About" panel) — download the new version from Releases whenever you want to update.

### 🍎 macOS

#### 🍺 Homebrew (recommended)

```bash
brew tap davidbuenov/dbv-md-reader
brew trust davidbuenov/dbv-md-reader
brew install --cask dbv-md-reader
xattr -cr "/Applications/DBV Markdown Reader.app"   # macOS only: last step of the installation
```

The tap ([davidbuenov/homebrew-dbv-md-reader](https://github.com/davidbuenov/homebrew-dbv-md-reader)) updates itself on every new Release and is upgraded with `brew upgrade --cask dbv-md-reader`. `brew trust` authorizes the tap, which is not official, so Homebrew can load the Cask. The `.dmg` is still unsigned and non-notarized, and the last step (`xattr -cr`) removes the quarantine flag from the installed `.app` so Gatekeeper doesn't block it: it avoids almost every problem when opening it for the first time (the Gatekeeper prompt below only applies if you download the `.dmg` by hand).

#### 📦 Manual `.dmg` download

**[⬇️ Download the `.dmg` from Releases](https://github.com/davidbuenov/dbv-md-reader/releases)** — generated automatically for every version via CI (see below).

It's unsigned and non-notarized: Apple's signing and notarization require a paid account (Apple Developer Program, $99/year) that this project doesn't use, so macOS will block it the first time ("can't be opened because the developer cannot be verified"). To open it:

- Right-click (or `Ctrl` + click) on `DBV Markdown Reader.app` → **Open** → confirm in the dialog. Only needed the first time.
- Or, from the Terminal: `xattr -cr "DBV Markdown Reader.app"` before opening it.

If you'd rather build your own executable instead of downloading the `.dmg`, you can do it in a couple of minutes:

```bash
git clone https://github.com/davidbuenov/dbv-md-reader.git
cd dbv-md-reader
npm install
npm run tauri build
```

The resulting `.app` lands in `src-tauri/target/release/bundle/macos/`, also unsigned — same Gatekeeper warning and same fix as above (`xattr -cr "src-tauri/target/release/bundle/macos/DBV Markdown Reader.app"`).

Requires Xcode Command Line Tools (`xcode-select --install`), [Rust](https://rustup.rs/) and Node.js 18+ installed — see the [For developers](#-for-developers) section below for the setup shared across all three platforms.

### 🤖 Android

**[🛒 Get it on Google Play Store](https://play.google.com/store/apps/details?id=com.davidbuenov.dbv_md_reader)**

- **Ultra-lightweight native touch reader:** designed for phones and tablets with a streamlined touch interface and strict compliance with system insets (status bar, notch, and navigation bar).
- **Storage Access Framework (SAF):** open individual Markdown files in 1 tap, or browse entire folder trees with support for relative local images and cross-document links.
- **WhatsApp, Telegram, and Gmail integration:** open and view Markdown files shared directly from messaging and mail apps via in-memory streaming without downloading first.
- **Mobile theme and language switcher:** floating Settings menu (⚙️) with instant switching between Light, Dark, and Sepia themes, and language (Spanish, English or 한국어).
- **Universal signed AAB bundle:** official release package prepared for Google Play App Signing compiled for ARM64, ARMv7, x86, and x86_64 architectures.

---

## 📌 About the project

**DBV Markdown Reader** is a native app for **reading and editing Markdown (`.md`) files** — with official Releases for Windows and Linux, and a local build for macOS. It offers instant launch (< 200 ms), a lightweight executable (< 20 MB), and RAM usage under 64 MB, in both reading and Edit Mode (see [the real cost breakdown](#-performance--measured-not-just-claimed) below).

It replaces the weight of Electron-based viewers or heavy IDEs with a lightweight native executable that sanitizes rendered HTML against XSS attacks via **DOMPurify**.

### 📊 Performance — measured, not just claimed

Reproducible benchmark (7 runs per measurement, best and worst discarded, the rest averaged — methodology and reference-machine data in [`dbv-specs-ops/BENCHMARK_RESULTS.md`](./dbv-specs-ops/BENCHMARK_RESULTS.md), reproducible by anyone with `pwsh scripts/benchmark.ps1`):

| Measurement | Result |
| --- | --- |
| Startup (cold / warm) | ~20 ms |
| Own process RAM (private memory) | ~7-8 MB |
| Total RAM, including the WebView2 engine (private memory) | ~215-250 MB |
| CPU at idle | 0% |

*"Private memory" excludes code pages that Windows physically shares between any app using WebView2 (Microsoft Edge's rendering engine, preinstalled on Windows 11) — unlike Electron, which shares nothing between apps. This is the figure that reflects this app's real, exclusive cost — neither inflated nor trimmed for convenience.*

#### How much does Edit Mode cost? — same benchmark, before and after

A fair question for any built-in editor is whether it bloats the app. The same reproducible benchmark was run against the `.exe` from the version right before Edit Mode was added (`v0.10.0`, read-only) and against this version (`v0.11.0`, with a split pane, line numbers, resizable panels, scroll sync, and conflict handling):

| Measurement | v0.10.0 (read-only) | v0.11.0 (+ Edit Mode) | Difference |
| --- | --- | --- | --- |
| Executable size | 16.35 MB | 16.36 MB | +0.01 MB (+0.06%) |
| Cold startup | 36 ms | 32 ms | −4 ms |
| Warm startup | 31 ms | 26 ms | −5 ms |
| Own process private RAM (small doc) | 7.5 MB | 7.2 MB | −0.3 MB |
| Own process private RAM (large doc) | 7.7 MB | 7.9 MB | +0.2 MB |
| CPU at idle | 0% | 0% | no change |

The differences fall within normal run-to-run measurement noise (none exceed a few tenths of a MB or a few ms) — there is no measurable cost. That's by design, not luck: the editor reuses the same plain `<textarea>` and the same rendering engine (`markdown-it` + DOMPurify + Prism/Mermaid/KaTeX) the reading mode already used, instead of pulling in a code-editor library like CodeMirror or Monaco — the same approach [READU.md](https://github.com/breezy89757/READU.md) already takes, the app that inspired it (see credits below).

Original comparison (a one-off measurement with Task Manager, prior to the reproducible benchmark above) with the same 2 `.md` files open at once:

![Memory comparison: Visual Studio Code 885.8 MB, Notepad++ 21.5 MB, dbv-md-reader 5.9 MB](docs/assets/screenshots/comparacioneficiencia.png)

| Application | RAM (same 2 files open) |
| --- | --- |
| Visual Studio Code | 885.8 MB |
| Notepad++ | 21.5 MB |
| **dbv-md-reader** | **5.9 MB** |

Not even Notepad++ (the historical benchmark for lightness on Windows) comes close.

**Built with:**
- **Core / Backend:** Rust + Tauri v2 (the system's native rendering engine: WebView2 on Windows, WebKitGTK on Linux, WKWebView on macOS).
- **Security:** DOMPurify (JS) sanitizes the rendered HTML against XSS attacks.
- **Auto-Reload & Remote files:** `notify` (file watcher) and `ureq` (HTTP client for remote `.md` files) in Rust.
- **Frontend:** HTML5, CSS3 (Tailwind CSS), JavaScript (Vanilla).
- **Rendering:** `markdown-it` (CommonMark), `Prism.js` (syntax highlighting), `mermaid.js` (SVG vector diagrams) and `KaTeX` (LaTeX math equations).

---

## ✨ Key Features

- **Edit Mode:** split pane with raw Markdown on the left (with line numbers) and the rendered view on the right, scroll-synced by line in either direction — no code-editor library, so it costs nothing in size or RAM. Draggable resize handles. Conflict handling if the file changes externally while you're editing (same model as Windows Notepad: silent if you have no unsaved changes, a one-time prompt if you do). Includes a 16-icon formatting toolbar (bold, italic, headings, lists, links, images, tables...) that wraps the selection or inserts a ready-to-fill skeleton, and `Tab`/`Shift+Tab` to indent/outdent lists without leaving the editor.
- **10 themes plus a Custom one (since 0.20.0):** Dark, Light, Sepia, High contrast, Nord, Dracula, Catppuccin Mocha, Catppuccin Latte, Solarized Dark and Gruvbox Dark, with the same palettes as `dbv-typst-editor`. Preferences → "Themes and colors…" picks a theme, sets the three quick buttons in the header and edits the Custom theme with a contrast warning. Mermaid diagrams follow the theme too.
- **Optional Vim mode (since 0.20.0):** Preferences → "Vim mode" (off by default). In the editor, NORMAL / INSERT / VISUAL / V-LINE with a block cursor, motions, counts, `d c y > <` operators, `iw`/`aw`, `u`/`Ctrl+R`, `/ ? n N` and `:w :wq :q`; while reading, `j k Ctrl+D Ctrl+U gg G ]] [[`. Its own core (`vimcore.js`), no new dependencies; the full subset is in the help (`F1` → "11. Vim mode").
- **Status bar, auto save and tables (since 0.20.0):** `Ln X, Col Y` and the selection at the foot of the editor; relative line numbers and auto save (both optional; auto save never overwrites a change made in another program); Tools → "Insert table…", which also turns what you paste from a spreadsheet into a table.
- **Save as… and Exit (since 0.20.0):** `Ctrl+Shift+S` saves under another name and the window switches to the new file; File → Exit (`Ctrl+Q`) closes every window, asking in each one that has unsaved changes.
- **AI with autonomy levels (since 0.20.0):** "Ask for everything", "Ask before changes" or "Read only", enforced in the code rather than in the instructions; there is no automatic level, because nothing is written without your review. If the AI is waiting for your approval with the window behind, its icon flashes in the taskbar. `Ctrl+wheel` zooms the panel under the pointer, and a touchpad pinch goes one step at a time.
- **Menus in the macOS system menu bar (since 0.20.1):** on macOS, File, Tools and Preferences live in the menu bar at the top of the screen, with the same entries, shortcuts and checkboxes they had in the window (where they are hidden); what is checked or disabled follows the document, Edit Mode and the language. Nothing changes on Windows, Linux or Android.
- **File, Tools and Preferences menus (since 0.19.0):** the header groups the actions into three menus —as in `dbv-typst-editor`— instead of a row of buttons, with shortcuts shown and keyboard navigation. Search, Edit Mode, side panel, theme, language and help stay one click away.
- **Built-in help with two tabs (since 0.19.0):** `F1`, the "?" button or Tools → Help open the **App guide** (open, read, search, edit, AI, export, preferences and shortcuts) and the **Markdown syntax** cheat sheet.
- **Extensible languages (since 0.19.0):** Spanish, English and **Korean (한국어)**, chosen from a dropdown built from a language registry (adding another one is one more dictionary). The system language is detected and, without a translation, English is used. The AI answers in the chosen language.
- **Reading width and wide blocks (since 0.19.0):** in Preferences, Narrow / Normal / Wide / Full and a checkbox so tables, code, diagrams and images may take more room than the text or stay aligned with it. Also the **editor font size** (`Ctrl/Cmd +`, `-`, `0` inside the editor).
- **Remembers how you left it (since 0.19.0):** window position, size and maximized state (never leaving it off-screen; it can be turned off) and the side panel state. File dialogs open in the document's folder or the last one used, not the process working directory.
- **Reorder sections from the Index (since 0.19.0):** in Edit Mode, drag an Index entry (or `Alt+↑/↓`) and the whole section moves in the text, with `Ctrl/Cmd+Z` to undo.
- **New document:** button next to "Open file" (`Ctrl/Cmd + N`) to create a `.md` file from scratch — opens the native save dialog, creates the empty file wherever you choose, and drops straight into Edit Mode.
- **Built-in, optional AI (desktop only, since 0.18.0):** ✨ button (`Ctrl/Cmd + Shift + I`) and an **«Assistant»** tab in the side panel. Connect a **local** model (Ollama, LM Studio), a **cloud** one with **your own API key** (Anthropic, OpenAI, Google, OpenRouter) or an **agent you already have** (Claude Code, Gemini CLI, Codex, GitHub Copilot CLI). The AI sees the open document and its folder, and **nothing is written until you review it** hunk by hunk (it is applied in the editor and undone with `Ctrl+Z`). Inline AI on the selection (improve, fix, translate, shorten…) with `Ctrl/Cmd + Alt + I`. **Zero footprint** if you don't use it: nothing is loaded and nothing connects anywhere. Guide: [`docs/IA.en.md`](docs/IA.en.md).
- **Editor ↔ preview sync:** in Edit Mode, **double-click the preview** to put the cursor at the source (the word or the block), and the editor context menu offers **«Go to preview»** (`Ctrl/Cmd + Alt + P`). In reading mode, the preview menu offers «Edit here».
- **Paste or drop images:** paste a screenshot (or drop an image file) and it is saved to `images/` next to the document as `captura-YYYYMMDD-HHMMSS.png`. Over the editor it also inserts `![](images/…)` at the cursor; in reading mode it only saves and tells you the path (with the code copied). With a remote document, or if saving fails, it asks you for the folder.
- **CLI / double-click opening:** Open any `.md` file directly from the command line or by associating it via *"Open with..."* (e.g. `dbv-md-reader.exe C:\notes\readme.md`).
- **Single instance:** opening several `.md` files from Windows Explorer doesn't spawn multiple processes — every window lives under a single process (visible in Task Manager), each with its own document, zoom and search.
- **Recent Files:** panel with the last documents you explicitly opened, so you don't have to hunt for them again.
- **Directory tree explorer + Quick Open:** a "Files" tab next to the Index, rooted at the active document's folder, with expandable subfolders and a text filter. `Ctrl/Cmd + click` on any file (or its context menu) opens it in a new window instead of replacing the current one; right-click also offers "Reveal in File Explorer". Drag an entire folder onto the window to set it as the root. `Ctrl/Cmd + K` opens a quick switcher to jump to any file by name without touching the mouse.
- **Auto-Reload:** the view reloads itself (preserving scroll position) when the open file is edited and saved from another application.
- **Hybrid rendering:** supports standard Markdown, GitHub Flavored Markdown (tables, ~~strikethrough~~, task lists `- [ ]`, footnotes `[^1]`), safely embedded HTML, local images and Mermaid diagrams. Right-click a Mermaid diagram → "Open in mermaid.live" to inspect it with free zoom.
- **Always on Top:** button in the top bar to pin the window above others while you work — designed to keep documentation visible alongside an editor or IDE.
- **Real-color syntax highlighting:** ~24 languages supported (C/C++, Python, Rust, Bash, JSON, YAML, TypeScript, Go, Java, C#, SQL, TOML, PowerShell...), with line numbers and a toggle for line wrapping in blocks with very long lines. Colors adapt to each theme (Light, Dark, Sepia) instead of always using a fixed dark palette.
- **Math equations:** inline LaTeX syntax (`$...$`), block (`$$...$$` or ` ```math `) rendered with KaTeX — fractions, roots, sums, sub/superscripts and symbols.
- **Remote documents:** open and navigate links to `.md` files hosted at a URL (`http(s)://`), in addition to local ones.
- **Strict security:** sanitization of dangerous tags and attributes (DOMPurify) before insertion into WebView2.
- **Navigation & Table of Contents:** floating/sidebar Table of Contents (TOC) auto-generated from headings, with the visible section highlighted as you scroll. Estimated reading time is shown next to the document name, and a thin progress bar under the header tracks scroll progress.
- **In-page search:** `Ctrl + F` shortcut for fast, intuitive text search; in Edit Mode, also **inside the editor's source text** ("Editor | Preview" selector).
- **Visual themes:** 10 curated themes (Light, Dark, Sepia, High contrast, Nord, Dracula, Catppuccin Mocha and Latte, Solarized Dark and Gruvbox Dark) plus a Custom one; printing always uses the Light palette.
- **Print / Export to PDF:** `Ctrl + P` opens the native print dialog with real pagination (A4, no titles/tables/code blocks split across pages) and syntax/theme colors preserved on paper regardless of the active on-screen theme. *Tip (Windows):* if you don't want the PDF to include the URL/timestamp footer that the print dialog itself adds (WebView2's Chromium engine), expand "More settings" and uncheck "Headers and footers" — the browser remembers this preference for next time. On macOS/Linux the native dialog is different (macOS print panel / GTK on Linux) and it hasn't been confirmed whether it adds the same footer.
- **Export to Typst:** button next to Print that converts the document to Typst syntax (`.typ`) and saves it wherever you choose — headings, bold/italic/strikethrough, code, lists, quotes, tables, images and links. No need to have Typst installed. Great for continuing to edit it with [dbv-typst-editor](https://davidbuenov.github.io/dbv-typst-editor/).
- **Check for updates:** button in the "About" panel — never checked automatically at startup (instant launch stays intact). If a new version is available, it can be installed in one click without leaving the app.

> 🧪 **Want to see all of this in action without hunting for your own files?** Open any of the files in [`testfiles/`](testfiles/) (`demo-funcionalidades_es.md` / `demo-funcionalidades_en.md`) — a single document with syntax highlighting in 8 languages, a Mermaid diagram, KaTeX equations and a table, designed to try or showcase the reader's features at a glance.

---

## 📁 Included Templates

The repository includes a [`templates/`](templates/) folder with **20 ready-to-use Markdown templates**, in Spanish and English, grouped by category (Academic, Software development, Project management, Meetings & teams, Personal — everything from meeting minutes and thesis supervision logs to a CV or a travel itinerary). Copy them under a new name and open them with **DBV Markdown Reader** in Edit Mode.

**[📋 See the full template index](templates/README.md)**

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `F1` | Help (app guide and Markdown syntax) |
| `Ctrl/Cmd + N` | New document |
| `Ctrl/Cmd + O` | Open file |
| `Ctrl/Cmd + F` | Search within the document |
| `Ctrl/Cmd + K` | Quick Open — jump to a file by name |
| `Ctrl/Cmd + E` | Toggle Edit Mode |
| `Ctrl/Cmd + Shift + I` | Open the AI Assistant (or connect an AI) |
| `Ctrl/Cmd + Alt + I` | Inline AI on the selection (in the editor) |
| `Ctrl/Cmd + Alt + P` | Go to the preview from the cursor (in the editor) |
| `Ctrl/Cmd + S` | Save (in Edit Mode) |
| `Ctrl/Cmd + Shift + S` | Save as… |
| `Ctrl + Q` (`Cmd + Q` on macOS) | Exit (closes every window) |
| `Ctrl/Cmd + B` / `Ctrl/Cmd + I` | Bold / italic (with the cursor in the editor) |
| `Tab` / `Shift + Tab` | Indent / outdent the line or selection (in the editor) |
| `Ctrl/Cmd + P` | Print / export to PDF |
| `Ctrl/Cmd + +` / `-` / `0` | Zoom in / out / reset |
| `Ctrl/Cmd + wheel` | Zoom the panel under the pointer (editor font or reading) |
| `Alt + ↑` / `Alt + ↓` | Move the selected Index section (Edit Mode) |
| `Alt + ←` / `Alt + →` | Back / forward in navigation history |
| `Home` / `End` | Jump to the beginning / end of the document (outside a text field) |
| `Esc` | Close the open panel or modal |

**Mouse:** double-clicking a word in the editor selects it (ready for `Ctrl/Cmd + B` / `I`); right-clicking a Mermaid diagram opens "mermaid.live"; right-clicking a file/folder in the tree offers "Open in new window" / "Reveal in File Explorer".

With **Preferences → Vim mode** on, the editor and the reading view also understand Vim keys (see the help, section 11).

> The full list, including keyboard navigation for Quick Open and search, also lives in the app's built-in help (`F1`).

---

## 🧑‍💻 For developers

Everything above is all a regular user needs. The following only applies if you want to **modify the source code or build it yourself** — it's not required to use the application.

### Requirements

- **Rust:** `rustc 1.76+` and `cargo` ([rustup.rs](https://rustup.rs/))
- **Node.js:** `v18+` and `npm`
- **Windows Build Tools:** Visual Studio's C++ Build Tools (MSVC).

### Running in development mode

Use the scripts included in the project root:

**Windows:**
```cmd
start.cmd
```

**macOS / Linux:**
```bash
./start.sh
```

Or running manually:
```bash
npm run dev
# or
cargo tauri dev
```

To stop it: `stop.cmd` (Windows) or `./stop.sh` (macOS/Linux).

### Tests

```bash
npm test          # Unit tests (fast, no network)
npm run test:all  # Includes the integration test that downloads a real .md file (RF-08A)
npm run test:ai   # Frontend tests for the AI and pasted images (Vitest + jsdom)
npm run test:sync # Editor ↔ preview sync over the repo's real .md files
npm run test:e2e  # UI benches in headless Edge/Chromium (the WebView2 engine)
```

### Publishing a new Windows version (Microsoft Store only, as of `v0.16.0`)

> ⚠️ The signed NSIS installer on GitHub Releases **is discontinued as of `v0.16.0`** (see `CHANGELOG.md`) — Windows now ships only via Microsoft Store, same as Android via Google Play. The steps below are the current ones; the old flow with `TAURI_SIGNING_PRIVATE_KEY`/`latest.json`/uploading the `.exe` to Releases is kept only as historical reference in `git log`.

1. Bump the version in `package.json`, `src-tauri/Cargo.toml` and `src-tauri/tauri.conf.json`, and move the `[Unreleased]` section of `dbv-specs-ops/CHANGELOG.md` to `[x.y.z] - date`.
2. Build the executable (no signing key of your own needed — the Store re-signs the package with its own when it receives it):
   ```bash
   npm run build
   ```
3. Generate the `.msixbundle` from that build:
   ```bash
   npx @choochmeque/tauri-windows-bundle build --runner npm
   ```
   Output lands in `src-tauri/target/msix/dbv-md-reader_x.y.z.0.msixbundle`. Check that the 4 generated icons in `src-tauri/target/appx/x64/Assets/` aren't single-color placeholders before submitting (checklist in `dbv-specs-ops/docs/MARKETPLACE_PUBLISHING.md` §3).
4. `git commit`, `git tag vx.y.z`, `git push origin master --tags`.
5. Upload the `.msixbundle` to Partner Center and submit it for certification — full checklist in [`dbv-specs-ops/docs/MICROSOFT_STORE.md`](./dbv-specs-ops/docs/MICROSOFT_STORE.md).

### Microsoft Store (MSIX channel, published)

**[apps.microsoft.com/detail/9n7bmdzgcp0s](https://apps.microsoft.com/detail/9n7bmdzgcp0s)** — Partner Center identity already configured, no own signing certificate needed. Full submission and update checklist for this channel in [`dbv-specs-ops/docs/MICROSOFT_STORE.md`](./dbv-specs-ops/docs/MICROSOFT_STORE.md).

### Linux Release (automatic, via CI)

Unlike Windows, the `.deb` and `.AppImage` for Linux are **not built by hand**: `.github/workflows/release-linux.yml` builds them automatically.

- **New version (normal case):** running `git push --tags` for `vX.Y.Z` triggers the workflow on its own and uploads the artifacts as a **draft** GitHub Release. Fill in that same draft with the 3 Windows files (checklist above) instead of creating a Release from scratch, and click **Publish** once both platforms are ready.
- **Adding Linux to a version already published by hand (as happened with 0.7.0):** trigger it manually from GitHub's **Actions** tab (`Release Linux` → `Run workflow`) with the `draft` input set to **`false`** — this way it joins that version's already-published Release instead of looking for (and not finding) a draft. With `draft: true` on an already-published Release, the workflow fails on purpose instead of risking mishandling it.

### macOS Release (automatic, via CI)

Same as Linux, the `.dmg` and `.app` for macOS are **not built by hand**: `.github/workflows/release-macos.yml` builds them automatically on a `macos-latest` runner, without Apple signing or notarization (same reason as the local build — see the [🍎 macOS](#-macos) section).

- Same behavior as `release-linux.yml`: triggers on its own on `git push --tags`, uploads the artifacts as a draft (or joins an already-published Release via `workflow_dispatch` + `draft: false`).

---

## 📂 Project Structure

```
dbv-md-reader/
├── src-tauri/             # Rust source code and Tauri v2 configuration
│   ├── src/main.rs        # Rust entry point, CLI args and Tauri commands
│   ├── src/ai/            # AI backend (connections, ACP, confined files)
│   ├── src/images.rs      # Save pasted or dropped images into images/
│   ├── nsis/               # Branding assets and hooks for the Windows installer (NSIS)
│   ├── tauri.conf.json    # Base config + tauri.windows/linux/macos.conf.json (merged per platform)
│   └── Cargo.toml         # Rust dependencies (tauri, notify, ureq, etc.)
├── .github/workflows/     # CI: release-linux.yml + release-macos.yml (build on tag)
├── src/                   # Web UI (HTML/CSS/JS)
│   ├── index.html         # Main layout and TOC sidebar
│   ├── app.js             # Rendering logic (markdown-it, mermaid, Prism)
│   ├── ai/                # Optional AI (ES modules loaded on demand)
│   ├── sourcesync.js      # Editor ↔ preview sync (pure logic)
│   ├── imagepaste.js      # Paste or drop images (pure logic)
│   ├── headermenu.js      # Header menus (File, Tools, Preferences)
│   ├── nativemenu.js      # macOS menu bar: describes the header menus and Rust paints them
│   ├── i18n.js            # Language registry (+ i18n.ko.js); guides in apphelp_*.md and markdownhelp_*.md
│   └── styles.css         # Styles and color tokens
├── dbv-specs-ops/         # SDD specifications and engineering framework
│   ├── project.config.md  # Project identity and file headers
│   ├── docs/               # SPECIFICATIONS, ARCHITECTURE, DESIGN
│   ├── task.md             # Backlog and status snapshot
│   ├── memory.md           # Architecture decisions (ADRs)
│   └── CHANGELOG.md        # Version history
├── CLAUDE.md              # Activation for Claude Code
├── GEMINI.md              # Activation for Gemini CLI
├── ANTIGRAVITY.md         # Reference for Antigravity (VS Code)
├── start.cmd / stop.cmd   # Run scripts for Windows
├── start.sh / stop.sh     # Run scripts for Linux/macOS
├── LICENSE                # MIT license
└── README.md              # Spanish README (this file's counterpart, README.en.md, is the English version)
```

---

## 📋 Changelog

See [dbv-specs-ops/CHANGELOG.md](./dbv-specs-ops/CHANGELOG.md) for the version history.

---

## 🤝 Contributing

Want to propose a change or fix a bug? Contributions go through fork + Pull Request against `master` (a protected branch). Full guide, environment setup and pre-PR checklist in [CONTRIBUTING.md](./CONTRIBUTING.md).

---

## 🔷 Fun fact: a natural fit for Microsoft PowerToys

> Anecdotal note, not a claim of affiliation: **DBV Markdown Reader is not part of Microsoft PowerToys and is not backed by Microsoft.**

[PowerToys issue #45267](https://github.com/microsoft/PowerToys/issues/45267) asks for a lightweight, read-only "Markdown Reader" with TOC, search and Mermaid support — as an alternative to opening a full IDE just to read documentation. Without aiming for it on purpose, dbv-md-reader already meets most of those requirements:

| PowerToys #45267 requirement | Status in dbv-md-reader |
| --- | --- |
| Persistent, read-only viewer | ✅ |
| Clickable Table of Contents | ✅ |
| Active section highlighted while scrolling | ✅ |
| Zoom | ✅ |
| `Ctrl+F` search | ✅ |
| GitHub Flavored Markdown (tables, strikethrough, task lists, footnotes, autolinks, HTML) | ✅ |
| Mermaid diagrams | ✅ |
| Multiple independent windows | ✅ |
| Windows Explorer integration (`.md` association, context menu) | ✅ |
| WebView2 | ✅ |
| Lightweight architecture (see [benchmark](#-performance--measured-not-just-claimed)) | ✅ |
| Always on Top | ✅ |
| Windows Snap Layouts | ✅ |
| PowerToys Run | ❌ not implemented |
| Mica (Windows 11 translucent backdrop) | ❌ evaluated and shelved for now |
| WinUI 3 / Markdig | Not used — own architecture (Rust + Tauri v2 + `markdown-it`), not a functional limitation |

The architectural differences (Tauri instead of WinUI 3, `markdown-it` instead of Markdig) aren't shortcomings — they're another valid way of solving the same problem, already implemented and working.

---

## ☕ Did this app save you hours of work?

This app is and will always remain **100% free and open source**. If you found it useful, you help a ton by leaving a **⭐ star on GitHub** or sharing it with someone who could use it.

And if you feel you've found the Markdown reader & editor of your life, it's saving you hours of work, you can't wait to thank the developer… and simply can't resist clicking it 😄:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=flat&logo=paypal&logoColor=white)](https://www.paypal.com/donate?hosted_button_id=J5DXQN5VCBTVE)

---

## 📄 License

Licensed under [MIT](./LICENSE).

Copyright (c) 2026 David Bueno Vallejo

---

## ✍️ Author & Credits

### 👤 David Bueno Vallejo

> Original idea, architecture, project direction and testing on real hardware.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-davidbueno-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/davidbueno/)
[![Website](https://img.shields.io/badge/Web-davidbuenov.com-6366f1?logo=googlechrome&logoColor=white)](https://davidbuenov.com)
[![GitHub](https://img.shields.io/badge/GitHub-davidbuenov-181717?logo=github&logoColor=white)](https://github.com/davidbuenov)

### 🙏 Acknowledgements

Thanks to everyone who has helped by testing the app, finding bugs and suggesting improvements:

- José M. Alarcón Aguín
- Victor Estival — proposed adding "New document" to the native macOS menu in [#16](https://github.com/davidbuenov/dbv-md-reader/pull/16) (0.19.0).
- Julio Lorca
- Juan Ignacio Caballero — suggested the idea for the Directory Tree Explorer (RF-25/v0.13.0) in [Issue #5](https://github.com/davidbuenov/dbv-md-reader/issues/5).
- Jacinto Parga — fixed `.md` file association on Linux in [PR #9](https://github.com/davidbuenov/dbv-md-reader/pull/9).
- [Park-Young-Seok](https://github.com/Park-Young-Seok) — in 0.19.0: the Korean translation and the language selector ([#22](https://github.com/davidbuenov/dbv-md-reader/issues/22)), the reading width ([#21](https://github.com/davidbuenov/dbv-md-reader/issues/21), [#17](https://github.com/davidbuenov/dbv-md-reader/pull/17)), remembering the window ([#20](https://github.com/davidbuenov/dbv-md-reader/issues/20)) and the diagnosis of four bugs with a proposed fix each: WebView2 variables inherited from PowerToys Peek ([#23](https://github.com/davidbuenov/dbv-md-reader/pull/23)), code-block buttons ([#18](https://github.com/davidbuenov/dbv-md-reader/pull/18)), printing ([#19](https://github.com/davidbuenov/dbv-md-reader/pull/19)) and the welcome-screen flash ([#24](https://github.com/davidbuenov/dbv-md-reader/pull/24)).
- johnblommers — in 0.19.0: search inside the editor ([#11](https://github.com/davidbuenov/dbv-md-reader/issues/11)), the dialogs' folder ([#12](https://github.com/davidbuenov/dbv-md-reader/issues/12)), the editor font size ([#13](https://github.com/davidbuenov/dbv-md-reader/issues/13)) and reordering sections from the Index ([#15](https://github.com/davidbuenov/dbv-md-reader/issues/15)); also raised PDF control ([#14](https://github.com/davidbuenov/dbv-md-reader/issues/14)). In 0.20.0: the Index jump that missed the heading when images were loading ([#25](https://github.com/davidbuenov/dbv-md-reader/issues/25)) and "Check for updates" failing on Linux ([#26](https://github.com/davidbuenov/dbv-md-reader/issues/26)).
- [Miguel Regueira](https://github.com/MiguelRegueira) — in 0.20.0: proposed native macOS tabs ([#27](https://github.com/davidbuenov/dbv-md-reader/issues/27)), and his PR ([#28](https://github.com/davidbuenov/dbv-md-reader/pull/28)) uncovered that drag-and-drop and menus reached every window, plus the ideas of a per-document title and reserving the window when it is created.
- Óscar Ruíz Martín — in 0.20.0: proposed the editor's Vim mode and improvements to the File menu.
- Johannes Rexx — reported, on the Typst forum, that embedded HTML in a document (e.g. `<module>` inside an error traceback) was silently disappearing when exporting to Typst (RF-27).

### 🤖 Built with AI

| Tool | Role |
| --- | --- |
| **[Claude Code](https://claude.com/claude-code)** · *Anthropic* | Full pair programming: Rust/Tauri architecture, NSIS installer (`.md` association, single instance), signed update checking, security review and the `/ship` cycle end to end. |

> 🛠️ Built with the **[dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops)** framework — Spec-Driven Development, free and open.
