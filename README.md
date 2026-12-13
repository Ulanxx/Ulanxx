<p align="center">
  <sub>牧之</sub>
</p>

<h1 align="center">Ulanxx</h1>

<p align="center">
  <code>Agent Framework</code> · <code>Desktop Workbench</code> · <code>Relay</code> · <code>Sandbox</code> · <code>MCP</code> · <code>Knowledge Product</code>
</p>

<p align="center">
  <a href="https://zmzai.cloud">zmzai.cloud</a>
  ·
  <a href="https://lectern.zmzai.cloud">lectern.zmzai.cloud</a>
  ·
  <a href="https://github.com/zmzai-cloud">@zmzai-cloud</a>
  ·
  <a href="mailto:mifindxuan@gmail.com">mifindxuan@gmail.com</a>
</p>

---

<p align="center">
  <img src="./assets/zmzai-architecture.svg" alt="zmzai 系统架构图：同一套内核装配成云端 zmzai-agent 与桌面 Lectern 两个运行面，都经 Relay 推理；执行落在云端 Sandbox 或用户本机" />
</p>

> 知其末梢，智在云端。

## ZMZAI · 知末智云

我在做一套可独立部署的 AI 产品系统。在 [WorkOS](https://workos.zmzai.cloud) 里研究问题、执行任务，在 [ZMZAI Code](https://lectern.zmzai.cloud) 里修改和测试本地代码。Relay 负责模型调用，Sandbox 提供隔离执行环境，Memory 保存跨会话的项目记忆。

- **[Relay](https://github.com/zmzai-cloud/relay)** — 自托管 LLM API 中转站 · OpenAI 兼容 · 多渠道路由 · 按 token 计费（已开源）
- **[ZMZAI Code](https://github.com/zmzai-cloud/zmzai-code)** — 桌面 Agent 工作台 · 云端推理，本机执行
- **[@zmzai/agent-framework](https://www.npmjs.com/package/@zmzai/agent-framework)** — coding agent 内核 · sessions / permissions / tools / events

[查看 ZMZAI 的产品与仓库 →](https://github.com/zmzai-cloud)

## Ulanxx 生态

除了知末智云，我也在做策略研究、行情查询和工程写作。

| 项目 | 可以做什么 | 源码 |
| --- | --- | --- |
| [Arena](https://arena.zmzai.cloud) | 在相同的行情和交易条件下比较策略回测结果 | [zmzai-arena](https://github.com/Ulanxx/zmzai-arena) |
| [Data](https://data.zmzai.cloud) | 查询 A 股和加密货币的最新报价与历史行情 | [zmzai-data](https://github.com/Ulanxx/zmzai-data) |
| [Muzhi 牧之](https://muzhi.zmzai.cloud) | 阅读工程实践文章，跟着课程搭建 Agent | [muzhi](https://github.com/Ulanxx/muzhi) |

## 技术关注

```txt
AI Agent        Agent Framework  MCP
TypeScript      Node.js          Next.js / NestJS
Event Sourcing  SSE              Sandbox / RPA
Playwright      Browser Use      Developer Tools
Self-Hosting    Billing          Knowledge Product
```

---

<p align="center">
  <sub>zmzai.cloud · 知末智云 · 署名 牧之</sub>
</p>
