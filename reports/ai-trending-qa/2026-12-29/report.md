# GitHub 今日 AI Trending 测开分析（2026-12-29）

## AI 架构与趋势

### 今日结构分布（粗分类）
- AI Agent / 编排框架: 6 个

### 热门项目速览

#### 1. 0x0funky/agent-sprite-forge
- 链接：https://github.com/0x0funky/agent-sprite-forge
- 归类：AI Agent / 编排框架
- Stars：11479
- 主要语言：Python
- Topics：agent-skills, antigravity, claude-code, codex, gemini, grok, grok-build, pixel-art, sprite-generator
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

#### 2. Thysrael/Horizon
- 链接：https://github.com/Thysrael/Horizon
- 归类：AI Agent / 编排框架
- Stars：23008
- 主要语言：Python
- Topics：aggregator, feishu-bot, llm, mcp, news, openclaw, personal-assistant, python, webhook
- 项目特色（基于 description/README 片段的轻量提炼）：
  - 📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达

#### 3. thisnick/agent-wechat
- 链接：https://github.com/thisnick/agent-wechat
- 归类：AI Agent / 编排框架
- Stars：4278
- 主要语言：Rust
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端
  - **No official app or RPA.** Talks to WeChat directly in Rust — no GUI clicking, accessibility scraping, VNC containers, or Windows DLL/memory hooks that break on client updates.
  - **Complete API and CLI access to your WeChat account.** Covers everyday WeChat features end to end: DMs, groups, original photos & video, voice notes, Channels, stickers, voice & video calls, Moments, Favorites, transfers, and contact privacy.
  - **Feature parity for automation.** Desktop app, `wx` CLI, HTTP/WebSocket API, and the OpenClaw plugin all share one backend — adding finer control for scripts and agents (JSON CLI, event streams, scoped API tokens, headless media calls, offline profile reads).
  - **Compatible with official Linux profiles.** Reads and writes supported WeChat for Linux profiles in place (while the official app is closed), or runs standalone.
  - **Embeddable in Rust, WebAssembly, and Node.js.** Need full low-level control? Use the pure-Rust, `wasm32`-compatible `wechat-protocol` crate directly in Node.js/WebAssembly or your own native app without running a daemon.

#### 4. BitterSecurity/Decepticon
- 链接：https://github.com/BitterSecurity/Decepticon
- 归类：AI Agent / 编排框架
- Stars：28782
- 主要语言：Python
- Topics：agent, ai, ai-penetration-testing, aof, autonomous-exploit-testing, cybersecurity, generative-ai, hacking, langchain, langgraph, llm, pentest
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Autonomous Hacking Agent for Red Team

#### 5. lusor-ai/lusor
- 链接：https://github.com/lusor-ai/lusor
- 归类：AI Agent / 编排框架
- Stars：2833
- 主要语言：TypeScript
- Topics：android, android-automation, blood, herdr-layout, herdr-mod, ios-automation, iphone, mobile-automation, phone-agent, phone-use
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Bring agents to mobile. Deploy real iPhones and Android devices in the cloud at scale.
  - **Local Android CLI.** Run `npx lusor-ai` over Wi-Fi (`adb connect` or Wireless Debugging), USB `adb`, or an Android Emulator with no Mac and no Lusor account.
  - **Local iPhone CLI.** Running `npx lusor-ai` locally on iPhone requires a Mac with Xcode to run the Lusor WebDriverAgent runner over an isolated tunnel (`--wda-url`), USB `iproxy`, or an iOS Simulator.
  - **Personal iPhone pairing on iOS 27.** The TestFlight beta app pairs an iPhone over Wi-Fi without a computer and requires a Lusor account. On iOS 17 to 26, pair through Lusor for Mac.
  - **Lusor Cloud Phones.** Hosted Cloud Android phones ($40/month per phone) need no local hardware and require a Lusor account and plan.
  - **Opt-in local recordings.** Local CLI runs record video only when you pass `--record` and save `recording.mp4` and `steps.json` on your machine.

#### 6. yushui2022/Moltskin-Browser
- 链接：https://github.com/yushui2022/Moltskin-Browser
- 归类：AI Agent / 编排框架
- Stars：1875
- 主要语言：Python
- Topics：ai-agent, anti-detect-browser, browser-automation, claude-code, fingerprint-browser, mcp, mcp-server, multi-profile
- 项目特色（基于 description/README 片段的轻量提炼）：
  - Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & local runtime for AI agents (Claude, GPT/Codex, Antigravity & MCP).
  - **C++ Kernel Fingerprint Isolation**: Built on Chromium `159.0.8154.113` with 10 orthogonal C++ patches (`41/41` native capability probes) — per-window OS/GPU/screen/font/Canvas/WebAudio profiles, coherent random hardware sampling without replacement, and WebRTC leak protection (while keeping the optional Personal Browser 100% native).
  - **Smart Proxy Pool, Pre-Proxy Chaining & Geo-Alignment**: Paste `SOCKS5` / `HTTP(S)` links, vendor `curl` commands, Clash/Mihomo `listeners:` YAML, or port ranges (`127.0.0.1:42001-42020`) directly; supports custom pre-proxy chaining (e.g. local Clash → residential IP without TUN/system proxy), dynamic IP rotation URLs, exit-IP duplicate warnings, and automatic timezone/language alignment.
  - **Zero-Extension Native Chrome Translate**: Built-in address-bar and right-click full-page translation (**Replace** or **Bilingual** view) with local SQLite caching, routed strictly through each window's bound proxy without altering `navigator.language` or `Accept-Language`.
  - **Batch Operations & 1-Click Migration**: Batch proxy/tag/startup/cache tools, extension auto-mount, local encrypted credential Vault with 2FA TOTP autofill, multi-window Synchronizer, Excel/CSV/AdsPower/BitBrowser import, and AdsPower / BitBrowser Local API compatibility bridges.
  - **Built-In & External AI Control**: Multi-provider API switcher (`Import API-Key`) and Side Agent with human-approval gates for sensitive actions, plus `moltskin-browser` CLI, `moltskin-mcp`, and 3-line Playwright / `browser-use` / Stagehand CDP integration.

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
