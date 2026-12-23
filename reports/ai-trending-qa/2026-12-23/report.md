# GitHub 今日 AI Trending 测开分析（2026-12-23）

## AI 架构与趋势

### 今日结构分布（粗分类）
- AI Agent / 编排框架: 5 个
- RAG / 知识库: 1 个

### 热门项目速览

#### 1. NVIDIA/NOCA
- 链接：https://github.com/NVIDIA/NOCA
- 归类：AI Agent / 编排框架
- Stars：9382
- 主要语言：Python
- 项目特色（基于 description/README 片段的轻量提炼）：
  - NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for desktop, browser, and terminal workflows on isolated target machines.
  - **Security controls:** study how sandbox policies, credential separation and tool approvals constrain agent access and actions.
  - **Planning and execution:** investigate how agents turn natural-language goals into actions across graphical applications, browsers and shells.
  - **Model configurations:** compare models used for planning, execution and assessment.
  - **Task analysis:** inspect recorded actions, intermediate state and outcomes to study agent behavior and failure cases.
  - You or your automation run CLI commands. The CLI provisions a target VM (Multipass, or your own machine over SSH) and starts the computer, browser and terminal services on it.

#### 2. deepseek-ai/3FS
- 链接：https://github.com/deepseek-ai/3FS
- 归类：RAG / 知识库
- Stars：12253
- 主要语言：C++
- Topics：ai-infra, distributed-file-system, erasure-coding, kvcache, rdma
- 项目特色（基于 description/README 片段的轻量提炼）：
  - A high-performance distributed file system designed to address the challenges of AI training and inference workloads.
  - Performance and Usability
  - **Disaggregated Architecture**: Combines the throughput of thousands of SSDs and the network bandwidth of hundreds of storage nodes, enabling applications to access storage resources in a locality-oblivious manner.
  - **Strong Consistency**: Implements Chain Replication with Apportioned Queries (CRAQ) for strong consistency, making application code simple and easy to reason about.
  - **File Interfaces**: Develops stateless metadata services backed by a transactional key-value store (e.g., FoundationDB). The file interface is well known and used everywhere. There is no need to learn a new storage API.
  - **High-Performance I/O Interfaces**: Provides FUSE and USRBIO (user-space ring-based I/O) interfaces, as well as native filesystem and blob clients for applications that need direct access without a FUSE mount.

#### 3. google/skills
- 链接：https://github.com/google/skills
- 归类：AI Agent / 编排框架
- Stars：26819
- 主要语言：Python
- Topics：google, googlecloud, skills
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Agent Skills for Google products and technologies
  - **Getting started with Google Cloud**
  - **Authenticating and Authorizing to Google Cloud (IAM)**
  - **Google Cloud Recipe: Foundation Builder**
  - **Onboarding to Google Cloud**
  - **Multi-product solution skills**

#### 4. sickn33/agentic-awesome-skills
- 链接：https://github.com/sickn33/agentic-awesome-skills
- 归类：AI Agent / 编排框架
- Stars：54318
- 主要语言：Python
- Topics：agent-skills, agentic-skills, ai-agent-skills, ai-agents, ai-coding, ai-workflows, antigravity, antigravity-skills, claude-code, claude-code-skills, codex-cli, codex-skills
- 项目特色（基于 description/README 片段的轻量提炼）：
  - 3,913+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.
  - **Browse the catalog**（https://aaskills.tech/core/） by topic or explore the full index on GitHub.
  - **Install individual skills** with GitHub CLI and pin them to a release.
  - **Choose skills for a project**（https://aaskills.tech/docs/choosing-agent-skills/） or compare writing and marketing workflows（https://aaskills.tech/docs/marketing-skills/）.
  - **Connect a remote MCP client**（https://aaskills.tech/aas-core/#remote） in Cursor, VS Code, Claude Code or Codex for read-only access to the full catalog. Official MCP Registry – AAS Core（https://registry.modelcontextprotocol.io/?q=io.github.sickn33%2Faas-core）
  - **Run AAS Core locally**（https://aaskills.tech/aas-core/#connect） with Codex（https://aaskills.tech/docs/codex-cli-skills/） or Claude Code（https://aaskills.tech/docs/claude-code-skills/）.

#### 5. HKUDS/Vibe-Trading
- 链接：https://github.com/HKUDS/Vibe-Trading
- 归类：AI Agent / 编排框架
- Stars：42612
- 主要语言：Python
- Topics：ai-agent, algorithmic-trading, backtesting, fintech, llm, mcp, multi-agent, python, quantitative-finance, trading
- 项目特色（基于 description/README 片段的轻量提炼）：
  - "Vibe-Trading: Your Personal Trading Agent"
  - **2026-12-23** 🔎 **Find a previous answer even if you forgot the chat title.** Search message text from the sidebar or press Ctrl+K (⌘K on Mac). In a long chat, open **Jump to a question** beside the model picker, type a keyword and press Enter to go to the most recent matching question.
  - **Daily prices in chat.** When a lookup returns a complete, verified daily series, the chart shows the source, dates and first and last closing prices. It leaves out warm-up data and prices after the requested end date.
  - **Backtests and reports.** Fol

#### 6. NVIDIA/garak
- 链接：https://github.com/NVIDIA/garak
- 归类：AI Agent / 编排框架
- Stars：12630
- 主要语言：Python
- Topics：ai, llm-evaluation, llm-security, security-scanners, vulnerability-assessment
- 项目特色（基于 description/README 片段的轻量提炼）：
  - the LLM vulnerability scanner
  - generators（https://reference.garak.ai/en/latest/index_generators.html） connect `garak` to the system you're testing
  - probes（https://reference.garak.ai/en/latest/index_probes.html） send prompts designed to make it fail
  - detectors（https://reference.garak.ai/en/latest/index_detectors.html） check each response for the failure a probe is looking for
  - buffs（https://reference.garak.ai/en/latest/index_buffs.html） change prompts before they're sent, for example by encoding, paraphrasing or translating them
  - harnesses（https://reference.garak.ai/en/latest/index_harnesses.html） run probes and detectors together, and evaluators（https://reference.garak.ai/en/latest/index_evaluators.html） score the results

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
