---
name: git-safe-publish
description: 安全地在本地仓库中准备提交、推送并创建 GitHub Pull Request。用户要求提交修改、推送分支、创建 PR，或希望以明确文件范围和可回退方式发布代码时使用。
---

# Git 安全发布

以明确范围发布本地修改，避免将无关工作一并提交或推送。

## 前置检查

- 确认当前目录是 Git 仓库。
- 在任何推送或创建 PR 前，检查 `gh --version` 与 `gh auth status`。
- 仅在 Git 用户名或邮箱缺失，且用户明确提供信息时才进行配置。
- 不保存 GitHub Token、密码、设备验证码或用户邮箱。

## 工作流程

1. 使用 `git status -sb`、`git diff` 与 `git diff --cached` 检查操作范围。
2. 如果存在无关修改，询问哪些文件属于本次操作。混合工作区中不得使用 `git add .` 或 `git add -A`。
3. 确认目标基线分支和远程仓库。合适时从默认分支新建功能分支；除非用户另有约定，分支以 `codex/` 为前缀。
4. 只暂存已明确确认的文件，并用 `git diff --cached --name-only` 和 `git diff --cached --check` 复核。
5. 在提交前运行最相关的检查，并如实报告超时、警告或失败。
6. 使用简洁的 Conventional Commit 信息提交，例如 `feat(login): add remembered login sessions`。
7. 推送前说明目标仓库、分支、提交范围，以及 PR 是草稿还是正式状态。仅在用户明确要求后推送。
8. 使用 `git push -u origin <branch>` 推送。
9. 默认创建 Draft PR，说明修改摘要、原因、用户影响、修复根因（适用时）和已完成的验证。

## 回退

- 提交前：使用 `git restore --staged <path>` 取消暂存，且不丢失修改。
- 本地已提交但尚未推送：仅在用户明确要求时使用 `git reset --soft HEAD~1`。
- 已推送：优先使用 `git revert <commit>`；除非用户明确要求，不改写共享远程历史。

## 安全规则

- 保留本次范围外的用户修改。
- 未获得用户明确授权时，不推送、不强制推送、不删除分支，也不创建 PR。
- 不假设浏览器登录已授权 GitHub CLI；必须验证 `gh auth status`。
- 如果本地 Git 写入或外部网络访问被环境阻止，说明具体阻塞原因，并提供最小且安全的本地命令，不通过其他方式绕过。
