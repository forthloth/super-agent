# Super-agent (`dsh-superagent`)

一个面向单个 GitHub 仓库的主动编码 Agent 研究原型。它持续监听 GitHub，可选监听飞书；当被允许的人或规则要求它处理工作时，系统会创建工单，在独立的 Agent 会话和工作目录中执行，并把结果回复到原会话，例如提交 Pull Request。

> **项目定位**：本仓库基于 DeepSeek Harness Team 开源的 [`dsh-superagent-prototype`](https://github.com/deepseek-ai/dsh-superagent-prototype) 源码快照，快照 commit 为 `8c32a9dc5d72c033816c6a8110b37f40cf94fba4`。本仓库额外保留了本地调研报告和资料。它不是 DeepSeek 官方产品，也不等同于内部实现或设计文章中的完整设想。
>
> 这是研究代码，不是生产软件。它仍可能存在缺陷，工程风格和实现也可能不一致。请在隔离环境中审查、验证并调整后再使用。

## 核心功能

- **多来源事件接入**：监听 GitHub Issue、PR、评论、Review、CI 和通知；可选接入飞书消息、话题、图片与文档。
- **代码级准入 + 模型研判**：先由代码检查白名单、接收范围和消息强度，再由模型判断是否值得开工；支持 `off`、`observe`、`auto` 三种模式。
- **明确授权边界**：每个工单绑定不可变的 Mandate，记录请求来源、范围、强度、命中规则和策略版本；策略变化不会粗暴取消正在执行的工作。
- **Router / Worker 两层架构**：主会话负责路由和判断，每个工单由独立 Worker 会话和工作目录执行，支持并发、后台命令、子 Agent 和故障恢复。
- **持续上下文**：Thread 订阅把后续消息直接送到对应工单；Worker 可以处理、挂起或交还超出范围的请求，不需要人反复转述。
- **完整工单生命周期**：从受理、排队、执行、等待人工、审阅到结束均有明确状态，支持重试、停止、恢复和结果追踪。
- **持久化与可靠投递**：使用 SQLite 保存触发事件、决策、工单、会话和配置版本；通过 Effect 队列和 Outbox 实现重试、去重与重启恢复。
- **Web 管理面板**：提供 Overview、Source、Trigger、Eval、Execution、Settings 页面，集中查看待人工事项、系统健康、执行负载和完整历史。
- **可编辑提示词**：通信方式、工单范围、交付要求和团队技能都可以在面板中版本化编辑，并查看与默认内容的差异。
- **可扩展来源**：Source 插件接口定义了事件翻译、权限、回复、上下文和轮询职责，可按 Cookbook 添加新的事件源。

## 工作流程

```mermaid
flowchart LR
    A[GitHub / 飞书] --> B[Source]
    B --> C[Trigger / Thread]
    C --> D[代码级 Gate]
    D --> E[模型 Assessment]
    E --> F[Decision / Mandate]
    F --> G[Ticket]
    G --> H[独立 Worker Session + 工作目录]
    H --> I[测试 / 提交 / PR / 回复]
    I --> A
    G --> J[Web 管理面板]
```

一次典型交互是：允许的 GitHub 用户在 Issue 中 `@agent` 并提出需求，系统创建工单；Worker 在独立目录中修改代码、运行测试并打开 PR；后续评论、Review 和 CI 结果通过订阅继续进入同一工单。

## 快速开始

### 环境要求

- Node.js 22.19+ 或 24+
- pnpm
- git 2.32+
- Python 3.8+
- tmux
- GitHub CLI 2.48+
- DeepSeek Harness，版本需满足 `package.json` 中的 `engines.dsh`
- 已配置可用的模型提供方
- 可选：飞书 / Lark CLI 和机器人应用

### 安装与构建

```bash
npm install -g @deepseek-ai/dsh@0.2.1-rc.3

git clone https://github.com/forthloth/super-agent.git
cd super-agent

pnpm install
pnpm build
```

### 创建独立运行配置

建议为 Super-agent 创建独立的 DSH profile，避免影响日常使用的会话：

```bash
dsh superagent --from-default-profile web --dump-config > /dev/null
dsh plugin --profile superagent add "link:$PWD"
```

随后按照 [SETUP.md](SETUP.md) 配置：

1. GitHub 仓库和 Agent 账号。
2. 允许发起工作的用户列表。
3. 工单工作目录和 prepare 命令。
4. 提示词、提交身份和自动合并策略。
5. 可选的飞书机器人与群聊。

启动和检查：

```bash
scripts/dsh-superagent start
scripts/dsh-superagent status
```

打开启动日志中打印的本地地址，在 DSH Web 侧边栏选择 **Superagent**。完整安装、升级和故障排查说明见 [docs/006-deployment.md](docs/006-deployment.md)。

## 开发与验证

```bash
pnpm typecheck
pnpm test
pnpm build
# 或一次运行全部检查
pnpm check
```

测试覆盖领域模型、授权、执行生命周期、来源插件、持久化、管理 API、Web 面板和提示词一致性。

## 目录结构

```text
src/
  core/        领域模型与规则引擎
  sources/     GitHub、飞书和 Source 插件接口
  executor/    DSH Worker 会话与执行环境
  app/         Runtime、存储、队列、投递、设置和管理 API
  client/      Web 管理面板
prompts/       Router / Worker 提示词
skills/       GitHub / 飞书来源技能
tests/         单元、集成和面板测试
docs/          编号设计与使用文档
examples/      DSH profile 配置示例
scripts/       服务启动、停止和状态脚本
```

## 文档导航

建议按顺序阅读编号文档：

1. [设计哲学](docs/000-philosophy.md)
2. [领域模型](docs/001-domain.md)
3. [授权与准入](docs/002-authorization.md)
4. [执行与恢复](docs/003-execution.md)
5. [提示词设计](docs/004-prompts.md)
6. [管理面板](docs/005-panel.md)
7. [部署与运维](docs/006-deployment.md)
8. [系统架构](docs/007-architecture.md)
9. [扩展 Cookbook](docs/008-cookbook.md)

本仓库还包含以下本地调研材料：

- [REPORT.md](REPORT.md)：项目架构、社区评价、独立实测和安全可靠性分析。
- [REFERENCES.md](REFERENCES.md)：报告引用的一手资料、评测和文献。
- [SOURCE.md](SOURCE.md)：源码快照身份与本地验证记录。
- [research_notes/](research_notes/)：一手资料和社区讨论笔记。
- [literature/](literature/)：相关学术预印本。

## 安全与限制

- Worker 以运行 DSH 的操作系统用户身份执行命令，并使用 `danger-full-access` 权限预设。
- 独立目录和会话不是容器或虚拟机级安全隔离；需要隔离时，请使用只包含 Agent 凭证的专用操作系统账号。
- 订阅消息、评论、文档和引用内容都是不可信输入，不能修改授权规则。
- 默认从 `observe` 模式开始，先观察系统会主动接哪些任务，再考虑切换到 `auto`。
- 单任务、低并发场景下，多会话架构不一定比单个编码会话更快或更便宜。
- 公开原型没有完整实现设计文章中的弹性云端 Agent Loop、独立 Watchdog、完整长期记忆和跨权限 Agent 协作等方向。

## 许可证

源码采用 [MIT License](LICENSE)。上游项目归 DeepSeek Harness Team 所有；本地调研材料与源码快照的来源说明见 [SOURCE.md](SOURCE.md)。
