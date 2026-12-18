<div align="center">

<h1>Gobang · 跨平台五子棋</h1>

<p><strong>基于 Rust 共享内核（WASM + Tauri v2）与 React 打造的跨平台 15×15 五子棋</strong></p>

<p>一份高性能 Rust 博弈规则与 Minimax / Alpha-Beta AI 内核，同时编译为 WebAssembly 驱动网页端与原生 Tauri v2 驱动桌面与移动端，带来丝滑的人人对战与人机对弈体验。</p>

<p>
  <img src="https://img.shields.io/badge/Stack-React_18_%2B_TypeScript_%2B_Rust-61DAFB?style=flat-square" alt="React 18 + TypeScript + Rust" />
  <img src="https://img.shields.io/badge/Runtime-WASM_%2B_Tauri_v2-7c3aed?style=flat-square" alt="WASM + Tauri v2" />
  <img src="https://img.shields.io/badge/Platforms-Web%20%7C%20macOS%20%7C%20iOS%20%7C%20Android-555555?style=flat-square" alt="Platforms" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/gobang?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#开发者参考">开发者参考</a> ·
  <a href="#社区与开源协议">社区与协议</a>
</p>

</div>

---

## 核心亮点

- **单一 Rust 共享引擎（`shared_core/`）** — 将 15×15 胜负判定与多线程（`rayon`）Minimax / Alpha-Beta AI 搜索全部沉淀在 Rust 内核中，Web 与原生端共用一套逻辑。
- **WASM + Tauri v2 双端适配** — 在 Tauri 桌面/移动端直接走原生 IPC 调用 Rust AI（`src-tauri/`），在浏览器中自动走 WebAssembly（`wasm_lib/`），并保留 TypeScript 兜底实现。
- **多层级威胁评估策略** — 精准识别五连、活四、冲四、活三、眠三与活二棋型，结合执黑进攻、执白防守与天元开局策略。
- **Canvas 木纹棋盘与触控适配** — 基于 HTML5 Canvas 绘制立体棋子与落子预览，支持桌面端与手机横竖屏自适应布局。
- **PVP / PVC 双模式与悔棋计分** — 支持双人对战及人机自由选边，支持每人每局一次悔棋与差异化计分规则（常规胜 `+1`、己方悔棋胜 `0`、对手悔棋胜 `+2`）。

---

## 快速上手

### 环境要求

- **Node.js** `16+` & **npm** `6+`
- **Rust** `1.70+` & **`wasm-pack`**（用于编译 WebAssembly 与 Tauri 原生壳）

### 本地运行（`Web` / 桌面端 / 移动端）

```bash
# 1. 克隆仓库并安装依赖
git clone https://github.com/caixy-plus/gobang.git
cd gobang
npm install

# 2. 编译 WASM 并启动 Web 开发服务器（http://localhost:3000）
npm start

# 3. 启动或打包 Tauri v2 桌面端 / 移动端
npm run tauri:dev
npm run tauri:build
npm run tauri:android:dev
npm run tauri:ios:dev    # 仅 macOS
```

---

## 开发者参考

详细混合架构与多端打包指南请参阅 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)、[docs/AI_ARCHITECTURE.md](docs/AI_ARCHITECTURE.md)、[MOBILE_BUILD.md](MOBILE_BUILD.md) 与 [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)。

<details>
<summary><b>混合架构与引擎调度流程</b></summary>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
  UI["React 18 + TypeScript Canvas 前端 (src/)"] -->|"Tauri 环境"| TauriAdapter["tauriAI.ts (Tauri v2 IPC)"]
  UI -->|"浏览器环境"| WasmAdapter["wasmAI.ts (wasm-pack WASM)"]
  TauriAdapter --> Core["shared_core (Rust 棋规与 Alpha-Beta AI)"]
  WasmAdapter --> WasmLib["wasm_lib (wasm-bindgen cdylib)"] --> Core
```

</details>

<details>
<summary><b>目录结构与常用脚本</b></summary>

```text
gobang/
├── Cargo.toml           # Rust Workspace（shared_core、src-tauri、wasm_lib）
├── shared_core/         # 共享 Rust 游戏逻辑与 Alpha-Beta AI 引擎
├── wasm_lib/            # 通过 wasm-pack 编译的 WebAssembly 绑定
├── src-tauri/           # Tauri v2 桌面与移动端原生外壳
├── src/                 # React 18 + TypeScript + Tailwind CSS 界面与 Canvas 棋盘
├── docs/                # 系统与 AI 架构文档
└── deploy.sh            # Web / 桌面 / 移动端构建辅助脚本
```

| 脚本 | 说明 |
| :--- | :--- |
| `npm run build:wasm` | 编译 `wasm_lib` 并将产物同步至 `src/wasm/` |
| `npm run build` | 编译 WASM 与 React 生产前端包 |
| `npm run tauri:build` | 使用 Tauri v2 打包原生桌面应用 |
| `npm run tauri:build:android-release` | 构建 Android Release APK |
| `npm run tauri:build:ios` | 构建 iOS 应用（仅 macOS） |

</details>

---

## 社区与开源协议

- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/gobang/issues)
- 欢迎提交 Issue 与 Pull Request！

基于 [MIT License](LICENSE) 开源。
