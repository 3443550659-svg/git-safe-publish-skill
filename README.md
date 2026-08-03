# Git Safe Publish Skill

A Codex skill for preparing, committing, pushing, and opening GitHub pull requests without accidentally publishing unrelated changes.

## What it protects

- Inspects the worktree before staging files.
- Requires an explicit file scope in a mixed worktree.
- Never uses blanket staging such as `git add .` or `git add -A`.
- Requires explicit user approval before push, PR creation, force-push, or branch deletion.
- Prefers `git revert` for post-push rollback instead of rewriting shared history.

## Typical use cases

- Commit only the intended files from a working tree containing unrelated edits.
- Create a focused feature branch and draft pull request.
- Publish a local change with clear validation and rollback information.

## Example: mixed worktree

Suppose a repository contains both an intended fix and a personal draft:

```text
 M src/payment.py
 M notes/interview-draft.md
```

The skill asks the user to confirm `src/payment.py` as the scope, stages only that file, and verifies the staged diff before committing. The draft remains untouched.

## Safety boundaries

This skill does not store credentials, infer permission to push, or assume a browser GitHub login also authorizes the GitHub CLI. It reports blocked authentication and provides the smallest safe next step.

## Installation

Copy `SKILL.md` into your Codex skills directory, or install this repository as a local skill package according to your Codex setup.

## License

MIT
