<div align="center">

<h1>Gobang</h1>

<p><strong>Cross-Platform 15×15 Gomoku Powered by Rust (WASM + Tauri v2) &amp; React</strong></p>

<p>Play local two-player or human-vs-AI matches on Web, desktop, and mobile — sharing a single high-performance Rust Minimax / Alpha-Beta engine compiled to both WebAssembly and native Tauri IPC.</p>

<p>
  <img src="https://img.shields.io/badge/Stack-React_18_%2B_TypeScript_%2B_Rust-61DAFB?style=flat-square" alt="React 18 + TypeScript + Rust" />
  <img src="https://img.shields.io/badge/Runtime-WASM_%2B_Tauri_v2-7c3aed?style=flat-square" alt="WASM + Tauri v2" />
  <img src="https://img.shields.io/badge/Platforms-Web%20%7C%20macOS%20%7C%20iOS%20%7C%20Android-555555?style=flat-square" alt="Platforms" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/gobang?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#for-developers">For Developers</a> ·
  <a href="#community--license">Community</a>
</p>

</div>

---

## Highlights

- **Single Shared Rust Core (`shared_core/`)** — Implements game rules, state validation, and a multi-tier Minimax / Alpha-Beta AI engine once in Rust (`rayon`-enabled) for both Web and native apps.
- **Dual Execution Targets (`wasm_lib/` & `src-tauri/`)** — Automatically dispatches moves to native **Tauri v2 IPC** inside desktop/mobile shells and falls back cleanly to **WebAssembly** in browsers (with a pure TypeScript fallback).
- **Threat-Aware Go/Gomoku AI** — Evaluates five-in-a-row, open-four, blocked-four, open-three, sleep-three, and two-in-a-row patterns with black-attack / white-counter strategies and tengen opening logic.
- **Smooth Canvas Board & Responsive UI** — Crisp HTML5 Canvas rendering with wood-grain aesthetics, piece placement previews, responsive touch targets, and portrait/landscape viewport adaptation.
- **PVP & PVC Modes with Undo & Scoring** — Supports local two-player matches and human-vs-AI games (choose Black or White), one-per-game undo, and score tracking (`+1` normal win, `0` win after undo, `+2` win if opponent undid).

---

## Quick Start

### Prerequisites

- **Node.js** `16+` & **npm** `6+`
- **Rust** `1.70+` & **`wasm-pack`** (for WebAssembly & Tauri desktop/mobile builds)

### Run Locally (`Web`, `Desktop`, `Mobile`)

```bash
# 1. Clone the repository and install JS dependencies
git clone https://github.com/caixy-plus/gobang.git
cd gobang
npm install

# 2. Build WASM core and start the Web dev server (http://localhost:3000)
npm start

# 3. Run or build Tauri v2 native desktop / mobile apps
npm run tauri:dev
npm run tauri:build
npm run tauri:android:dev
npm run tauri:ios:dev    # macOS only
```

---

## For Developers

Detailed architecture and build guides are available in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/AI_ARCHITECTURE.md](docs/AI_ARCHITECTURE.md), [MOBILE_BUILD.md](MOBILE_BUILD.md), and [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md).

<details>
<summary><b>Hybrid Architecture Overview</b></summary>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
  UI["React 18 + TypeScript Canvas UI (src/)"] -->|"Tauri Runtime?"| TauriAdapter["tauriAI.ts (Tauri v2 IPC)"]
  UI -->|"Browser Runtime?"| WasmAdapter["wasmAI.ts (wasm-pack WASM)"]
  TauriAdapter --> Core["shared_core (Rust Game Logic & Alpha-Beta AI)"]
  WasmAdapter --> WasmLib["wasm_lib (wasm-bindgen cdylib)"] --> Core
```

</details>

<details>
<summary><b>Workspace Layout &amp; Build Scripts</b></summary>

```text
gobang/
├── Cargo.toml           # Rust workspace (shared_core, src-tauri, wasm_lib)
├── shared_core/         # Shared Rust game rules & Alpha-Beta AI engine
├── wasm_lib/            # WebAssembly bindings compiled via wasm-pack
├── src-tauri/           # Tauri v2 native desktop & mobile shell
├── src/                 # React 18 + TypeScript + Tailwind CSS UI & Canvas board
├── docs/                # Architecture & AI design documentation
└── deploy.sh            # Web / desktop / mobile build & deployment helper
```

| Script | Description |
| :--- | :--- |
| `npm run build:wasm` | Compile `wasm_lib` via `wasm-pack` and copy artifacts into `src/wasm/` |
| `npm run build` | Build WASM + production React bundle |
| `npm run tauri:build` | Package native desktop app via Tauri v2 |
| `npm run tauri:build:android-release` | Build release Android APK via Tauri |
| `npm run tauri:build:ios` | Build iOS app via Tauri (macOS only) |

</details>

---

## Community & License

- Feedback, bug reports, and ideas: [GitHub Issues](https://github.com/caixy-plus/gobang/issues)
- Pull requests are welcome!

Licensed under the [MIT License](LICENSE).
