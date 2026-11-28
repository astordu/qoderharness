---
name: create-mr
description: 用户明确调用时，为当前已推送分支创建 GitLab Merge Request。按 /mr 生成描述，页面改动附 Playwright 操作录像，创建并核对 MR 后清理本地录像。
disable-model-invocation: true
---

# 创建 GitLab MR

本技能由用户主动调用。使用 origin 对应的 GitLab 项目执行 glab 命令，不接入 CI 或 Ralph 自动循环，也不负责推送、合并或改写分支。

## 1. 确认分支与审查范围

1. 从 origin 确认 GitLab 实例与项目（含自建实例），检查 glab 对该实例的认证。目标分支使用用户指定值，否则读取 origin/HEAD；无法确定时询问。
2. 执行 `git fetch origin`。在生成临时文件之前，检查工作区与暂存区干净，当前分支非 detached HEAD，与目标分支不同，且本地 HEAD 等于已推送的远端源分支头。任一条件不满足时说明原因并停止。
3. 执行 `glab mr list --source-branch "$CURRENT_BRANCH"` 检查已打开的 MR。已有 MR 时返回其链接；仅在用户明确要求时更新描述。
4. 使用远端目标分支与远端源分支的 merge-base 计算整个分支的改动。确认两端引用存在、merge-base 有效且 diff 非空，保存本次源端和目标端的 SHA。

```bash
REMOTE_BASE="origin/$TARGET_BRANCH"
REMOTE_HEAD="origin/$CURRENT_BRANCH"
MR_BASE=$(git merge-base "$REMOTE_BASE" "$REMOTE_HEAD")
git diff "$MR_BASE" "$REMOTE_HEAD"
git log --format=%B "$MR_BASE..$REMOTE_HEAD"
```

从完整提交消息中提取关联 issue（含已关闭的 issue），用 `glab issue view` 读取需求。根据 diff 运行仓库适用的验证，记录具体命令、结果和证据缺口。

## 2. 准备页面操作录像

完整 diff 涉及页面修改时，使用 Playwright 操作修改后的页面，录下从用户操作到预期结果的过程，并用断言验证结果。纯后端等无页面修改的 MR 跳过录像和上传步骤。

在仓库根目录为本次调用创建专属目录，存放正文草稿、录像和上传回执。保留实际路径用于恢复和清理，所有临时文件均不加入 Git。

```bash
cd "$(git rev-parse --show-toplevel)" || exit 1
mkdir -p ./tmp || exit 1
RUN_DIR=$(mktemp -d "$PWD/tmp/create-mr.XXXXXXXX") || exit 1
BODY_FILE="$RUN_DIR/description.md"
```

使用 Playwright Test 时，把本次运行的 outputDir 指向 RUN_DIR，开启 `video: 'on'` 以保留成功用例的录像。使用浏览器库时，把 `recordVideo.dir` 指向 RUN_DIR，并等待 `await context.close()` 完成写入。记录通过用例对应的实际 .webm 路径为 VIDEO_FILE，确认文件非空且可播放。页面验证失败或缺少录像时，说明阻塞原因并保留现场。

## 3. 生成正文并确认

将分支、SHA、完整 diff、提交、关联 issue、实际验证结果和风险交给 [/mr](../mr/SKILL.md)，按 Summary、Evidence、Merge Danger 生成正文。页面改动在 Evidence 中写明操作及断言结果，用独立标记 `{{PLAYWRIGHT_VIDEO}}` 预留附件位置。

向用户展示项目、源和目标分支、完整 SHA 范围及提交数、标题、完整正文、Draft 状态、Reviewer 和标签。涉及录像时附本地预览，说明确认后会把该文件上传至此 GitLab 项目并创建 MR。用户修改范围或内容时重新核验并展示。获得确认后再执行外部写入；提交前复查远端 SHA 与已有 MR，如范围已变更则重新准备证据和正文。

## 4. 上传录像并创建 MR

页面录像使用项目的 Markdown uploads API。下列命令须在 glab 已解析到 origin 对应项目的上下文中运行；逐步检查结果。

```bash
glab api --method POST 'projects/:fullpath/uploads' \
  --form "file=@$VIDEO_FILE" > "$RUN_DIR/upload.json"
```

上传成功后解析回执，确认返回非空的 `markdown` 和 `url`。将 `markdown` 原样替换到 Evidence 的录像标记处，确保最终正文仅引用 GitLab 附件。将确认过的正文写入 BODY_FILE，检查无未替换的标记后创建：

```bash
glab mr create \
  --source-branch "$CURRENT_BRANCH" \
  --target-branch "$TARGET_BRANCH" \
  --title "$TITLE" \
  --description-file "$BODY_FILE" \
  --yes
```

按确认结果传入 Draft、Reviewer、标签参数。避免使用会隐式推送的选项。

## 5. 核对后清理

- 从创建结果取得 MR 的项目内编号（IID）和 URL。通过 `glab api "projects/:fullpath/merge_requests/$IID"` 回读，核对项目、分支及源 SHA；有录像时，确认服务器保存的 description 在 Evidence 中包含上传回执对应的附件链接。
- 核对成功后删除本次生成的录像（含录制产生的副本）、正文和回执，再移除已空的 RUN_DIR。清理范围限定为本次实际创建的文件和目录，保留共享的 ./tmp 及其他运行的数据。向用户返回 MR 编号、链接、完整审查范围和实际清理结果。
- 上传、创建或回读失败时保留本次目录，报告失败步骤、错误、目录路径和已知 MR 链接。恢复时只排除已核实属于本次运行的临时文件进行工作区检查，并核对项目、分支及 SHA。有有效上传回执就复用附件；创建结果不确定时先查询已有 MR，找到匹配项后继续核对。避免重复上传或重复创建。
