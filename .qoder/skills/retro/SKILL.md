---
name: retro
description: "复盘一次编码会话，提出改进 Agent 工作环境的建议。"
disable-model-invocation: true
---

用户要求进行一次复盘（**retrospective**）。你的任务是针对编码 Agent 的工作环境（**environment**）提出改进建议，让后续任务执行得更顺利。

## 执行步骤（Steps）

1. 通过 Skill 工具调用 `writing-for-agents`，获取写作指南。

2. 阅读用户指定会话的原始记录。必要时，搜索本机的会话日志。用户未指定时，默认复盘当前会话。

3. 从以下几个方面寻找改进机会。

   - **Navigation（导航）**。如果 Agent 花了很长时间才找到某条信息，检查它能否轻松定位到正确的文件。文件之间是否存在隐含依赖？增加一条 **navigation pointer**（导航指引）能否让查找更容易？
   - **Automated checks（自动化检查）**。如果 Agent 犯了工具本可以发现的错误，或仓库完全缺少 **guardrail**（防护措施），检查 lint、类型检查、测试或文件系统 linter 能否发现问题。先查看仓库已有的检查命令，包括 `package.json` 或构建工具中的 `lint`、`check` 脚本以及 CI workflow。已有检查若未接入流程，或已失效却没有报错，就把这个问题列为发现，避免重复开发。仓库如果既没有 pre-commit hook，也没有运行 lint、类型检查或测试命令的 CI job，单是缺少防护措施就值得报告。长期不跑 lint，意味着持续错失发现问题的机会。
   - **Coding standards（编码规范）**。如果 **reviewer agent** 漏掉了错误，判断是否需要新增、删除或澄清审查规则。先给违规行为分类。凡是可以机械判定的 **mechanical** 问题，如固定语法模式、禁用的 API、import 形式或文件位置，一律用确定性检查。结合项目语言和现有防护措施，从自定义 linter 规则、新增 pre-commit hook 或 CI job 中选择成本最低的方案。优先实现检查。只有确实需要人为判断的 **judgement calls** 才写进 `CODING_STANDARDS.md`，例如跨文件是否一致、是否符合周围代码风格等自动化检查无法代替的判断。
   - **Global AGENTS.md（全局指令）**。当仓库级或用户全局的 `AGENTS.md` 特别长时，检查哪些指令适合移入编码规范或改成自动化检查。
   - **Tool economy（工具调用成本）**。如果某次工具调用代价很高，检查能否简化调用。自定义 CLI 或 MCP 工具中，有没有特别浪费 token 的？
   - **No-ops（无效指令）**。如果指令文件过长、难以使用，找出那些不会改变 Agent 行为的指令。
   - **Information access（信息访问）**。如果 Agent 无法获取关键信息，寻找改善访问条件的办法，例如用 tee 将开发服务器日志同步写入文件，或为第三方服务提供只读访问权限。

4. 按问题严重程度从高到低，向用户列出改进建议。

## 参考（Reference）

### 实现与审查（Implementation vs Review）

所有工作都经过实现和审查两个阶段。负责实现的 implementation agent 要探索项目、编写代码、排查故障，承受的 **context pressure**（上下文压力）最大。

负责审查的 review agent 直接收到 diff，无需探索项目，通常也无需写代码或调试，因此上下文压力最小。

基于这种分工，编码规范应交由 review agent 负责把关。

### 文件用途（Files）

可以利用仓库中的以下文件和资源。

- `CLAUDE.md` / `AGENTS.md` 会进入在本仓库工作的每个 Agent 的 context window。写入时要非常克制，通常只保留指向其他文件的 **navigation pointers**。
- `CODING_STANDARDS.md` 只在审查阶段读取。超过 1,000 行时，添加指向文档目录的 **navigation pointers**。
- Docs 用作参考资料，由其他文件指向它们。新建文档前，先查找已有文档。
- Skills 适合承载文档或用户手动调用的命令，因为 Skill 的 description 会进入 Agent 的 context window。编写时遵循 `writing-for-agents` 的建议。
