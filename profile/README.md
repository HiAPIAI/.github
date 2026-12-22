# HiAPI

**One API, all AI models.**

HiAPI is an AI API platform for developers and AI Agents. Use one key (or OAuth via Remote MCP) to call 300+ image, video, audio, and LLM models, or start from tested creative workflows and prompt collections with runnable API shapes.

[Website](https://hiapi.ai/en?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [Get API Key](https://hiapi.ai/en/sign?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [Pricing](https://hiapi.ai/en/pricing?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [Models](https://hiapi.ai/en/models?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [Docs](https://hiapi.ai/en/docs?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [Remote MCP](https://hiapi.ai/en/docs/agent/mcp?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)

> **HiAPI Matrix:** 🤖 [Remote MCP](https://github.com/HiAPIAI/hiapi-mcp) · 🔌 [n8n Node](https://github.com/HiAPIAI/n8n-nodes-hiapi) · 🛠️ [Agent Skills](https://github.com/HiAPIAI/hiapi-skills) · 🎬 [Opus 5.5 Video Styles](https://github.com/HiAPIAI/awesome-opus-5-5-video-styles) · 📦 [AI Video Workflows](https://github.com/HiAPIAI/awesome-ai-video-workflows) · ✨ [Awesome GPT-6.3](https://github.com/HiAPIAI/awesome-gpt-6.3) · 🪂 [Skydive Tapes](https://github.com/HiAPIAI/skydive-tapes) · 📖 [API Docs](https://hiapi.ai/en/docs?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)

**Latest:** 🔌 [n8n-nodes-hiapi](https://github.com/HiAPIAI/n8n-nodes-hiapi) — zero-dependency n8n community node (`npm i n8n-nodes-hiapi`, n8n Cloud verified) for 300+ image/video/audio/3D models via one async API with 4 import-ready examples · 🪂 [skydive-tapes](https://github.com/HiAPIAI/skydive-tapes) — 40 curated OpenAI Skydive clips (6 official demos, 24 dev tests, 10 confirmed fails) with interactive dark-mode gallery · ✨ [awesome-gpt-6.3](https://github.com/HiAPIAI/awesome-gpt-6.3) — Dec 16–24 GPT-6.3 Astra challenge & prompt collection (US$10 credits for featured entries, +US$50 for top 3) · 🤖 [hiapi-mcp](https://github.com/HiAPIAI/hiapi-mcp) — Remote MCP (`https://mcp.hiapi.sh/mcp`) with browser OAuth 2.1 for 300+ models · 🛠️ [hiapi-skills](https://github.com/HiAPIAI/hiapi-skills) — 8 bundled AI Agent skills in one install (`npx skills add HiAPIAI/hiapi-skills`) · 🎬 [awesome-opus-5-5-video-styles](https://github.com/HiAPIAI/awesome-opus-5-5-video-styles) — 425 Opus 5.5 video prompts across 12 visual styles · 📦 [awesome-ai-video-workflows](https://github.com/HiAPIAI/awesome-ai-video-workflows) — product, UGC, and ad video workflows.

---

## Quickstart

Every media model runs on one contract — the [Unified Async API](https://hiapi.ai/en/docs/api-guides/media-generation?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org). Create a task:

```bash
curl -X POST https://api.hiapi.ai/v1/tasks \
  -H "Authorization: Bearer $HIAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nano-banana-3",
    "input": {
      "prompt": "Create a cinematic product image for an AI API platform",
      "aspect_ratio": "16:9",
      "resolution": "1K"
    }
  }'
```

It returns `data.taskId`. Poll until the task succeeds:

```bash
curl https://api.hiapi.ai/v1/tasks/{taskId} \
  -H "Authorization: Bearer $HIAPI_API_KEY"
```

```json
{
  "data": {
    "taskId": "task_123",
    "status": "success",
    "output": [{ "type": "image", "url": "https://cdn.example.com/image.png" }]
  }
}
```

The same `POST /v1/tasks` shape works for every media model — swap `model` and `input` per the [model catalog](https://hiapi.ai/en/models?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org). Get your key at [HiAPI Console](https://hiapi.ai/en/sign?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) or integrate with the official [SDK guides](https://hiapi.ai/en/docs/sdk?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org).

---

## Start Here

| What you need | Link | Use it for |
| --- | --- | --- |
| API key | [Sign in / Get API Key](https://hiapi.ai/en/sign?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) | Create the key used by the API, SDKs, agents, and MCP clients |
| Remote MCP | [hiapi-mcp](https://github.com/HiAPIAI/hiapi-mcp) | Connect Claude Code, Codex, Cursor, Windsurf & VS Code to 300+ models via `https://mcp.hiapi.sh/mcp` |
| Agent Skills | [hiapi-skills](https://github.com/HiAPIAI/hiapi-skills) | 8 bundled core skills (`npx skills add HiAPIAI/hiapi-skills`) + full HiAPI skills directory |
| Opus 5.5 video styles | [awesome-opus-5-5-video-styles](https://github.com/HiAPIAI/awesome-opus-5-5-video-styles) | 425 Claude Opus 5.5 video prompts sorted into 12 copy-ready visual styles |
| AI product video workflows | [awesome-ai-video-workflows](https://github.com/HiAPIAI/awesome-ai-video-workflows) | Turn product images into ecommerce video ads, UGC ads, launch videos, Reels & Shorts |
| GPT-6.3 Astra showcase | [awesome-gpt-6.3](https://github.com/HiAPIAI/awesome-gpt-6.3) | Dec 16–24 GPT-6.3 Astra challenge, real-world demos, prompts, and reproductions |
| OpenAI Skydive archive | [skydive-tapes](https://github.com/HiAPIAI/skydive-tapes) | 40 verified Skydive sessions (demos, Excel/Blender/Premiere/QA tests & confirmed fails) |
| Image prompt gallery | [awesome-gpt-image-2-prompts](https://github.com/HiAPIAI/awesome-gpt-image-2-prompts) | 118 output-backed GPT Image 2 recipes you can copy and adapt |
| Video prompt gallery | [awesome-seedance-2-0-prompts](https://github.com/HiAPIAI/awesome-seedance-2-0-prompts) | 163 Seedance 2.0 video recipes across product, social, cinematic, and image-to-video |
| Realistic video prompts | [realistic-video-prompting](https://github.com/HiAPIAI/realistic-video-prompting) | Model-agnostic phone, DV, VHS, Super 8, GoPro, CCTV, documentary, and anti-AI prompt preflight |
| Official SDKs | [Python](https://github.com/HiAPIAI/hiapi-python) · [Node.js](https://github.com/HiAPIAI/hiapi-node) · [Go](https://github.com/HiAPIAI/hiapi-go) · [Java](https://github.com/HiAPIAI/hiapi-java) | Zero-dependency clients for the unified async task API (`/v1/tasks`) |
| Workflow plugins | [ComfyUI](https://github.com/HiAPIAI/hiapi-comfyui) · [Dify](https://github.com/HiAPIAI/hiapi-dify-plugin) · [n8n](https://github.com/HiAPIAI/n8n-nodes-hiapi) | Drop-in nodes and plugins for visual AI pipelines |
| API docs & SDKs | [hiapi.ai/en/docs](https://hiapi.ai/en/docs?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) | Model parameters, unified async API, pricing, and Node/Python/Go/Java SDK guides |

---

## Use HiAPI from AI Agents

### Remote MCP (300+ models, OAuth 2.1)

Connect Claude Code in two lines — no manual API key pasting:

```bash
claude mcp add --scope user --transport http hiapi https://mcp.hiapi.sh/mcp
claude mcp login hiapi
```

For Cursor and other Streamable HTTP MCP clients:

```json
{
  "mcpServers": {
    "hiapi": {
      "url": "https://mcp.hiapi.sh/mcp"
    }
  }
}
```

Full client guides (Claude Code, Codex, Cursor, Windsurf, VS Code): [hiapi-mcp](https://github.com/HiAPIAI/hiapi-mcp) · [Remote MCP docs](https://hiapi.ai/en/docs/agent/mcp?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)

### Agent Skills (8 bundled skills)

Install all 8 bundled core skills (`hiapi-gpt-image-2-6`, `hiapi-seedance-2-5-video`, `hiapi-seedance-2-0-video`, `hiapi-happyhorse-1-0-video`, `hiapi-video-prompt-generator`, `hiapi-2d-to-3d-video`, `hiapi-hand-painted-animation`, `hiapi-brand-kit`) in one command:

```bash
npx skills add HiAPIAI/hiapi-skills
```

Or install in Claude Code via the plugin marketplace:

```text
/plugin marketplace add HiAPIAI/hiapi-skills
/plugin install hiapi@hiapi
```

All skills and standalone repositories: [hiapi-skills](https://github.com/HiAPIAI/hiapi-skills) · [Skills guide](https://hiapi.ai/en/docs/agent/skills?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)

---

## 中文

**一个 API，所有 AI 模型。**

HiAPI 是面向开发者和 AI Agent 的 AI API 平台。一个密钥（或通过 Remote MCP 浏览器 OAuth 登录）即可调用 300+ 图像、视频、音频和文本大模型，也可以从经过验证的创意工作流和提示词图鉴直接上手。

[官网](https://hiapi.ai/zh?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [获取 API Key](https://hiapi.ai/zh/sign?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [查看价格](https://hiapi.ai/zh/pricing?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [模型广场](https://hiapi.ai/zh/models?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [文档](https://hiapi.ai/zh/docs?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) · [Remote MCP](https://hiapi.ai/zh/docs/agent/mcp?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)

**最新动态：** 🔌 [n8n-nodes-hiapi](https://github.com/HiAPIAI/n8n-nodes-hiapi) — 零依赖 n8n 社区节点（`n8n-nodes-hiapi`，已过 n8n Cloud 校验），一个异步节点调 300+ 图/视频/音频/3D 模型，内置 4 个即用示例工作流 · 🪂 [skydive-tapes](https://github.com/HiAPIAI/skydive-tapes) — 40 条 OpenAI Skydive 实录合集（6 条官方演示、24 条开发者实测、10 条作者确认翻车）配交互画廊 · ✨ [awesome-gpt-6.3](https://github.com/HiAPIAI/awesome-gpt-6.3) — 12 月 16–24 日 GPT-6.3 Astra 作品征集与提示词精选（入选获 US$10 额度，前三名再奖 US$50） · 🤖 [hiapi-mcp](https://github.com/HiAPIAI/hiapi-mcp) — Remote MCP（`https://mcp.hiapi.sh/mcp`）支持浏览器 OAuth 2.1 一键接入 300+ 模型 · 🛠️ [hiapi-skills](https://github.com/HiAPIAI/hiapi-skills) — 一条命令安装 8 个核心 Agent Skills（`npx skills add HiAPIAI/hiapi-skills`） · 🎬 [awesome-opus-5-5-video-styles](https://github.com/HiAPIAI/awesome-opus-5-5-video-styles) — 425 条按 12 种画风分类的 Opus 5.5 视频提示词 · 📦 [awesome-ai-video-workflows](https://github.com/HiAPIAI/awesome-ai-video-workflows) — 电商产品、UGC 与广告视频工作流。

### 快速上手

所有媒体模型都走同一套[统一异步接口](https://hiapi.ai/zh/docs/api-guides/media-generation?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)。创建任务：

```bash
curl -X POST https://api.hiapi.ai/v1/tasks \
  -H "Authorization: Bearer $HIAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nano-banana-3",
    "input": {
      "prompt": "为一个 AI API 平台生成一张电影感产品图",
      "aspect_ratio": "16:9",
      "resolution": "1K"
    }
  }'
```

接口返回 `data.taskId`，轮询 `GET /v1/tasks/{taskId}` 直到 `status` 为 `success`，结果在 `data.output[]`。换模型只需替换 `model` 和 `input`，参数见[模型广场](https://hiapi.ai/zh/models?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)与 [SDK 指南](https://hiapi.ai/zh/docs/sdk?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)。

### 从这里开始

| 你需要什么 | 链接 | 用途 |
| --- | --- | --- |
| API Key | [登录 / 获取 API Key](https://hiapi.ai/zh/sign?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) | 创建 API、SDK、Agent 与 MCP 调用所需的密钥 |
| Remote MCP | [hiapi-mcp](https://github.com/HiAPIAI/hiapi-mcp) | 在 Claude Code、Codex、Cursor、Windsurf、VS Code 一键连接 300+ 模型 |
| Agent Skills | [hiapi-skills](https://github.com/HiAPIAI/hiapi-skills) | 一条命令安装 8 个内置核心技能（`npx skills add HiAPIAI/hiapi-skills`）与完整技能目录 |
| Opus 5.5 视频画风库 | [awesome-opus-5-5-video-styles](https://github.com/HiAPIAI/awesome-opus-5-5-video-styles) | 425 条按 12 种视觉画风整理的 Opus 5.5 视频提示词图鉴 |
| AI 商品视频工作流 | [awesome-ai-video-workflows](https://github.com/HiAPIAI/awesome-ai-video-workflows) | 把商品图变成电商视频广告、UGC 广告、新品发布片与短视频 |
| GPT-6.3 Astra 精选 | [awesome-gpt-6.3](https://github.com/HiAPIAI/awesome-gpt-6.3) | 12 月 16–24 日 GPT-6.3 Astra 案例征集、真实演示与提示词复现 |
| OpenAI Skydive 实录库 | [skydive-tapes](https://github.com/HiAPIAI/skydive-tapes) | 40 条双语核验实录（官方演示、Excel/Blender/Premiere 实测与确认翻车样本） |
| 图片提示词库 | [awesome-gpt-image-2-prompts](https://github.com/HiAPIAI/awesome-gpt-image-2-prompts) | 118 条带真实效果图的 GPT Image 2 配方，可直接复制改写 |
| 视频提示词库 | [awesome-seedance-2-0-prompts](https://github.com/HiAPIAI/awesome-seedance-2-0-prompts) | 163 条 Seedance 2.0 配方，涵盖产品、社媒、电影感与图生视频 |
| 真实感视频提示词 | [realistic-video-prompting](https://github.com/HiAPIAI/realistic-video-prompting) | 面向所有视频模型的手机、DV、VHS、Super 8、GoPro、监控、纪录片与去 AI 感提示词核对 |
| 官方 SDK | [Python](https://github.com/HiAPIAI/hiapi-python) · [Node.js](https://github.com/HiAPIAI/hiapi-node) · [Go](https://github.com/HiAPIAI/hiapi-go) · [Java](https://github.com/HiAPIAI/hiapi-java) | 统一异步任务接口（`/v1/tasks`）零依赖客户端 |
| 工作流插件 | [ComfyUI](https://github.com/HiAPIAI/hiapi-comfyui) · [Dify](https://github.com/HiAPIAI/hiapi-dify-plugin) · [n8n](https://github.com/HiAPIAI/n8n-nodes-hiapi) | 可视化 AI 编排节点与工具插件 |
| API 文档与 SDK | [hiapi.ai/zh/docs](https://hiapi.ai/zh/docs?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org) | 模型参数、统一异步接口、价格与 Node/Python/Go/Java SDK 接入指南 |

### 在 AI Agent 中使用

**Remote MCP** — 在 Claude Code 中两行完成接入（浏览器 OAuth 授权，无需手贴 Key）：

```bash
claude mcp add --scope user --transport http hiapi https://mcp.hiapi.sh/mcp
claude mcp login hiapi
```

更多客户端配置：[hiapi-mcp](https://github.com/HiAPIAI/hiapi-mcp) · [Remote MCP 接入文档](https://hiapi.ai/zh/docs/agent/mcp?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)

**Agent Skills** — 一条命令安装全部 8 个核心技能：

```bash
npx skills add HiAPIAI/hiapi-skills
```

全部技能与独立仓库：[hiapi-skills](https://github.com/HiAPIAI/hiapi-skills) · [技能指南](https://hiapi.ai/zh/docs/agent/skills?utm_source=github&utm_medium=org-profile&utm_campaign=hiapi-org)
