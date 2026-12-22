# GitHub 今日 AI Trending 测开分析（2026-12-22）

## AI 架构与趋势

### 今日结构分布（粗分类）
- AI Agent / 编排框架: 5 个
- 训练 / 数据: 1 个

### 热门项目速览

#### 1. sickn33/agentic-awesome-skills
- 链接：https://github.com/sickn33/agentic-awesome-skills
- 归类：AI Agent / 编排框架
- Stars：53690
- 主要语言：Python
- Topics：agent-skills, agentic-skills, ai-agent-skills, ai-agents, ai-coding, ai-workflows, antigravity, antigravity-skills, claude-code, claude-code-skills, codex-cli, codex-skills
- 项目特色（基于 description/README 片段的轻量提炼）：
  - 3,899+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.
  - **Browse the catalog**（https://aaskills.tech/core/） by topic or explore the full index on GitHub.
  - **Install individual skills** with GitHub CLI and pin them to a release.
  - **Choose skills for a project**（https://aaskills.tech/docs/choosing-agent-skills/） or compare writing and marketing workflows（https://aaskills.tech/docs/marketing-skills/）.
  - **Run AAS Core locally**（https://aaskills.tech/aas-core/#connect） with Codex（https://aaskills.tech/docs/codex-cli-skills/） or Claude Code（https://aaskills.tech/docs/claude-code-skills/）.

#### 2. Leonxlnx/cinetic
- 链接：https://github.com/Leonxlnx/cinetic
- 归类：AI Agent / 编排框架
- Stars：9371
- 主要语言：TypeScript
- Topics：agent-skills, claude-code, claude-skills, launch-video, motion-design, remotion
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Cinematic launch films and motion design from code, directed by your coding agent.

#### 3. openhackai/OpenHack
- 链接：https://github.com/openhackai/OpenHack
- 归类：AI Agent / 编排框架
- Stars：4352
- 主要语言：TypeScript
- Topics：agents, ai, cybersecurity, hacking, llm, pentest, sast, security
- 项目特色（基于 description/README 片段的轻量提炼）：
  - The #1 Open Source Pentest Harness
  - **Source scans** map your codebase, assign focused source reviews, challenge each candidate finding, and judge the evidence. A confirmed finding comes with a proof of concept to run yourself.
  - **Pentests** test a running web app from the outside in a Docker sandbox, have each finding reproduced by a separate agent, and write and run a proof of concept. See Pentests and the benchmarks（https://openhack.com/benchmarks）.
  - **Connect a provider.** Use an existing Codex or Claude Code login, save an API key (OpenAI, Anthropic, Morph, or a hosted service such as OpenRouter, Together AI, Fireworks AI, Groq, DeepSeek, Mistral AI, xAI or Cerebras), or add another OpenAI-compatible endpoint.
  - **Choose a model.** Pick one the provider lists, or type a model ID.
  - **Choose a project.** Browse with the native folder chooser or enter a directory path. On systems without a native chooser, use the built-in folder browser. You can skip this and scan later.

#### 4. debpalash/VoiceStudio
- 链接：https://github.com/debpalash/VoiceStudio
- 归类：AI Agent / 编排框架
- Stars：133555
- 主要语言：Python
- Topics：ai, audiobook, cuda, dubbing, elevenlabs-alternative, huggingface, local-first, mlx, omnivoice-studio, speech-to-text, text-to-speech, transcription
- 项目特色（基于 description/README 片段的轻量提炼）：
  - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.

#### 5. fastrepl/anarlog
- 链接：https://github.com/fastrepl/anarlog
- 归类：训练 / 数据
- Stars：12760
- 主要语言：Rust
- Topics：ai-notetaker, byok, gpui, local-first, mcp, meeting-notes, notetaking, open-source, privacy, rust, sqlite, typescript
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.
  - **No bot joins your call.** anarlog captures audio directly on your device. Nothing appears in the participant list.
  - **Local when you choose it.** Built-in transcription models run on-device: live on supported Apple Silicon Macs, and Whisper in batches on Apple Silicon, Windows, and Linux. With a local model server such as Ollama or LM Studio, summaries and chat run on your computer too; if a signed-in chat uses web search, the search query goes to Anarlog's hosted service.
  - **Your data, in a format you can read.** Notes and transcripts live in local SQLite, recordings are local files, and you can export Markdown whenever you want.
  - **Bring your own AI.** Use your own API key with a supported provider, or any OpenAI-compatible local server.
  - **Cloud is optional.** Local recording and notes don't require an account. Hosted AI, encrypted CloudSync, and sharing are Anarlog Pro features, and Anarlog Cloud runs in the US. CloudSync is on by default for Pro and starts once encryption setup finishes; you can turn it off in **Settings → Sync**.

#### 6. HKUDS/Vibe-Trading
- 链接：https://github.com/HKUDS/Vibe-Trading
- 归类：AI Agent / 编排框架
- Stars：41908
- 主要语言：Python
- Topics：ai-agent, algorithmic-trading, backtesting, fintech, llm, mcp, multi-agent, python, quantitative-finance, trading
- 项目特色（基于 description/README 片段的轻量提炼）：
  - "Vibe-Trading: Your Personal Trading Agent"
  - **2026-12-22** 🧭 **Follow a backtest in chat and jump straight to the results.** Chat highlights each stage as the engine checks your configuration, runs the simulation and collects results. Stage labels are available in all 11 languages. When the answer has at least three headings, open the table of contents to jump straight to a section such as trading costs or drawdown.
  - **Research workspace.** New illustrations mark empty views in Reports, Compare, Portfolio and Scheduled Research. If you cancel while the model is starting, you can as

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
