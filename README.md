# Qoder Harness

面向 [Qoder](https://qoder.com) 的工程技能集合 + **Ralph** 无人值守自动编程循环。

> 灵感与技能体系源自 [mattpocock/skills](https://github.com/mattpocock/skills)，在此做了中文化、Qoder 兼容适配与自动化编程扩展。

## 目录结构

```
.
├── .qoder/
│   ├── skills/         # 工程技能（斜杠命令调用）
│   ├── references/     # 多个技能共用的参考资料
│   ├── agents/         # 自定义 subagent（代码审查、方案提取等）
│   └── hooks/          # Qoder 钩子兼容层
├── .githooks/          # Git pre-commit / pre-push hooks
├── .github/workflows/  # GitHub Actions 确定性检查
├── .gitlab-ci.yml      # GitLab CI 确定性检查
├── scripts/            # Git Hooks 安装与项目质量检查入口
├── ralph-github/       # Ralph 循环 — GitHub 版
└── ralph-gitlab/       # Ralph 循环 — GitLab 版
```

## 技能一览

技能位于 `.qoder/skills/`，在 Qoder 中通过斜杠命令调用，按用途分组如下。

### 初始化与配置

| 技能 | 说明 |
| --- | --- |
| `init_qoder_harness` | 配置 issue tracker 和分诊标签词汇。**首次使用前运行。** |
| `setup-matt-pocock-skills` | 原版初始化技能，额外设置领域文档布局 |

### 设计与建模

| 技能 | 说明 |
| --- | --- |
| `domain-modeling` | 构建领域模型与统一语言 |
| `codebase-design` | 设计深模块术语体系与接缝 |
| `improve-codebase-architecture` | 扫描代码库寻找加深机会 |
| `prototype` | 构建用完即弃的原型 |
| `impeccable` | 前端界面设计、审查与打磨（布局、排版、动效、可访问性等） |

### 需求与规划

| 技能 | 说明 |
| --- | --- |
| `to-prd` | 将对话上下文转化为 PRD |
| `to-spec` | 综合对话为本地规格文档 |
| `to-spec-for-gitlab` | 综合对话为规格并发布到 issue tracker |
| `to-spec-for-pm` | 将面向产品经理的业务规格发布到工单系统，独立于本地 PRD 流程 |
| `to-tickets` | 拆解计划为曳光弹式工单 |
| `triage` | issue / PR 分诊状态机 |
| `grilling` / `grill-me` / `grill-with-docs` | 对计划或设计刨根问底 |

### 实现与测试

| 技能 | 说明 |
| --- | --- |
| `implement` | 基于规格或工单实现工作 |
| `implement-with-test-matrix` | 基于 PRD 实现工作，结合测试矩阵驱动验证 |
| `tdd` | 测试驱动开发 |
| `test-matrix-rules` | 测试矩阵 CSV 字段定义与取值规范（供其他技能引用） |
| `test1-prd-intent-extractor` | 从 PRD 中提取需求意图、用户故事来源与业务风险 |
| `test2-acceptance-criteria-builder` | 将需求意图转换为 Given/When/Then 验收条件 |
| `test3-test-matrix-builder` | 基于 PRD 与验收条件生成功能级测试矩阵 CSV |
| `test4-validation-scope-selector` | 从测试矩阵中筛选最小可信验证集 |
| `test5-implementation-coverage-reviewer` | 对照测试矩阵审查实现缺口与覆盖情况 |

### 运行验证

| 技能 | 说明 |
| --- | --- |
| `verify` | 端到端操作实际运行的应用，核实改动是否达到预期 |
| `create-verification-skill` | 为项目生成驱动真实应用的本地验证技能 |
| `maintain-verification-skill` | 定期审计验证技能与功能地图，保持其与代码一致 |

### 审查与交付

| 技能 | 说明 |
| --- | --- |
| `code-review` | 从规范、需求与审查规则三维度审查改动 |
| `code-review-mr` | 审查 GitLab MR，可选发布 MR 评论 |
| `security-review-mr` | 审查 GitLab MR 引入的安全问题 |
| `pr` / `mr` | 生成便于人类快速审查的 PR/MR 描述 |
| `create-pr` | 人工触发，基于完整分支范围创建 GitHub PR 或 GitLab MR |
| `create-mr` | 人工触发，为已推送分支创建 GitLab MR，页面改动附操作录像 |
| `create-branch` | 按 feat-xx / bug-xx 等前缀规范创建并推送新分支 |
| `git-commit` | 分析暂存区变更，生成 Conventional Commits 规范提交 |

### 理解与讲解

| 技能 | 说明 |
| --- | --- |
| `how` | 讲解子系统架构与运行流程，回答"X 是怎么工作的" |
| `why` | 追溯设计决策与权衡，回答"为什么这么做" |
| `teach` | 组合 how 与 why，把一块工作讲透 |
| `show-me` | 用示意图、代码草图与 HTML 工件可视化讲解当前主题 |

### 沉淀与文档

| 技能 | 说明 |
| --- | --- |
| `ce-compound-lite` | 轻量级复利工程，将成果沉淀为方案文档 |
| `retro` | 复盘编码会话，提出改进 Agent 工作环境的建议 |
| `handoff` | 压缩对话为交接文档 |
| `writing-for-agents` | 为 Agent 编写文档（Skill、AGENTS.md、CLAUDE.md） |
| `agents-md-refactor` / `agents-md-slim` | 重构或精简 AGENTS.md |
| `ascii-pattern` | ASCII 图案库（方框图、流程图、文件树、进度条、制表符等，全中文） |

产品经理专用技能（`grill-for-pm`、`to-prd-for-pm`、`implement-for-pm`、`update-prd-decisions`、`to-prd-final-simple`）见下方[产品经理工作流](#产品经理工作流)。

## 产品经理工作流

从初稿到交接始终维护同一份 PRD。初稿详细记录用户故事、页面布局和交互流程，交接时再精简为[四段式正文](.qoder/references/pm-prd.md#四段式正文)。例如在 `feat-add-sleep` 分支上，默认使用 `docs/prd/add-sleep.md`。

| 何时使用 | 命令 | 结果 |
| --- | --- | --- |
| 有一句话想法 | [`/grill-for-pm`](.qoder/skills/grill-for-pm/SKILL.md) | 逐项澄清场景和验收条件，在对话中确认结论 |
| 保存讨论结果 | [`/to-prd-for-pm`](.qoder/skills/to-prd-for-pm/SKILL.md) | 写入本地初稿，标出待确认项 |
| 制作或调整页面 | [`/implement-for-pm`](.qoder/skills/implement-for-pm/SKILL.md) | 先读 PRD，再用现有前端和本地 Mock 数据演示 |
| 只补记业务决定 | [`/update-prd-decisions`](.qoder/skills/update-prd-decisions/SKILL.md) | 原位更新规则和受影响的验收项。原型迭代中由上一步按需调用 |
| 准备交接研发 | [`/to-prd-final-simple`](.qoder/skills/to-prd-final-simple/SKILL.md) | 核对累计改动、页面和 Mock 数据，在原文件定稿 |

换窗口后继续改页面时，重新运行 `/implement-for-pm`，必要时附上 PRD 路径。试做和纯样式调整不会写成业务规则。此流程不依赖 Rules 或 Hooks。

旧的 `/maintain-prd-for-pm` 已退役。原型迭代期间用增量更新，交接时用定稿命令。按目录复制升级时请一并带上 `.qoder/references/`，并移除目标项目中残留的旧入口。

## Ralph 自动编程循环

从分配给当前执行者的 issue 队列中按优先级挑选 `ready-for-agent` 任务。每个 issue 都串行完成“实现、测试、commit、关闭 → 本地 Code Review、改进、commit、push”，确认远端已经包含当前 HEAD 后才领取下一个 issue。GitHub 入口直接使用 `gh`，GitLab 入口直接使用 `glab`。

```bash
# 单次运行
./ralph-github/once.sh qodercli
./ralph-gitlab/once.sh qodercli

# 多轮循环（默认最多 10 轮）
./ralph-github/afk.sh qodercli 20
./ralph-gitlab/afk.sh qodercli 20

# 定时循环
./ralph-github/cronjobloop.sh # cron 调度
```

支持 `qodercli`、`claude`、`codex` 三种适配器。默认查询分配给 `@me` 的任务，可通过 `RALPH_ASSIGNEE=<username>` 覆盖。

任务实现行为在 `ralph-*/implements_prompt.md` 中定义；本轮 Code Review、改进与 push 行为在 `ralph-*/codereview-push.md` 中定义。

## Git Hooks 与项目检查

安装仓库级 hooks：

```bash
./scripts/install-git-hooks.sh
```

- `pre-commit` 调用 `scripts/check-test.sh`，作为 lint 和 type check 的占位检查点。
- `pre-push` 调用 `scripts/check-coverage.sh`，作为单元测试与覆盖率的占位检查点。

由于 Qoder Harness 可用于不同技术栈，这两个脚本只保留检查点提示。复制到实际项目后，再按照项目技术栈替换为真实命令：

```text
scripts/check-test.sh       # lint + type check
scripts/check-coverage.sh   # unit tests + coverage gate
```

## 每个 Issue 的本地 Code Review

AFK 在每轮实现前记录 `ISSUE_BASE`，Implement Agent 完成当前 Issue 后立即启动第二个本地 Agent：

```text
记录 ISSUE_BASE
    ↓
实现、测试、commit、关闭当前 Issue
    ↓
审查 ISSUE_BASE...HEAD
    ↓
最多三轮 Review → 改进 → 验证 → commit
    ↓
即使仍有 Review 建议也继续推进
    ↓
pre-push 检查并 push
    ↓
确认远端包含当前 HEAD 后领取下一个 Issue
```

Code Review 是代码质量改进，不是 push 门禁；三轮后剩余建议会被记录，但不会阻止 push。真实测试、覆盖率、Git 状态、认证、网络或远程拒绝仍然可以阻止 push。AI Code Review 不在 CI/CD 中运行，避免远端 Agent 与本地 AFK 同时修改同一分支。

## CI/CD

CI/CD 配置继续保留，但不再运行 AI Code Review 或自动修改分支：

- GitHub Actions：`.github/workflows/verify.yml`
- GitLab CI：`.gitlab-ci.yml`

两个入口都只调用项目的确定性检查：

```text
scripts/check-test.sh
scripts/check-coverage.sh
```

实际项目可以继续在对应文件中增加 build、integration test、security scan 和 deploy 等阶段；这些 CI/CD 职责与本地 AI Code Review 相互独立。

## 快速使用

将 `.qoder`、`.githooks`、`scripts`、对应平台的 Ralph 和 CI/CD 文件复制到目标项目：

```bash
# GitHub 版
git clone --depth=1 https://github.com/astordu/qoderharness /tmp/qh \
  && cp -R /tmp/qh/.qoder /tmp/qh/.githooks /tmp/qh/scripts . \
  && cp -R /tmp/qh/ralph-github ./ralph \
  && mkdir -p .github/workflows \
  && cp /tmp/qh/.github/workflows/verify.yml .github/workflows/verify.yml \
  && ./scripts/install-git-hooks.sh \
  && rm -rf /tmp/qh

# GitLab 版
git clone --depth=1 https://github.com/astordu/qoderharness /tmp/qh \
  && cp -R /tmp/qh/.qoder /tmp/qh/.githooks /tmp/qh/scripts . \
  && cp -R /tmp/qh/ralph-gitlab ./ralph \
  && cp /tmp/qh/.gitlab-ci.yml .gitlab-ci.yml \
  && ./scripts/install-git-hooks.sh \
  && rm -rf /tmp/qh
```

> ⚠️ 目标项目中若已存在同名目录或 CI/CD 文件，复制前先合并配置，不要直接覆盖。

## 致谢

- [mattpocock/skills](https://github.com/mattpocock/skills) — 原始技能体系
