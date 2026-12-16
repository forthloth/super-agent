# DeepSeek dsh-superagent：一手资料与实现核查

核查日期：2026-12-07（Asia/Shanghai）

## 1. 资料范围与来源等级

### 一手来源

1. 官方仓库：<https://github.com/deepseek-ai/dsh-superagent-prototype>
2. 官方设计长文：《Exploring Super-agent Design: Towards a More Autonomous Agent System》，中文原题《Super-agent 设计探索：迈向更自主的 Agent 系统》。中文版标注 2026-10-31，英文 X Article 标注 2026-11-01：<https://x.com/DeepSeekHarness/status/2116857257245987236>
3. 仓库内文档：`README.md`、`SETUP.md`、`docs/000-philosophy.md` 至 `docs/008-cookbook.md`
4. DeepSeek Harness 主仓库与开发者预览声明：<https://github.com/deepseek-ai/deepseek-harness>
5. Cordis 基础论文：Shi, Zhang, Cui, *A Programming Paradigm for Spatiotemporal Composability*, arXiv:2608.25512, 2026-08-26：<https://arxiv.org/abs/2608.25512>

来源等级说明：

- Super-agent 文本是团队署名的架构设计长文，不是同行评审论文；未找到该标题对应的 arXiv 论文。
- 官方仓库明确引用该文，因此可把文章视为项目的一手设计说明。但 DeepSeek 官方网页是否直接链接 `@DeepSeekHarness` X 账号，第三方核查表示未能确认；更稳妥的表述是“DeepSeek Harness 团队署名、官方仓库引用的设计文章”。
- 仓库 README 明确声明：公开代码经过改写，不等于内部版本，也不等于文章描述的完整实现；部分文章设计是未来方向。

### 本地快照身份

- 上游仓库：`deepseek-ai/dsh-superagent-prototype`
- 上游 commit：`8c32a9dc5d72c033816c6a8110b37f40cf94fba4`
- commit 时间：2026-10-31T12:06:31Z
- commit 信息：`feat: add the dsh-superagent research prototype`
- 下载的 `main` 源码归档：`/Users/linmingda/workspace/research/superagent/source.tar.gz`
- 归档 SHA-256：`e7eb6489db138581a8eba9587ff13eaab6a73f84461a2b2041b825295971a830`
- GitHub API 核查（2026-12-07）：25,239 stars、3,200 forks、199 subscribers；`has_issues=false`、`has_discussions=false`。因此 `open_issues_count=0` 不能解释为“没有问题”。

## 2. 项目定位

仓库自己的定义是：一个面向单个 GitHub 仓库的主动式编程 Agent，以 DeepSeek Harness bundle 形式运行；监听 GitHub，可选监听飞书；获准的请求被转成 Ticket，每个 Ticket 使用独立 Session 和目录执行，结果回到原会话，通常表现为 PR。

README 的关键限定：

- “Research prototype for reference only, not an official DeepSeek product.”
- “Treat it as research code, not production-ready software.”
- 代码大量由 coding agent 参与编写，工程风格可能不一致，仍可能有 bug。

因此，社区讨论中把它称为“DeepSeek 开源的 Super-agent 项目”可以，但不应表述为“DeepSeek 已正式发布的成熟产品”。

## 3. 设计长文的核心架构

### 3.1 四个目标特性

文章认为单任务 Agent 的能力瓶颈正在减弱，多任务瓶颈转向人的注意力。作者称根据其经验，一个人通常只能同时跟进 3–5 个活跃 Session。Super-agent 被定义为具有：

- Continuous：跨 IM、GitHub 等入口保持同一 Agent 的连续性。
- Productive：可并行处理多个复杂任务，不必等待上一任务结束。
- Proactive：持续观察环境事件，值得处理时行动，否则安静。
- Persistent：长期在线，遇异常可恢复。

### 3.2 五个模块

1. 两级 Router/Worker：长生命周期 Router 维护全局上下文、协调和记忆；Worker 上下文隔离、专用于单任务。
2. 事件驱动 Trigger：程序化快路径过滤 + LLM 慢路径语义判断；Thread 订阅直通后续事件；Inline & Spill、Chain of Recall 组织上下文；推测执行提前行动。
3. 全双工多通道：异步 ReAct，耗时工具调用不阻塞前台对话；按渠道定制交互。
4. 算力、状态、执行环境分离：Agent Loop 在无状态弹性容器中运行，Session 状态持久化，执行环境独立。
5. 外部 Watchdog：独立控制回路，既监控进程存活，也判断 Worker 是否取得实质进展，并修复异常。

### 3.3 文章自己列出的开放问题

- 两级架构如何 scale，Router 何时分片、Worker 何时点对点协作。
- 当底层 Session 不再对应界面会话时，任务管理和人机交互应如何设计。
- 组织扩大后如何定义上下文边界，以及跨权限边界的 A2A 协作。
- 云端 Agent Loop、端点凭证、不可信事件带来的安全与隐私风险。
- 运行数月后，长期记忆会成为主要瓶颈。

## 4. 官方初步实验：数字、口径与局限

### 4.1 端到端消融实验

设置（文章第 7.1 节）：

- 四个设计同时运行，输入为群聊与 GitHub CI 消息流。
- 每次运行约 300 条消息，其中约 20 条是工作请求；其余是闲聊、追问、取消、CI 消息。
- “编码工作”由一个只消耗时间的工具模拟。因此实验测的是调度与协调，不是真实编码质量。
- 每个设计各运行 5 次。
- 对照只有“单 Session + Subagent 工具”的两种提示词，不是 Claude Code、Codex 或其他生产级 Agent。

| 设计 | 完成时间 p50 / p95（分钟） | 每轮缓存读取 token（全部 Session） |
| --- | ---: | ---: |
| Super-agent | 12.4 / 15.7 | 23.2M |
| Super-agent，无 Pass-through | 12.6 / 15.5 | 31.8M |
| 单 Session + Subagent，中性提示 | 20.4 / 29.5 | 6.1M |
| 单 Session + Subagent，委派优先提示 | 13.8 / 29.0 | 10.8M |

作者解释：

- 中性提示下，5 次运行中模型一次都没有调用 Subagent，全部在主 Session 执行，新消息不断打断。
- 委派优先提示下，5 次中 4 次委派；剩下一次模型判断工作“很小”而自己执行，形成长尾。
- 两级架构把“是否委派”从模型临场判断变成系统约束。
- 去掉 Pass-through 后，完成时间相近，但 Router 决策量约增加 30%，缓存读取 token 从 23.2M 增至 31.8M（约 +37%）。

批判性阅读：

- 这是合成负载、模拟编码工具、n=5 的初步实验；作者自己也说“结果仅供参考”。
- 公开第 7 节没有写明所用模型型号、采样参数、硬件、完整提示词与误差区间，复现信息不足。
- n=5 时报告 p95，不能视为稳定的尾延迟分位数。
- 没有衡量真实代码正确性、PR 接受率、人工审阅时间或实际注意力节省。
- 缓存读取 token 不等于总成本；Super-agent 比单 Session 使用更多缓存 token，是用 token 换调度稳定性。

### 4.2 Router 批处理压力测试

- Router 使用真实模型，Worker 使用模拟模型。
- 需要决策的 Trigger 到达率从约 1/min 提升到约 40/min。
- 平均批大小 1.0 → 2.8。
- 每请求时间 2.5s → 3.9s。
- 每决策摊销推理时间 6.4s → 1.6s。

该结果支持“突发事件批处理可提升 Router 有效吞吐”，但仍是 Router 单层实验，不能证明完整系统在真实编码、长期记忆、权限隔离或故障恢复下的表现。

## 5. 开源原型实际实现了什么

### 5.1 已落地的主干

| 文章概念 | 当前原型实现 | 证据 |
| --- | --- | --- |
| Router / Worker | Main Session 负责评估、路由、回复；每个 Ticket 一个 Executor Session 和目录 | `docs/001-domain.md`、`docs/003-execution.md`、`src/executor/dsh.ts` |
| 事件驱动 | Source → Trigger → Thread → Eval → Decision → Ticket → Assignment | `docs/001-domain.md`、`src/core/engine.ts` |
| 程序化 + 语义过滤 | Gate 检查来源、白名单、admission table；主 Session 做语义 assessment | `docs/002-authorization.md`、`src/policy.ts` |
| 订阅 / Pass-through | Ticket 订阅 Thread；后续事件直接扇出给 Worker，超出范围可 handback | `docs/001-domain.md`、`docs/002-authorization.md` |
| 全双工 | 前台 Shell 命令 5 秒后转后台 job；新输入在下一步注入 | `docs/003-execution.md`、`docs/004-prompts.md` |
| 多通道 | GitHub 为必选，飞书为可选 | `README.md`、`docs/006-deployment.md` |
| 持久化与恢复 | SQLite、目录锁、持久化 effects/outbox、重试、重启恢复 | `docs/003-execution.md`、`docs/007-architecture.md` |
| 权限策略 | 显式请求、白名单、inferred candidate；默认 `observe`，确认后才切 `auto` | `docs/002-authorization.md` |

### 5.2 与文章不等价的部分

- 当前原型是本地 DSH profile + tmux 服务 + 本地 SQLite/工作目录，不是文章描述的弹性云端无状态 Agent Loop。
- 文章强调独立 Watchdog Agent Session；仓库未发现等价实现，反而提供 `scripts/dsh-superagent status` 和“在操作者自己的 DSH profile 中创建每小时检查”的方案。
- 文章完整 Chain of Recall、跨隔离权限边界 A2A、Router 分片等，不能仅凭当前仓库认为已经实现。
- 代码中有上下文截断、resource pointer、搜索和 Source context reader，但这不等于文章完整引用图回忆机制。
- 一次安装面向一个 GitHub 仓库；不支持 GitHub Enterprise Server。

### 5.3 安全与部署事实

- Worker 以操作者的 OS 用户运行，权限为 `danger-full-access`。
- CLI wrapper、PATH 和 git 配置只是默认防护，不是安全边界；Worker 仍可通过绝对路径执行程序、读取操作者 home。
- 官方文档明确建议：需要隔离时，用只含 Agent 凭证的专用 OS 账户。
- 安装依赖 Node.js 22.19+ 或 24+、pnpm、git、tmux、Python、GitHub CLI、DSH；飞书还需要 `lark-cli`。
- 需要独立 Agent GitHub 账户和仓库写权限；GitHub App 不能作为该 Agent，因为实现依赖用户账户 notifications。
- 自动合并默认不由 Agent 账户开启；没有另一个有权限的 merge CLI 时，由人合并 PR。

## 6. 成熟度与本地验证

成熟度信号：

- `package.json`：`version=0.1.0`、`private=true`、MIT。
- `engines.dsh=^0.2.1-alpha.2`，大量 peer/dev dependencies 也锁定在 `0.2.1-alpha.2`。
- GitHub 无 releases、无 tags；上游只有一个 commit。
- DeepSeek Harness 主仓库自述为 developer preview，并警告会有破坏兼容性的变化。

本地验证（2026-12-07，与上游声明区分）：

- 使用官方独立 Node.js v24.22.3。
- `pnpm install --frozen-lockfile` 成功。
- `pnpm check` 通过：TypeScript typecheck、59 个测试文件 / 1197 个测试、build。
- 这证明快照在干净环境下可构建、单元测试通过；不等于真实 GitHub/飞书/模型端到端验收，也不等于生产可靠性。

## 7. 直接相关的第三方学术预印本

### *Context as a Resource*

- 作者：Xufei Tian, Han Hu, Wenli Du（East China University of Science and Technology）
- arXiv:2611.26346，2026-11-19，27 页：<https://arxiv.org/abs/2611.26346>
- 提出与 Super-agent 竞争的 ClonAct routerless 架构，因此存在方法论与利益倾向，应视为“有具体实验的批评”，不是中立裁判。
- 论文直接把官方原型 pinned 到 commit `8c32a9d`，在 DSH v0.2.1-rc.3 上运行；使用对称 allowlist，流式测试把 `maxWorkers` 提到 16，并在静默边界提升验证过的 worker commit。不是完全不做适配的“开箱即用”测试。

主要结果：

- Synaptic-Bench-150（DeepSeek-V4.1-Flash-1017）：DSH-SuperAgent 总通过率 72.0%、Tier-1 safety 98.1%、mid-flight status peek 11.9s、6.36M tokens/episode。优于 DSH-Mono 的 66.0%，但 token 远高于 Mono 的 2.44M。
- AppWorld-Micro-30：DSH-SuperAgent 76.7%，低于 DSH-Mono 的 93.3%；token 1.576M vs. 439k。
- 并发冲突合并：Worker 在隔离分支内本地通过率可达 90.0%，但 10 个 true-conflict pair 的三次运行合并通过率为 10% / 40% / 50%，均值 33.3%；无干扰单任务 oracle 为 90.0%。论文称之为 “merge cliff”。
- 给 DSH-SuperAgent 加论文的 trial-merge gate 后，true-conflict 合并率升至 80.0%，但 token 增至 12.97M/episode，wall time 549.0s，安全率 96.7%（一次 Router 静默丢弃任务）。
- 三模型 pooled Combined-90：DSH-SuperAgent 51.5%，ClonAct 63.0%；verifier 74.0% vs. 84.7%。在 compact GPT-6-Luna 上，DSH-SuperAgent 降到 27.8%，论文归因于 Router 在 prose ticket 中丢失收件人/日期等约束。
- 连续流：Surge 下 DSH-SuperAgent 完成率 93.3%、RMW600 142.7s；Moderate 下 86.7%、176.8s。status peek 很快（4.8–5.9s），但 Router 在稀疏 Moderate 流量下消耗更多 token（79.4M vs. Surge 50.0M/stream），呈现“负载越低、Router 回合越多、token 越多”的反直觉现象。

局限：

- 预印本，未经同行评审；作者同时提出竞争架构。
- 自定义 benchmark，true-conflict 只有 10 个 pair，连续流只有 3 条 stream；统计功效有限，论文也报告部分差异不显著。
- 配置包含 `maxWorkers=16`、自定义提交提升逻辑和 macOS Seatbelt，不能直接外推到所有部署。
- 但这是目前找到的、最直接使用官方开源原型并量化其并发合并与 Router 成本问题的独立研究。

## 8. 可作为结论的判断

- 项目的最大价值不是“又一个 coding CLI”，而是把 Agent 从单会话工具提升为长期运行系统的工程设计：Router/Worker、事件准入、订阅直通、持久化队列、恢复、权限策略和低打扰交互。
- 官方实验只初步支持“在该合成消息流下，结构化 Router/Worker 比依赖提示词的单 Session+Subagent 调度更稳定”；不能据此宣称真实编码能力超过 Claude Code、Codex 或 OpenCode。
- 当前开源版本是研究原型，不是完整文章实现，更不是生产产品；云化、Watchdog、长期记忆、跨权限 A2A 等仍是开放方向。
- 最值得继续追踪的风险是：并发 Worker 的合并冲突、Router token/成本随负载非单调变化、compact model 路由丢约束、`danger-full-access` 权限边界，以及长期运行后的记忆与恢复。
