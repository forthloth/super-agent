# 源码快照与复现说明

## 快照身份

- 上游仓库：<https://github.com/deepseek-ai/dsh-superagent-prototype>
- 上游分支：`main`
- 上游 commit：`8c32a9dc5d72c033816c6a8110b37f40cf94fba4`
- commit 时间：2026-10-31T12:06:31Z
- commit 信息：`feat: add the dsh-superagent research prototype`
- 下载方式：GitHub codeload `main` tar.gz
- 本地归档：`source.tar.gz`
- 归档 SHA-256：`e7eb6489db138581a8eba9587ff13eaab6a73f84461a2b2041b825295971a830`

直接 `git clone` 在当前网络环境下遇到 HTTP/2 framing 和 empty reply 错误，因此使用官方 codeload 归档下载并解压。该目录是源码快照，不包含 `.git` 历史。

## 本地验证

验证日期：2026-12-07。

环境：

- macOS arm64
- 官方独立 Node.js v24.22.3
- pnpm 11.25.0

命令：

```bash
pnpm install --frozen-lockfile
pnpm check
```

结果：

- TypeScript typecheck 通过。
- 59 个测试文件，1197 项测试全部通过。
- `tsdown` 构建通过。

注意：当前 ChatGPT 桌面环境内置的 Node 带有 hardened runtime 签名限制，无法加载部分 ad-hoc 签名的原生模块。本次使用独立官方 Node 运行复测，避免把运行时环境问题误判为项目缺陷。

该结果只证明源码快照可构建、单元/集成测试通过，不代表真实 GitHub、飞书、模型服务端到端验收，也不代表生产可靠性。

## 目录说明

- `REPORT.md`：主报告。
- `REFERENCES.md`：注释参考文献。
- `SOURCE.md`：本文件。
- `research_notes/`：一手资料、英文社区和中文社区的原始调研笔记。
- `literature/`：直接相关学术预印本 PDF。
- 其余目录和文件为项目源码快照。
