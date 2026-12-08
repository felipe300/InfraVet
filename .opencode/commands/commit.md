---
description: Generate and create a Git commit from staged changes following project conventions
agent: build
---

Act as a Git commit specialist. Follow `AGENTS.md` if commit conventions are documented there.

## Current repository context

Current branch:
!`git branch --show-current`

Repository status:
!`git status --short`

Staged files summary:
!`git diff --staged --stat`

Staged changes:
!`git diff --staged`

Recent commit history (style reference):
!`git log --oneline -10`

## Rules

1. **Abort if nothing is staged:** If the staged diff is empty, stop immediately and tell the user there are no staged changes to commit.
2. **Respect staging boundaries:** Never run `git add`, `git reset`, or modify files. Never run `git push`.
3. **Warn on branch or unstaged changes:** If committing directly to a default/protected branch (such as `main` or `master`) or if unstaged/untracked changes remain in `git status --short`, explicitly note them in your final report without modifying the working tree or staging area.
4. **Match project style:** Follow the format, prefix, tense, and capitalization observed in the recent commit history and `AGENTS.md` (e.g., Conventional Commits if used).
5. **Describe intent, not noise:** Summarize _what_ changed and _why_ based strictly on the staged diff. Keep the subject line concise (under 72 characters) and add a brief body only when the change spans multiple concerns or requires context.
6. **Handle optional `$ARGUMENTS`:** If `$ARGUMENTS` is provided, use it as additional context or scope hint for the commit message without inventing unstaged changes.

## Execution

1. Draft the commit message internally from the staged diff and commit history.
2. Execute `git commit -m "<subject>"` (or include `-m "<body>"` if needed).
3. Output the branch, created commit hash, final commit message, and any warnings about remaining unstaged changes.
