![Three paper studies build a shot from a traveler, a mountain landscape and a camera frame.](assets/banner/banner.png)

# AI Art Prompt Builder

## 📖 Overview

Start with a character, choose where the scene takes place, then decide how to frame the shot. AI Art Prompt Builder turns those choices into text you can copy into your creative workflow. Compose in the browser, or work inside Google Sheets when you want reusable vocabulary, presets and a prompt history.

## 📑 Table of contents

[Features](#features) · [Architecture and stack](#architecture) · [Quick start](#start) · [Sheets studio](#studio) · [API and automation](#api) · [Layout](#layout) · [Verification and status](#status) · [License](#license)

<a id="features"></a>
## ✨ Key features

| What you want to do | Where to find it |
|---|---|
| Describe the same shot four ways | Select traits in Character, Scene and Camera. Choose **Multi-Format** for narrative, technical, poetic and bullet-point versions, then copy the one you want. [Web composer](App.tsx) |
| Try another visual direction | Start with a Cyberpunk Noir or Ethereal Fantasy preset in Sheets, adjust individual traits in the multi-select sidebar and save the result to the history log. [Studio menus and handlers](appscript/Code.js) |
| Expand the vocabulary | The browser imports category suggestions from Gemini. Its spreadsheet reader loads column-based vocabulary, and the composer starts with bundled sample data. [Gemini suggestions](services/geminiService.ts) · [Sheet reader](services/sheetService.ts) · [Composer](App.tsx) |
| Organize work around a prompt | Use the media studio tabs for web resources, an artwork registry, a production queue and NotebookLM source records. [Workbook setup](appscript/Code.js) · [API routes](appscript/Api.js) |
| Take a shot list into Blender | The Python tools include a previsualization script and an API-driven entry point. [Previsualization tools](appscript/tools/previz_from_api.py) · [Tool guide](appscript/tools/README.md) |

<a id="architecture"></a>
## 🏗️ System architecture and tech stack

The React 19 and TypeScript client reads spreadsheet columns through the Google Visualization CSV interface. Prompt formatting runs in the browser. The Apps Script project provides a second interface inside the workbook and exposes JSON actions for other clients.

```mermaid
flowchart LR
    Sheets[(Google Sheets)] -->|CSV vocabulary| Web[React composer]
    Gemini[Gemini] -->|Suggested traits| Web
    Web --> Prompt[Copyable prompt]
    Studio[In-sheet studio] <--> Sheets
    CLI[Python source and queue CLI] --> API[Apps Script web app]
    API <--> Sheets
```

Vite handles local development and production builds. The Python source-management CLI uses the standard library. [Package manifest](package.json) · [Browser data reader](services/sheetService.ts) · [CLI](scripts/sync_notebooklm_art_sources.py)

<a id="start"></a>
## ⚡ Quick start and deployment

From the repository root in PowerShell, with Node.js and npm installed:

```powershell
npm ci
npm run dev
```

For local Gemini use, configure `GEMINI_API_KEY` in an untracked `.env.local` before starting Vite. The Gemini client initializes when the module loads. Vite substitutes the value into browser code, so a public build must never contain a private key. [Vite configuration](vite.config.ts) · [Client initialization](services/geminiService.ts)

To produce the static frontend, run `npm run build`. Serve the resulting `dist/` directory on a static host, or use `npm run preview` to inspect it locally. The spreadsheet backend deploys separately as a Sheets-bound Apps Script project. Its web-app deployment exposes the GET and POST entry points. [Build scripts](package.json) · [Apps Script manifest](appscript/appsscript.json) · [Web handlers](appscript/Api.js)

<a id="studio"></a>
## 📊 Google Sheets dynamic studio

In a workbook you control, open **🎨 AI Prompt Builder → ⚙️ Setup / Rebuild In-Sheet Studio**. The studio uses contiguous vocabulary columns in `DB_Character`, `DB_Scene` and `DB_Camera`. Keep each category header directly above its values when extending a list. Choose a preset, adjust the selections and use **1-Click Copy Generated Prompt** or **Save In-Sheet Prompt to History Log**. The **Media Studio & Automation** submenu creates the companion tabs and configures Drive artwork indexing. [Setup, menus and formulas](appscript/Code.js)

<a id="api"></a>
## 🌐 Web app API and NotebookLM automation

Append `?action=health` to your Apps Script web-app URL for a health response, or `?action=categories` for the vocabulary. To format a selection, POST JSON with the `prompt` action. For example:

```json
{"action":"prompt","selections":{"character":{},"scene":{"Lighting":"Golden hour"},"camera":{}},"formats":true}
```

The read actions `resources`, `artwork`, `queue` and `notebooklm` expose the corresponding workbook tables. The Python CLI can register a title, parse a file or directory, configure the notebook reference, or enqueue a production item. These commands manage workbook records. Rendering a queued image and importing a source into NotebookLM are separate downstream steps. [API dispatcher](appscript/Api.js) · [CLI implementation](scripts/sync_notebooklm_art_sources.py)

```powershell
py -3 scripts/sync_notebooklm_art_sources.py --help
```

Use `--url` to target your own deployment. Choose `--list` to inspect tracked sources, `--file` or `--dir` to register notes, and `--enqueue` to add a production item.

<a id="layout"></a>
## 📁 Repository layout

| Path | Contents |
|---|---|
| [App.tsx](App.tsx) and [services/](services/) | Browser composer, vocabulary loading and Gemini suggestions |
| [appscript/](appscript/) | Workbook menus, dashboard, web API, migrations and video helpers |
| [appscript/docs/](appscript/docs/) | Shot-list design, data models and archive notes |
| [scripts/](scripts/) | Endpoint checks and source/queue CLI |
| [assets/banner/](assets/banner/) | README artwork, social preview and editable fallback |

<a id="status"></a>
## 🛡️ Verification, status and maintenance

Run `npm run typecheck` for a local TypeScript check. Run `npm test` when a network connection to the configured workbook and web app is available. It runs the type check followed by `npm run test:reachability`, which probes sheet CSVs and API responses. Build verification is a separate `npm run build` command. [Package scripts](package.json) · [Endpoint checks](scripts/verify-endpoints.js)

Vocabulary counts and deployed endpoint health depend on the configured workbook. For ongoing video and creative-tool work, consult the [project goals](appscript/GOALS.md) and [shot-list design](appscript/docs/SHOT_LIST_DESIGN.md). When changing the project, check the [contributor rules](AGENTS.md), update the corresponding feature links and refresh the [art direction](assets/banner/BANNER_BRIEF.md) if the three-part workflow changes.

<a id="license"></a>
## 📄 License

Released under the [MIT License](LICENSE).
