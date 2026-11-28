---
name: code-review-mr
allowed-tools: Bash(glab mr view:*), Bash(glab mr diff:*), Bash(glab mr note:*), Bash(glab api:*)
description: 审查 GitLab 合并请求（MR），默认输出审查摘要，传入 --comment 时发布 MR 评论。
disable-model-invocation: false
---

审查给定的 GitLab 合并请求（MR）。使用 MR 链接或项目内编号（例如 `!123`）。同一编号可能出现在多个项目中，先确定 GitLab 实例与项目。

**工具调用约定（适用于主流程及所有 subagent）**
- 所有工具都能正常工作，不会出错。不要试跑工具或发起探索性调用。启动 subagent 时须传达这项约定。
- 只在完成任务确有需要时调用工具。每次工具调用都应有明确的目的。

严格按以下步骤执行。

1. 用 `glab mr view <IID> --output json` 读取 MR 元数据，用 `glab mr diff <IID>` 读取改动。通过 `glab api` 读取 `projects/:id/merge_requests/:merge_request_iid`，记录该 MR 的 `diff_refs.base_sha`、`start_sha`、`head_sha`。读取 diff 后再次核对这三个值，确保审查的 diff 与记录的版本一致。自建 GitLab 或跨仓库审查时，`glab mr` 使用 `--repo` 指向该项目，`glab api` 使用 `--hostname` 指向同一实例。

   启动 subagent，检查是否符合以下任一条件：
   - MR 已关闭。
   - MR 是草稿。
   - MR 无需代码审查，例如自动化生成的 MR，或显然正确的微小改动。
   - 本审查工具已审完当前 MR 版本。用 `glab mr view <IID> --comments` 读取评论，必要时通过 Discussions API 分页读取全部讨论。仅认可审查账号发出、且标记中的 `head_sha` 和 diff 版本与当前 MR 一致的完成记录。

   如果符合任一条件，到此结束。

注意：AI 生成的 MR 仍要审查。

2. 启动 subagent，返回所有相关 `AGENTS.md` 的文件路径列表（仅路径），包括：
   - 仓库根目录的 `AGENTS.md`（如果存在）。
   - 包含该 MR 所修改文件的目录中的所有 `AGENTS.md`。

   另从 MR 的目标项目读取 `start_sha` 对应提交的根目录 `REVIEW.md`。如果本地没有该提交，用 GitLab Repository Files API 读取 `projects/:id/repository/files/REVIEW.md/raw?ref=<start_sha>`。本次 MR 对 `REVIEW.md` 的修改随 diff 一同审查，合入目标分支后用于后续 MR。确认文件不存在时跳过第 5 个 subagent；读取失败时在摘要中说明。

3. 启动 subagent，查看 MR，返回改动摘要。

4. 并行启动以下 subagent，分别独立审查改动。读取到 `REVIEW.md` 时共启动 5 个。每个 subagent 应返回问题列表，并逐项说明问题内容及报告理由，例如「违反 `AGENTS.md`」或「发现 bug」。各 subagent 的任务如下：

   subagent 1 和 2：检查 `AGENTS.md` 遵守情况  
   并行检查改动是否遵守 `AGENTS.md`。评估某个文件时，只考虑其所在目录及父目录中的 `AGENTS.md`。

   subagent 3：查找明显的 bug（与 subagent 4 并行）  
   扫描明显的 bug。只看 diff 本身，不读取额外上下文。只报告显著的 bug，略过琐碎问题和可能的误报。凡是必须查看 git diff 之外的上下文才能确认的问题，都不要报告。

   subagent 4：查找改动引入的问题（与 subagent 3 并行）  
   查找新增代码中存在的问题，例如安全问题、逻辑错误等。只查找落在本次改动代码中的问题。

   subagent 5：按 `REVIEW.md` 审查  
   将完整 `REVIEW.md`、MR diff 和目标分支提交 SHA 交给 subagent。逐条判断规则是否适用于本次改动，检查必要的前后端调用方。发现问题时列出规则标题和行号、改动文件和行号、触发条件及实际影响。只报告由本次改动引入、能用代码证据确认的问题。

   **重要：只报告证据明确的问题。** 报告以下问题：
   - 代码会无法编译或解析，例如语法错误、类型错误、缺失导入、无法解析的引用。
   - 无论输入是什么，代码都必然产生错误结果，即明确的逻辑错误。
   - 明确无歧义地违反了 `AGENTS.md`，且可以引用被违反的具体条文。
   - 有代码证据表明改动违反了适用的 `REVIEW.md` 规则。

   以下问题不要报告：
   - 代码风格或质量方面的疑虑。
   - 取决于特定输入或状态的潜在问题，除非能用代码证据确认其触发条件和对适用 `REVIEW.md` 规则的违反。
   - 主观建议或改进意见。

   如果无法确定问题真实存在，就不要报告。误报会损害信任并浪费审查者的时间。

   另外，要把 MR 的标题和描述告知每个 subagent，帮助它们理解作者的意图。

5. 对上一步中 subagent 3、4 和 5 找到的每个问题，并行启动 subagent 逐项复核。把 MR 的标题、描述及问题说明交给负责复核的 subagent。复核者应检查该问题，并以高置信度确认它确实存在。例如，若报告指出「变量未定义」，就核对代码中这个变量是否确实没有定义。若涉及 `AGENTS.md`，就确认该规则适用于这个文件，且确实被违反。按问题类型启动 subagent 复核 bug、逻辑问题或规则违规。复核 `REVIEW.md` 发现时，核对规则是否适用、改动是否确实引入问题。

6. 过滤掉第 5 步未通过复核的问题，得到本次审查中证据明确的问题列表。同一个问题若被多项检查发现，合并为一条并保留相关依据。

7. 在终端输出审查结果摘要：
   - 有发现时，逐条列出问题并简要说明。
   - 没有发现时，说明已检查 bug 和 `AGENTS.md` 遵守情况。另注明 `REVIEW.md` 已检查、文件不存在或读取失败。此项状态同时用于 MR 摘要评论。

   如果**未传入** `--comment` 参数，到此结束。不要在 GitLab 上发评论。

   如果**传入了** `--comment` 参数且**没有发现问题**，核对 MR 版本后，用 `glab mr note <IID> -m <摘要>` 发布一条附有审查完成标记的摘要评论，然后结束。

   如果**传入了** `--comment` 参数且发现了问题，继续第 8 步。

8. 列出所有计划发布的评论。这份清单仅供你自己检查，确认这些评论适合发布。不要把清单发布到任何地方。

9. 对每个问题，用 `glab api --method POST` 调用 `projects/:id/merge_requests/:merge_request_iid/discussions` 发布行内讨论。项目 ID 用数字 ID 或 URL 编码后的项目完整路径，MR ID 用项目内的 IID。用 `--input` 传入 JSON 请求正文，包含 `body` 字符串和 `position` 对象：
   - `position_type` 为 `text`。将已审查版本的 `base_sha`、`start_sha`、`head_sha` 填入 `position`。
   - 根据 diff 填入 `old_path` 和 `new_path`，重命名时分别使用原路径和新路径。
   - 新增行只传 `new_line`，删除行只传 `old_line`，未改动的上下文行传入新旧两个行号。行号取自该版本的 MR diff。
   - 发布前重新核对 MR 的 diff 版本。版本已变化或无法确认 diff 行位置时，在终端说明，避免发到错误的位置。

   每条评论都遵循以下要求：
   - 简要说明问题。
   - 小而独立的修复要附上 GitLab 可应用的建议块。单行用 `suggestion:-0+0`，多行按评论锚点计算上下偏移。
   - 较大的修复（涉及 6 行及以上、结构调整或多处改动）应以文字说明问题和建议修法。
   - 只有提交建议即可完整修复问题时，才使用可直接提交的建议块。需要后续步骤时，不要附上这类建议块。

   **重要：每个独立问题只发一条评论。** 发布前检查同一审查账号在当前版本的既有讨论，复用已发布的发现。其余发现都已发布或复用后，才在最后一条待发的行内评论中附上审查完成标记。如果重试时所有发现都已发布，可更新本次审查账号的最后一条对应评论补上标记。任何评论发布失败都要保留已发布结果，并在终端指出待补的发现。

第 4 和第 5 步评估问题时，按以下清单排除误报：

- 改动前已存在的问题。
- 看起来像 bug、实际正确的代码。
- 资深工程师一般不会提出的琐碎问题。
- Linter 会发现的问题（无需运行 linter 来验证）。
- 一般性的代码质量疑虑，例如测试覆盖不足或泛泛的安全问题，除非 `AGENTS.md` 明确要求检查。
- `AGENTS.md` 提到、但已在代码中明确抑制的问题，例如通过 lint 忽略注释豁免。

注意事项：

- 用 `glab` CLI 与 GitLab 交互，例如读取 MR、创建评论。不要使用网页抓取工具。
- 开始前创建待办清单。
- 每条行内评论都必须引用并链接问题依据。例如，提到 `AGENTS.md` 或 `REVIEW.md` 时要附上对应规则版本的文件链接。
- 如果没有发现问题，且传入了 `--comment`，按以下格式发布评论：

---

## 代码审查

未发现问题。已检查 bug 和 AGENTS.md 遵守情况。

REVIEW.md：<实际检查状态>

---

- 审查完成标记用 HTML 注释 `<!-- code-review-mr: complete <base_sha> <start_sha> <head_sha> -->`，写入实际审查版本的完整 SHA。无发现时放在摘要末尾，有发现时放在最后一条行内评论末尾。
- 在 GitLab MR 评论中，从当前 MR 的 `web_url` 确认 GitLab 实例和项目地址。证据链接用 `<GitLab 项目 URL>/-/blob/<完整 SHA>/<文件路径>#L42-44`，指向实际审查的提交。若 MR 来自 fork，按文件所在的源项目或目标项目生成链接。引用 `AGENTS.md` 时也使用对应 GitLab 项目的文件链接。
- 根据文件范围，为证据链接补上目标行上下各一行上下文。例如，指出第 43 行的问题时，可以链接到 `#L42-44`。
