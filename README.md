# 短视频工作流 · Short-Video Workflow

> 一个短视频 up 主的完整做片流程：从**选题 → 脚本分镜 → 数据动效 HTML → AI 配音 → 剪辑 → 发布**，附一个可离线运行的**视频项目管理工具**。
>
> A short-video creator's end-to-end production workflow: **topic research → script & storyboard → data-motion HTML → AI voiceover → editing → publishing**, plus an offline **video-project dashboard** tool.

🔗 **在线工具 / Live tool**：https://easontangyh.github.io/short-video-workflow/

---

## 中文

### 这是什么

我做短视频的一整套流程，拆成 6 步，每一步用什么工具、怎么做、踩过哪些坑，都写在 [`docs/`](docs/) 里。配套的[视频项目中心](index.html)是我自己写的单文件网页，用来管理所有片子的进度（看板 / 甘特 / 截稿日历 / 素材库 / 复盘）。

### 6 步流程总览

| 步骤 | 目的 | 主要工具 | 产出 | 详细文档 |
| --- | --- | --- | --- | --- |
| 1️⃣ 选题 | 找到有传播力的热点角度 | `last30days-cn` 多平台热点研究 | 选题 + 差异化角度 | [docs/1-选题.md](docs/1-选题.md) |
| 2️⃣ 脚本 & 分镜 | 写口播稿，拆素材分镜 | AI 辅助 + 模板 | 脚本 md（含分镜表） | [docs/2-脚本分镜.md](docs/2-脚本分镜.md) |
| 3️⃣ 数据 HTML | 把数据做成动态可视化 | HyperFrames（HTML→MP4） | 透明 / 绿幕 MP4 片段 | [docs/3-数据HTML.md](docs/3-数据HTML.md) |
| 4️⃣ 配音 | 口播音频（克隆自己的声音） | GPT-SoVITS | 配音 wav | [docs/4-配音.md](docs/4-配音.md) |
| 5️⃣ 剪辑 | 素材拼接、抠图、字幕、音乐 | 剪映 / CapCut / 达芬奇 | 粗剪 → 精剪 | [docs/5-剪辑.md](docs/5-剪辑.md) |
| 6️⃣ 发布 | 终检、多平台发布、复盘 | 抖音 / B站 / 小红书 | 成片 + 数据复盘 | [docs/6-发布.md](docs/6-发布.md) |

> 全程用[视频项目中心](index.html)追踪每个项目卡在第几步、哪些片子快到截稿日。

### 如何使用本仓库

1. 从 [docs/1-选题.md](docs/1-选题.md) 开始，按顺序读 6 步。
2. 用 [`templates/`](templates/) 里的模板起新项目：`视频项目模板.md`（项目卡骨架）、`素材分镜模板.md`（分镜表）。
3. 想用在线工具：点上方 **Live tool** 链接（推荐 Arc / Chrome，Safari 不支持文件系统 API）。首次点「绑定项目」选一个存放项目 md 的文件夹即可。

### 目录结构

```
short-video-workflow/
├── README.md          本文件
├── index.html         视频项目中心（在线工具）
├── docs/              6 步工作流详解
└── templates/         项目卡 & 素材分镜模板
```

### 用到的第三方工具（均为开源，本仓库只引用不含本体）

- **选题**：[last30days-cn](https://github.com/Jesseovo/last30days-skill-cn) — 微博/B站/知乎/抖音/小红书等近 30 天热点研究
- **数据动效**：[HyperFrames](https://www.npmjs.com/package/hyperframes) — HTML → 确定性 MP4（`npx hyperframes`）
- **配音**：[GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) — 少样本语音克隆 TTS

### 许可证

代码与文档采用 [MIT License](LICENSE)。

---

## English

### What is this

My complete short-video production process, broken into 6 steps. Each step's tools, how-to, and gotchas live in [`docs/`](docs/). The bundled [Video Project Center](index.html) is a single-file web app I built to track every video's progress (kanban / Gantt / deadline calendar / asset library / retrospective).

### The 6-step pipeline

| Step | Goal | Main tool | Output |
| --- | --- | --- | --- |
| 1️⃣ Topic | Find a trending, differentiated angle | `last30days-cn` multi-platform research | Topic + angle |
| 2️⃣ Script & Storyboard | Write voiceover script, break into shots | AI-assisted + templates | Script md (with shot table) |
| 3️⃣ Data HTML | Turn data into motion graphics | HyperFrames (HTML→MP4) | Transparent / green-screen clips |
| 4️⃣ Voiceover | Voice audio (cloned voice) | GPT-SoVITS | Voiceover wav |
| 5️⃣ Editing | Assemble, key, subtitle, score | CapCut / DaVinci | Rough → fine cut |
| 6️⃣ Publish | QC, multi-platform release, review | Douyin / Bilibili / Xiaohongshu | Final video + analytics |

### How to use this repo

1. Read the 6 steps in order, starting at [docs/1-选题.md](docs/1-选题.md).
2. Start a new project from the [`templates/`](templates/).
3. To use the online tool, click the **Live tool** link above (use Arc / Chrome; Safari lacks the File System Access API). On first use, click "bind" and pick a folder holding your project `.md` files.

### Third-party tools (all open-source; this repo links to them, does not bundle them)

- **Topic research**: [last30days-cn](https://github.com/Jesseovo/last30days-skill-cn)
- **Motion graphics**: [HyperFrames](https://www.npmjs.com/package/hyperframes)
- **Voiceover**: [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)

### License

[MIT](LICENSE).
