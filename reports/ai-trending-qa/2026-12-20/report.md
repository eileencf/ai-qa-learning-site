# GitHub 今日 AI Trending 测开分析（2026-12-20）

## AI 架构与趋势

### 今日结构分布（粗分类）
- AI Agent / 编排框架: 5 个
- 训练 / 数据: 1 个

### 热门项目速览

#### 1. Leonxlnx/cinetic
- 链接：https://github.com/Leonxlnx/cinetic
- 归类：AI Agent / 编排框架
- Stars：5522
- 主要语言：TypeScript
- Topics：agent-skills, claude-code, claude-skills, launch-video, motion-design, remotion
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Cinematic launch films and motion design from code, directed by your coding agent.

#### 2. sickn33/agentic-awesome-skills
- 链接：https://github.com/sickn33/agentic-awesome-skills
- 归类：AI Agent / 编排框架
- Stars：52249
- 主要语言：Python
- Topics：agent-skills, agentic-skills, ai-agent-skills, ai-agents, ai-coding, ai-workflows, antigravity, antigravity-skills, claude-code, claude-code-skills, codex-cli, codex-skills
- 项目特色（基于 description/README 片段的轻量提炼）：
  - 3,823+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.
  - **Browse the catalog**（https://aaskills.tech/core/） by topic or explore the full index on GitHub.
  - **Install individual skills** with GitHub CLI and pin them to a release.
  - **Run AAS Core locally** with Codex（https://aaskills.tech/docs/codex-cli-skills/） or Claude Code（https://aaskills.tech/docs/claude-code-skills/）.

#### 3. HiveForensics-AI/knolo-core
- 链接：https://github.com/HiveForensics-AI/knolo-core
- 归类：AI Agent / 编排框架
- Stars：512
- 主要语言：JavaScript
- Topics：agent-skills, ai-agents, deterministic-search, gemini-cli-extension, knolo, knowledge-bases, knowledge-sharing, llm, local-first-ai, mcp, mcp-server, model-context-protocol
- 项目特色（基于 description/README 片段的轻量提炼）：
  - The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.
  - **Portable knowledge** — package a knowledge base as a self-contained Knowledge Image rather than a proprietary database export.
  - **Verifiable state** — every V5 image has deterministic encodings, domain-separated SHA-256 roots, bounded sections, and a commit history.
  - **Traceable answers** — preserve source, chunk, claim, citation, and evidence identity through retrieval and agent execution.
  - **Reproducible behavior** — use deterministic query plans, receipts, migration records, and runtime diagnostics to make results inspectable.
  - **Composable infrastructure** — keep storage, verification, retrieval, policy, and agent execution separate so products can adopt only

#### 4. mattpocock/skills
- 链接：https://github.com/mattpocock/skills
- 归类：AI Agent / 编排框架
- Stars：353184
- 主要语言：Shell
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Skills for Real Engineers. Straight from my .agents directory.
  - Ask you which issue tracker you want to use (GitHub, GitLab, local files, or anything else you describe)
  - Ask you what labels you apply to tickets when you triage them (`/triage` uses labels)
  - Ask you where you want to save any docs we create
  - `/grill-me` - for non-code uses
  - `/grill-with-docs` - same as `/grill-me`, but adds more goodies (see below)

#### 5. commaai/openpilot
- 链接：https://github.com/commaai/openpilot
- 归类：AI Agent / 编排框架
- Stars：66251
- 主要语言：Python
- Topics：advanced-driver-assistance-systems, driver-assistance-systems, robotics
- 项目特色（基于 description/README 片段的轻量提炼）：
  - openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.
  - **Supported Device:** a comma four, available at comma.ai/shop/comma-four（https://comma.ai/shop/comma-four）.
  - **Software:** The setup procedure for the comma four allows users to enter a URL for custom software. Use the URL `openpilot.comma.ai` to install the release version.
  - **Supported Car:** Ensure that you have one of the 325+ supported cars.
  - **Car Harness:** You will also need a car harness（https://comma.ai/shop/car-harness） to connect your comma four to your car.
  - Join the community Discord（https://discord.comma.ai）

#### 6. fastrepl/anarlog
- 链接：https://github.com/fastrepl/anarlog
- 归类：训练 / 数据
- Stars：11177
- 主要语言：Rust
- Topics：ai-notetaker, byok, gpui, local-first, mcp, meeting-notes, notetaking, open-source, privacy, rust, sqlite, typescript
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.
  - **No bot joins your call.** anarlog captures audio directly on your device. Nothing appears in the participant list.
  - **Local when you choose it.** Built-in transcription models run on-device: live on supported Apple Silicon Macs, and Whisper in batches on Apple Silicon, Windows, and Linux. With a local model server such as Ollama or LM Studio, summaries and chat run on your computer too; if a signed-in chat uses web search, the search query goes to Anarlog's hosted service.
  - **Your data, in a format you can read.** Notes and transcripts live in local SQLite, recordings are local files, and you can export Markdown whenever you want.
  - **Bring your own AI.** Use your own API key with a supported provider, or any OpenAI-compatible local server.
  - **Cloud is optional.** Local recording and notes don't require an account. Hosted AI, encrypted CloudSync, and sharing are Anarlog Pro features, and Anarlog Cloud runs in the US. CloudSync is on by default for Pro and starts once encryption setup finishes; you can turn it off in **Settings → Sync**.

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

#### 训练 / 数据
- 将“正确性”拆成：接口契约正确 + 业务规则正确 + 模型/提示词行为可控 + 观测性可追溯。
- 默认把 LLM 视为“不确定的外部依赖”，用 Mock/录制回放/固定种子/评测集来把测试变成确定性。
- 把可测性当作架构能力：强制结构化输出（JSON Schema）、明确错误码、全链路 trace_id。
- 重点测：数据链路——数据漂移监控、标注一致性、训练配置可追溯（config-as-code）。
- 对训练脚本做“可复现实验”测试：固定随机种子/依赖版本后，关键指标应落在阈值区间。
- 引入数据质量门禁：空值、重复、分布异常、敏感信息扫描（如适用）。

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
