# GitHub 今日 AI Trending 测开分析（2026-12-05）

## AI 架构与趋势

### 今日结构分布（粗分类）
- AI Agent / 编排框架: 5 个
- 应用层 / UI: 1 个

### 热门项目速览

#### 1. mattpocock/skills
- 链接：https://github.com/mattpocock/skills
- 归类：AI Agent / 编排框架
- Stars：339807
- 主要语言：Shell
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Skills for Real Engineers. Straight from my .agents directory.
  - Ask you which issue tracker you want to use (GitHub, GitLab, local files, or anything else you describe)
  - Ask you what labels you apply to tickets when you triage them (`/triage` uses labels)
  - Ask you where you want to save any docs we create
  - `/grill-me` - for non-code uses
  - `/grill-with-docs` - same as `/grill-me`, but adds more goodies (see below)

#### 2. thesysdev/openui
- 链接：https://github.com/thesysdev/openui
- 归类：AI Agent / 编排框架
- Stars：17460
- 主要语言：TypeScript
- Topics：ag-ui, agent, agents, ai, generative-ui, javascript, langchain, llm, mastra, react
- 项目特色（基于 description/README 片段的轻量提炼）：
  - The Open Standard for Generative UI
  - **OpenUI Lang** - A compact language for structured UI generation designed for streaming output.
  - **Built-in component libraries** - Charts, forms, tables, layouts, and more, ready to use or extend.
  - **Prompt generation from your component library** - Generate model instructions directly from the components you allow.
  - **Streaming renderer** - Parse and render model output progressively in React, Vue, Svelte, or Angular as tokens arrive.
  - **Chat and app surfaces** - Use the same foundation for assistants, copilots, and broader interactive product flows.

#### 3. ravindu644/Droidspaces-OSS
- 链接：https://github.com/ravindu644/Droidspaces-OSS
- 归类：应用层 / UI
- Stars：3197
- 主要语言：Kotlin
- Topics：android, containerization, docker, droidspaces, kernelsu, lxc, namespaces, rooting
- 项目特色（基于 description/README 片段的轻量提炼）：
  - A lightweight, LXC-like container runtime for Android and Linux. Run full Linux distributions natively with zero performance penalty
  - **A real Linux system, not a chroot, not PRoot, not a virtual machine.** Ubuntu, Debian, Fedora, Arch, Alpine, NixOS, OpenWrt and more boot with their own init as PID 1. Services, timers, `reboot` from inside the container, all of it works.
  - **Networking that works out of the box.** NAT mode gives every container its own address and internet, with no setup. Gateway mode routes containers through a router container such as OpenWrt, and macvlan puts one straight on your wired LAN.
  - **A desktop on your phone.** Anland or Termux:X11 for the display, VirGL or Qualcomm's Turnip for the GPU, and PulseAudio for sound. The display, VirGL and sound servers start with the container.
  - **Containers inside containers.** Docker and Podman run inside a container, and **Allow Sandboxing** lets rootless Docker and Podman, Flatpak and bwrap build their own sandboxes too.
  - **Hardware when you want it.** One toggle gives a container the real `/dev`: GPU, USB and block devices. The same binary runs on Linux for x86_64, aarch64, armhf, x86 and riscv64.

#### 4. BitterSecurity/Decepticon
- 链接：https://github.com/BitterSecurity/Decepticon
- 归类：AI Agent / 编排框架
- Stars：7328
- 主要语言：Python
- Topics：agent, ai, ai-penetration-testing, autonomous-exploit-testing, cybersecurity, generative-ai, hacking, langchain, langgraph, llm, pentest, pentesting
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Autonomous Hacking Agent for Red Team

#### 5. Infisical/infisical
- 链接：https://github.com/Infisical/infisical
- 归类：AI Agent / 编排框架
- Stars：31502
- 主要语言：TypeScript
- Topics：acme, agents, ai-agents, certificate-management, devsecops, environment-variables, kubernetes, open-source, pam, pki, postgres, private-ca
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.
  - **Dashboard（https://infisical.com/docs/documentation/platform/project）**: Manage secrets across projects and environments (e.g. development, production, etc.) through a user-friendly interface.
  - **Secret Syncs（https://infisical.com/docs/integrations/secret-syncs/overview）**: Sync secrets to platforms like GitHub（https://infisical.com/docs/integrations/secret-syncs/github）, Vercel（https://infisical.com/docs/integrations/secret-syncs/vercel）, AWS（https://infisical.com/docs/integrations/secret-syncs/aws-secrets-manager）, and use tools like Terraform（https://infisical.com/docs/integrations/frameworks/terraform）, Ansible（https://infisical.com/docs/integrations/platforms/ansible）, and more.
  - **Secret versioning（https://infisical.com/docs/documentation/platform/secret-versioning）** and **Point-in-Time Recovery（https://infisical.com/docs/documentation/platform/pit-recovery）**: Keep track of every secret and project state; roll back when needed.
  - **Secret Rotation（https://infisical.com/docs/documentation/platform/secret-rotation/overview）**: Rotate secrets at regular intervals for services like PostgreSQL（https://infisical.com/docs/documentation/platform/secret-rotation/postgres-credentials）, MySQL（https://infisical.com/docs/documentation/platform/secret-rotation/mysql-credentials）, AWS IAM（https://infisical.com/docs/documentation/platform/secret-rotation/aws-iam-user-secret）, and more.
  - **Dynamic Secrets（https://infisical.com/docs/documentation/platform/dynamic-secrets/overview）**: Generate ephemeral secrets on-demand for services like PostgreSQL（https://infisical.com/docs/documentation/platform/dynamic-secrets/postgresql）, MySQL（https://infisical.com/docs/documentation/platform/dynamic-secrets/mysql）, RabbitMQ（https://infisical.com/docs/documentation/platform/dynamic-secrets/rabbit-mq）, and more.

#### 6. ChromeDevTools/chrome-devtools-mcp
- 链接：https://github.com/ChromeDevTools/chrome-devtools-mcp
- 归类：AI Agent / 编排框架
- Stars：60707
- 主要语言：TypeScript
- Topics：browser, chrome, chrome-devtools, debugging, devtools, mcp, mcp-server, puppeteer
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Chrome DevTools for coding agents
  - **Get performance insights**: Uses [Chrome
  - **Advanced browser debugging**: Analyze network requests, take screenshots and
  - **Reliable automation**. Uses
  - Node.js（https://nodejs.org/） LTS（https://github.com/nodejs/Release#release-schedule） version.
  - Chrome（https://www.google.com/chrome/） current stable version or newer.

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

#### 应用层 / UI
- 将“正确性”拆成：接口契约正确 + 业务规则正确 + 模型/提示词行为可控 + 观测性可追溯。
- 默认把 LLM 视为“不确定的外部依赖”，用 Mock/录制回放/固定种子/评测集来把测试变成确定性。
- 把可测性当作架构能力：强制结构化输出（JSON Schema）、明确错误码、全链路 trace_id。
- 重点测：用户路径与可用性——长对话、断网重连、输入法、文件上传、复制代码块等高频操作。
- 用 Playwright 建立‘关键路径回放’：登录→创建会话→提问→流式输出→引用/工具调用结果展示。
- 把前端埋点当作测试断言的一部分：关键交互必须产生日志/事件，方便线上回溯。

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
