# GitHub 今日 AI Trending 测开分析（2026-12-07）

## AI 架构与趋势

### 今日结构分布（粗分类）
- AI Agent / 编排框架: 5 个
- RAG / 知识库: 1 个

### 热门项目速览

#### 1. Niko1221/Strata
- 链接：https://github.com/Niko1221/Strata
- 归类：AI Agent / 编排框架
- Stars：54936
- 主要语言：C++
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

#### 2. jundot/omlx
- 链接：https://github.com/jundot/omlx
- 归类：AI Agent / 编排框架
- Stars：24849
- 主要语言：Python
- Topics：apple-silicon, inference-server, llm, macos, mlx, openai-api
- 项目特色（基于 description/README 片段的轻量提炼）：
  - LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar

#### 3. jesdga95/basalt
- 链接：https://github.com/jesdga95/basalt
- 归类：RAG / 知识库
- Stars：3623
- 主要语言：C++
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Local inference engine optimized for NVIDIA Blackwell
  - Linux x86-64 with AVX2, or Windows 10 1903+ x64, with an NVIDIA Blackwell GPU (compute capability 12.0) (platforms).
  - Or a DGX Spark or another GB10 machine: Linux Arm64 with its integrated Blackwell GPU (12.1) (Arm64).
  - Or an RTX Spark laptop: Windows on Arm with the N1X's integrated Blackwell GPU (12.1), built from source (Arm64).
  - CUDA 13.
  - CMake 3.24+ and Ninja, GCC 13+ (Linux), Python 3.12+, and enough system RAM for the experts that do not fit in VRAM.

#### 4. Infisical/infisical
- 链接：https://github.com/Infisical/infisical
- 归类：AI Agent / 编排框架
- Stars：32748
- 主要语言：TypeScript
- Topics：acme, agents, ai-agents, certificate-management, devsecops, environment-variables, kubernetes, open-source, pam, pki, postgres, private-ca
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.
  - **Dashboard（https://infisical.com/docs/documentation/platform/project）**: Manage secrets across projects and environments (e.g. development, production, etc.) through a user-friendly interface.
  - **Secret Syncs（https://infisical.com/docs/integrations/secret-syncs/overview）**: Sync secrets to platforms like GitHub（https://infisical.com/docs/integrations/secret-syncs/github）, Vercel（https://infisical.com/docs/integrations/secret-syncs/vercel）, AWS（https://infisical.com/docs/integrations/secret-syncs/aws-secrets-manager）, and use tools like Terraform（https://infisical.com/docs/integrations/frameworks/terraform）, Ansible（https://infisical.com/docs/integrations/platforms/ansible）, and more.
  - **Secret versioning（https://infisical.com/docs/documentation/platform/secret-versioning）** and **Point-in-Time Recovery（https://infisical.com/docs/documentation/platform/pit-recovery）**: Keep track of every secret and project state; roll back when needed.
  - **Secret Rotation（https://infisical.com/docs/documentation/platform/secret-rotation/overview）**: Rotate secrets at regular intervals for services like PostgreSQL（https://infisical.com/docs/documentation/platform/secret-rotation/postgres-credentials）, MySQL（https://infisical.com/docs/documentation/platform/secret-rotation/mysql-credentials）, AWS IAM（https://infisical.com/docs/documentation/platform/secret-rotation/aws-iam-user-secret）, and more.
  - **Dynamic Secrets（https://infisical.com/docs/documentation/platform/dynamic-secrets/overview）**: Generate ephemeral secrets on-demand for services like PostgreSQL（https://infisical.com/docs/documentation/platform/dynamic-secrets/postgresql）, MySQL（https://infisical.com/docs/documentation/platform/dynamic-secrets/mysql）, RabbitMQ（https://infisical.com/docs/documentation/platform/dynamic-secrets/rabbit-mq）, and more.

#### 5. ChromeDevTools/chrome-devtools-mcp
- 链接：https://github.com/ChromeDevTools/chrome-devtools-mcp
- 归类：AI Agent / 编排框架
- Stars：61491
- 主要语言：TypeScript
- Topics：browser, chrome, chrome-devtools, debugging, devtools, mcp, mcp-server, puppeteer
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Chrome DevTools for coding agents
  - **Get performance insights**: Uses [Chrome
  - **Advanced browser debugging**: Analyze network requests, take screenshots and
  - **Reliable automation**. Uses
  - Node.js（https://nodejs.org/） LTS（https://github.com/nodejs/Release#release-schedule） version.
  - Chrome（https://www.google.com/chrome/） current stable version or newer.

#### 6. RinDig/icm-architect
- 链接：https://github.com/RinDig/icm-architect
- 归类：AI Agent / 编排框架
- Stars：7686
- 主要语言：Python
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one
  - Paper: Interpretable Context Methodology: Folder Structure as Agent Architecture（https://arxiv.org/abs/2603.16021） (Van Clief & McDermott)
  - Community: Clief Notes（https://www.skool.com/cliefnotes）
  - **Build**: extracts the structure already present in how you describe your work (the stages, the checks, what's stable vs. per-run), picks a form, and scaffolds the smallest workspace that carries it.
  - **Restructure**: audits an existing folder, classifies every file (catalog / contract / factory / product / dead), finds what points at each one, proposes a migration map for approval, then migrates and validates.
  - `SKILL.md`: the method. Load it first; it routes to the rest.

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
