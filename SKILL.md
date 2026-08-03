---
name: git-safe-publish
description: Safely prepare, commit, push, and open a GitHub pull request from a local repository. Use when the user asks to commit changes, push a branch, create a PR, or prepare a safe Git release with explicit file scope and rollback protection.
---

# Git Safe Publish

Publish a focused set of local changes without accidentally including unrelated work.

## Prerequisites

- Confirm the directory is a Git repository.
- Check `gh --version` and `gh auth status` before any push or PR operation.
- Configure Git user name and email only if absent and the user explicitly provides the values.
- Never store a GitHub token, password, device code, or user email in this skill.

## Workflow

1. Inspect scope with `git status -sb`, `git diff`, and `git diff --cached`.
2. If unrelated changes exist, ask which file paths belong in the operation. Never use `git add .` or `git add -A` in a mixed worktree.
3. Verify the intended base branch and remote. Start a new feature branch from the default branch when appropriate. Use the `codex/` prefix unless the user specifies another convention.
4. Stage only explicit approved paths. Verify with `git diff --cached --name-only` and `git diff --cached --check`.
5. Run the most relevant available checks before committing. Report any timeout, warning, or failure honestly.
6. Commit with a concise conventional message, such as `feat(login): add remembered login sessions`.
7. Before pushing, state the repository, branch, commit scope, and whether the PR will be draft or ready. Push only when the user explicitly requests it.
8. Push with `git push -u origin <branch>`.
9. Create a draft PR by default. Include a short summary, rationale, user impact, root cause for fixes, and validation performed.

## Rollback

- Before commit: use `git restore --staged <path>` to unstage without losing edits.
- After a local commit but before push: use `git reset --soft HEAD~1` only when the user explicitly requests it.
- After push: prefer `git revert <commit>`; do not rewrite shared remote history unless the user explicitly asks.

## Safety Rules

- Preserve user changes outside the stated scope.
- Do not push, force-push, delete branches, or open a PR without explicit user authorization.
- Do not assume browser GitHub login authorizes the local GitHub CLI; verify `gh auth status`.
- If local Git writes or external network access are blocked by the environment, report the exact blocker and provide the minimal safe local command instead of working around the restriction.
