# 注释参考文献

核查日期：2026-12-07。

## 项目一手资料

1. **DeepSeek Harness Team. dsh-superagent-prototype.** GitHub, 2026-10-31.
   <https://github.com/deepseek-ai/dsh-superagent-prototype>
   用途：项目定位、实现边界、部署、授权和执行模型的第一手来源。

2. **DeepSeek Harness Team. Exploring Super-agent Design: Towards a More Autonomous Agent System.** 2026-10-31 / 2026-11-01.
   <https://x.com/DeepSeekHarness/status/2116857257245987236>
   用途：架构思想、官方初步实验和开放问题。团队署名设计文章，不是同行评审论文。

3. **DeepSeek Harness Team. DeepSeek Harness.** GitHub.
   <https://github.com/deepseek-ai/deepseek-harness>
   用途：宿主框架、开发者预览状态和社区 Discussions。

4. **Shi, Zhang, Cui. A Programming Paradigm for Spatiotemporal Composability.** arXiv:2608.25512, 2026.
   <https://arxiv.org/abs/2608.25512>
   用途：理解 Cordis 插件架构背景。

## 独立实测与问题报告

5. **GeekCoding101. I Ran dsh-superagent: A DeepSeek Super Agent Hands-On Deep Dive.** 2026-11-02.
   <https://geekcoding101.com/posts/deepseek-dsh-superagent-deep-dive>
   等级：B+。真实 macOS 端到端测试，任务规模小。

6. **pans1es. DeepSeek Super-agent 开源原型独立评测.** 2026-11-04.
   <https://github.com/pans1es/superagent-prototype-evaluation>
   等级：A- / B+。77 小时、180 多次运行，有数据；单模型、小样本、复核度有限。

7. **雷峰网. DeepSeek 让 AI 管理 AI，我们实测了 super-agent.** 2026-12-01.
   <https://m.leiphone.com/category/yanxishe/Ol8ct7RJTmFKt2bc.html>
   等级：A-。五任务并发、注入测试、日志和账单核对，样本仍小。

8. **mikel38487. Two defects with fixes.** DeepSeek Harness Discussion #11700, 2026-10-31.
   <https://github.com/deepseek-ai/deepseek-harness/discussions/11700>
   等级：A-。Node 24 服务检测和 GitHub 通知晚到丢单。

9. **he-yufeng. Retries and prepare can outlive their Assignment.** Discussion #11801, 2026-11-01.
   <https://github.com/deepseek-ai/deepseek-harness/discussions/11801>
   等级：A- / B+。执行生命周期、取消和 prepare 竞态。

10. **maxonxie. 装 dsh-superagent 的一夜，和 DSH 的三处断点.** Discussion #11714, 2026-11-01.
    <https://github.com/deepseek-ai/deepseek-harness/discussions/11714>
    等级：A-。安装、救援路径和插件加载失败分析。

11. **Ersith. Windows 适配问题.** Discussion #11769, 2026-11-01.
    <https://github.com/deepseek-ai/deepseek-harness/discussions/11769>
    等级：B+。需要 fork 补丁后才能端到端运行。

12. **ericcaiwx-star. 设置通知去重问题.** Discussion #11781, 2026-11-01.
    <https://github.com/deepseek-ai/deepseek-harness/discussions/11781>
    等级：A-。离线 Runtime fixture 和真实 SQLite 状态复现。

13. **XiaonianChen. npm 包 UI 模块 ID 不匹配.** Discussion #13688, 2026-11-18.
    <https://github.com/deepseek-ai/deepseek-harness/discussions/13688>
    等级：A-。打包和版本兼容问题。

## 相关学术与工程文献

14. **Yao et al. ReAct: Synergizing Reasoning and Acting in Language Models.** arXiv:2210.03629, 2022.
    <https://arxiv.org/abs/2210.03629>

15. **Jimenez et al. SWE-bench: Can Language Models Resolve Real-World GitHub Issues?** arXiv:2310.06770, 2023.
    <https://arxiv.org/abs/2310.06770>

16. **Park et al. Generative Agents: Interactive Simulacra of Human Behavior.** arXiv:2304.03442, 2023.
    <https://arxiv.org/abs/2304.03442>

17. **Liu et al. AgentBench: Evaluating LLMs as Agents.** arXiv:2308.03688, 2023.
    <https://arxiv.org/abs/2308.03688>

18. **Zhou et al. WebArena: A Realistic Web Environment for Building Autonomous Agents.** arXiv:2307.13854, 2023.
    <https://arxiv.org/abs/2307.13854>

19. **Anthropic. Building effective agents.** 2024.
    <https://www.anthropic.com/research/building-effective-agents>

20. **Anthropic. Scaling Managed Agents: Decoupling the brain from the hands.** 2026.
    <https://www.anthropic.com/research/managed-agents>

21. **Tian, Hu, Du. Context as a Resource.** arXiv:2611.26346, 2026-11-19.
    <https://arxiv.org/abs/2611.26346>
    说明：直接以官方原型为基线，但作者同时提出竞争架构，属于预印本，应保留来源偏向。

## 使用提醒

- GitHub star 数、fork 数和讨论数量会变化，本报告只记录核查时点。
- 官方仓库关闭了 Issues 和 PR，`open_issues_count=0` 不代表没有缺陷。
- 媒体标题中的“与 Claude Code 竞争”属于报道框架，不是项目自述，也没有可靠独立横向评测支持。
- 对任何“提升多少倍”的数字，都应同时检查基线、任务类型、样本量、模型和成本口径。
