# GitHub 今日 AI Trending 测开分析（2026-12-12）

## AI 架构与趋势

### 今日结构分布（粗分类）
- AI Agent / 编排框架: 6 个

### 热门项目速览

#### 1. mksglu/context-mode
- 链接：https://github.com/mksglu/context-mode
- 归类：AI Agent / 编排框架
- Stars：37501
- 主要语言：JavaScript
- Topics：antigravity, claude, claude-code, claude-code-hooks, claude-code-plugins, claude-code-skill, codex, codex-cli, context-mode, copilot, cursor-plugin, kiro
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.
  - **The plugin is free forever.** Use it at home and at work, free of charge, under a source-available license.
  - **Runs on your machine.** The hooks, the sandbox and search run as local processes next to your agent.
  - **The plugin keeps your data on your machine.** Every index lives in `~/.context-mode`: one `context.db` per project.
  - **Zero telemetry.** The plugin keeps all usage data on your machine. Security and privacy lists each network call it makes.
  - **Works offline after install.** Sandbox runs, file indexing and search use local SQLite and your own runtimes.

#### 2. zed-industries/gpui
- 链接：https://github.com/zed-industries/gpui
- 归类：AI Agent / 编排框架
- Stars：5755
- 主要语言：Rust
- Topics：cross-platform, desktop, framework, gpu, gpu-acceleration, gpui, gui, mobile, rust, web
- 项目特色（基于 description/README 片段的轻量提炼）：
  - A GPU-accelerated, open-source UI framework for Rust that combines immediate and retained modes. 🚀
  - **Fast:** Draws directly on each platform's graphics API (`Metal`, `DirectX 11`, `wgpu`, WebAssembly) at 120fps.
  - **Familiar layout & styling:** Flexbox layout alongside spacing, colors, borders, and hover states written as Rust method calls that read like Tailwind classes.
  - **Declarative views, explicit state:** Views build element trees from state like React, without a Virtual DOM or hooks: update a plain Rust struct, call `cx.notify()`, and GPUI draws the next frame.
  - **Proven in production:** Powers Zed（https://zed.dev） and Delta（https://delta.dev） every millisecond across desktop and the web.
  - **Get Started Guide（https://gpui.rs/get-started）:** Set up your platform toolchain and open your first interactive window.

#### 3. langbot-app/LangBot
- 链接：https://github.com/langbot-app/LangBot
- 归类：AI Agent / 编排框架
- Stars：23620
- 主要语言：Python
- Topics：agent, coze, deepseek, dify, dingtalk, discord, feishu, kook, langbot, lark, line, llm
- 项目特色（基于 description/README 片段的轻量提炼）：
  - AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica
  - **Look after your community**: Answer questions, join discussions and help keep order in Discord, Telegram or QQ groups. When new members ask where to begin, the bot replies using your community docs. See deploy a multi-platform AI bot in 5 minutes（https://langbot.app/en/blog/deploy-ai-bot-in-5-minutes/） and connect DeepSeek to WeChat, Discord, and Telegram（https://langbot.app/en/blog/connect-deepseek-to-wechat/）.
  - **Help your team**: Connect to Slack, Lark, DingTalk or WeCom so teammates can search internal docs, summarize discussions or handle routine requests inside chat. Already built an agent in Dify? Connect it straight to your channels by following run a Dify Agent in Discord, Telegram, and Slack（https://langbot.app/en/blog/dify-agent-discord-telegram-slack/）.
  - **Automate routine tasks**: Run scheduled reminders, event sign-ups and alert forwarding as workflows triggered by time or platform events. You can connect existing n8n flows or build steps on LangBot's visual canvas; see build an n8n-powered chatbot（https://langbot.app/en/blog/n8n-multi-platform-ai-chatbot/）.
  - **Answer customer questions**: Put your product guides, FAQs and pricing into a knowledge base so the bot answers common questions in WeCom customer service or a WeChat Official Account.
  - **KOOK**

#### 4. BaaRai/ARTEX
- 链接：https://github.com/BaaRai/ARTEX
- 归类：AI Agent / 编排框架
- Stars：38676
- 主要语言：Go
- Topics：ai, ai-agents, artex, autonomous-agents, bug-bounty, docker, golang, linux, llm, mcp, nextjs, penetration-testing
- 项目特色（基于 description/README 片段的轻量提炼）：
  - ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.
  - **It explores, it doesn't chat.** Goal decomposition, intent dispatch, worker execution and
  - **Two graphs, one audit trail.** The shared asset graph says *what exists*; the per-task
  - **Findings with evidence.** A recording MITM proxy and a browser extension capture real traffic;
  - **Autonomy with brakes.** Human-in-the-loop approvals, argv-prefix rules, scope/deny gates,
  - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,

#### 5. cloudflare/security-audit-skill
- 链接：https://github.com/cloudflare/security-audit-skill
- 归类：AI Agent / 编排框架
- Stars：85929
- 主要语言：JavaScript
- 项目特色（基于 description/README 片段的轻量提炼）：
  - A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings
  - A full audit of a medium repository takes about 1-2.5 hours and $17-51 at effort `medium`; a small one 20-40 minutes.
  - Findings are strong leads from reading the code, not proof: the default audit runs no code. Confirm them before you act.
  - Two runs find different defects. For important code, let the agent run it twice; it merges both runs into one report.

#### 6. koala73/worldmonitor
- 链接：https://github.com/koala73/worldmonitor
- 归类：AI Agent / 编排框架
- Stars：93276
- 主要语言：TypeScript
- Topics：agent, ai, dashboard, gemini-cli-extension, geopolitics, mcp, mcp-server, monitoring, news, opensource, osint, palantir
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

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
