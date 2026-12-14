# GitHub 今日 AI Trending 测开分析（2026-12-14）

## AI 架构与趋势

### 今日结构分布（粗分类）
- AI Agent / 编排框架: 5 个
- RAG / 知识库: 1 个

### 热门项目速览

#### 1. heygen-com/hyperframes
- 链接：https://github.com/heygen-com/hyperframes
- 归类：AI Agent / 编排框架
- Stars：102893
- 主要语言：TypeScript
- Topics：agent-skills, ai, ai-agents, ai-video, ai-video-editor, animation, claude-code, ffmpeg, gsap, html, html-to-video, mcp
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

#### 2. mksglu/context-mode
- 链接：https://github.com/mksglu/context-mode
- 归类：AI Agent / 编排框架
- Stars：39952
- 主要语言：JavaScript
- Topics：antigravity, claude, claude-code, claude-code-hooks, claude-code-plugins, claude-code-skill, codex, codex-cli, context-mode, copilot, cursor-plugin, kiro
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.
  - **The plugin is free forever.** Use it at home and at work, free of charge, under a source-available license.
  - **Runs on your machine.** The hooks, the sandbox and search run as local processes next to your agent.
  - **The plugin keeps your data on your machine.** Every index lives in `~/.context-mode`: one `context.db` per project.
  - **Zero telemetry.** The plugin keeps all usage data on your machine. Security and privacy lists each network call it makes.
  - **Works offline after install.** Sandbox runs, file indexing and search use local SQLite and your own runtimes.

#### 3. abhinavxd/libredesk
- 链接：https://github.com/abhinavxd/libredesk
- 归类：AI Agent / 编排框架
- Stars：4666
- 主要语言：Go
- Topics：ai-agent, chat-widget, customer-service, customer-success, customer-support, customer-support-automation, golang, helpcenter, helpdesk, intercom, knowledge-base, livechat
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Open-source, self-hosted customer support desk in a single binary. A lightweight alternative to Intercom, Zendesk, Chatwoot.
  - **Shared inbox:** Handle email, live chat, and WhatsApp conversations in one place.
  - **Live chat:** Add a real-time chat widget to your website.
  - **WhatsApp:** Connect a number through the Meta Cloud API.
  - **Inbox organization:** Use teams, tags, custom statuses, custom attributes, snoozing, and search.
  - **Help center:** Publish a searchable, multilingual knowledge base.

#### 4. openai/skills
- 链接：https://github.com/openai/skills
- 归类：AI Agent / 编排框架
- Stars：29677
- 主要语言：Python
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Skills Catalog for Codex
  - Using skills in Codex（https://developers.openai.com/codex/skills）
  - Create custom skills in Codex（https://developers.openai.com/codex/skills/create-skill）
  - Agent Skills open standard（https://agentskills.io）

#### 5. twobirdsfly/Hentai-Park
- 链接：https://github.com/twobirdsfly/Hentai-Park
- 归类：RAG / 知识库
- Stars：14262
- 主要语言：TypeScript
- 项目特色（基于 description/README 片段的轻量提炼）：
  - 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls
  - **Android 手机、Android 平板**：均可安装 Android 7.0+ APK，多数设备选 `arm64-v8a`。平板的大屏布局与交互仍在验证中。
  - **iPhone、iPad**：iOS 或 iPadOS 15 及以上可试用，IPA 需签名后安装。
  - **Windows**：按设备选择 x64 或 ARM64 安装程序或便携 ZIP。
  - **macOS**：原生客户端仍在开发，当前发布页暂无 macOS 安装包。
  - **Linux** 可在 Ubuntu 26.04 x86_64 上本地构建和安装原生预览版，发布页暂未提供安装包。

#### 6. AlexsJones/llmfit
- 链接：https://github.com/AlexsJones/llmfit
- 归类：AI Agent / 编排框架
- Stars：40573
- 主要语言：Rust
- Topics：gguf, llm, localai, mlx, skill, unsloth
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Hundreds of models & providers. One command to find what runs on your hardware.
  - **Hardware Auto-Detection**: Detects CPU cores, system RAM, available discrete/integrated GPUs, VRAM, and unified memory architecture (NVIDIA CUDA, Apple Silicon, AMD ROCm, Intel OneAPI).
  - **Model Compatibility Engine**: Analyzes model parameter counts, context lengths, and quantization formats (GGUF, AWQ, GPTQ, EXL2) to project memory footprints and tokens-per-second performance.
  - **Interactive TUI & Web Dashboard**: Choose between a lightweight, zero-dependency terminal interface or a feature-rich web dashboard.
  - **REST API Endpoint**: Exposes standard HTTP JSON endpoints (`/api/v1/system`, `/api/v1/models`) for integration into orchestrators, dashboards, and automated deployment pipelines.
  - **Multi-Platform Support**: macOS (Apple Silicon & Intel), Linux (x86_64 & ARM64), and Windows (x86_64).

## 对日常 QA 工作的工程化启发（如何测试此类架构）

### 1) 面向 AI Agent 产品质量的通用原则

- 把 LLM 当作不可控依赖：测试要尽可能确定性（Mock/回放/固定评测集），线上靠观测性兜底。
- 优先把输出结构化：JSON Schema / 受控枚举 / error code，让断言从‘主观’变成‘可自动化判定’。
- 关键路径必须可回放：对话、工具调用、检索命中、模型版本，都要可复现。

### 2) 按架构类型给测试策略（可直接套用）

#### AI Agent / 编排框架
- 将“正确性”拆成：接口契约正确 + 业务规则正确 + 模型/提示词行为可控 + 观测性可追溯。
- 默认把 LLM 视为“不确定的外部依赖”，用 Mock/录制回放/固定种子/评测集来把测试变成确定性。
- 把可测性当作架构能力：强制结构化输出（JSON Schema）、明确错误码、全链路 trace_id。
- 重点测：工具调用（tool/function calling）分支覆盖、状态机/工作流回滚、长链路超时与重试策略。
- 用 Golang Ginkgo 做后端校验：对每个工具 API 做 contract test + 幂等性测试 + 权限边界测试。
- 把关键对话流固化成“场景回放测试”：同一输入在固定依赖下输出必须稳定（snapshot / golden）。

#### RAG / 知识库
- 将“正确性”拆成：接口契约正确 + 业务规则正确 + 模型/提示词行为可控 + 观测性可追溯。
- 默认把 LLM 视为“不确定的外部依赖”，用 Mock/录制回放/固定种子/评测集来把测试变成确定性。
- 把可测性当作架构能力：强制结构化输出（JSON Schema）、明确错误码、全链路 trace_id。
- 重点测：检索召回（Recall）与排序（Rank）——为每条问题准备‘期望命中文档集合’，做离线评测回归。
- 把向量库当数据库测：索引构建一致性、增量写入正确性、冷热数据切换、延迟与容量压测。
- 端到端测试要覆盖：空知识、知识过期、同义词、长文本截断、引用来源（citation）准确性。

### 3) Golang Ginkgo 后端校验：最小可用模板

以下片段用于说明思路（按你们的框架/路由替换即可）：

```go
package api_test

import (
  "net/http"
  "github.com/onsi/ginkgo/v2"
  "github.com/onsi/gomega"
)

var _ = ginkgo.Describe("Tool API Contract", func() {
  ginkgo.It("should return stable JSON schema for success", func() {
    resp, err := http.Get("http://localhost:8080/api/tool/foo?x=1")
    gomega.Expect(err).ToNot(gomega.HaveOccurred())
    gomega.Expect(resp.StatusCode).To(gomega.Equal(http.StatusOK))
    // TODO: 读取 body 做 JSON Schema 校验 / 字段断言
  })
})
```

### 4) Playwright 端到端自动化：关键路径回放模板

```ts
import { test, expect } from '@playwright/test';

test('chat streaming should be stable', async ({ page }) => {
  await page.goto('https://your-console.example.com');
  // TODO: 登录

  await page.getByRole('textbox', { name: '输入' }).fill('解释一下这个项目的核心能力');
  await page.getByRole('button', { name: '发送' }).click();

  // 关键：对流式输出做“最终一致性”断言
  await expect(page.getByTestId('assistant-message').last()).toContainText('核心');
});
```

## 可落地的行动指南（如何在现有自动化框架中应用）

1. 在现有自动化仓库中新建 `ai_agent_quality/` 目录，沉淀：评测集、对话回放用例、golden snapshots。
2. 为后端（Golang）增加 Ginkgo 套件：
  - Contract tests（OpenAPI/JSON Schema）
  - 工具 API 幂等性 + 权限边界
  - 关键业务规则的 table-driven tests
3. 为前端/控制台增加 Playwright 套件：
  - 关键路径回放（含流式输出断言）
  - 断网/慢网/重试场景
  - 可访问性（a11y）与错误提示一致性
4. 把 LLM 依赖抽象为 Provider 接口：测试环境默认 Mock（录制回放），必要时才走真实模型。
5. 建立‘变更影响面’机制：prompt/模型/检索策略/工具列表任一变化，都要触发评测回归 + 差分报告。

---
### 附：生成数据说明
- 数据源：GitHub Trending +（优先）GitHub REST API；API 受限时自动降级为抓取 GitHub Repo HTML 页面
- 说明：AI 过滤与分类为规则驱动，可按团队需求持续迭代；如需更智能的总结，可在此报告基础上再做人工/LLM 精炼。
