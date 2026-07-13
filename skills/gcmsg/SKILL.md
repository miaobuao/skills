---
name: gcmsg
description: Git commit message generation — analyzes diffs, detects bugs, generates conventional commits with review
---

# Git Commit

Use this skill when the user asks you to **commit changes** or **create a commit**.

## Workflow

### 1. Check for changes

Run these in parallel:

```bash
git diff --cached --stat
git diff --stat
git log --oneline -10
```

- If `git diff --cached` has output → use staged changes for the commit.
- If no staged changes but `git diff` has output → the user wants to commit unstaged changes. Stage everything first, then proceed.
- If neither has output → report no changes to commit. Stop.

### 2. Read the full diff

Read the complete diff content. For staged changes:

```bash
git diff --cached
```

For unstaged (after staging):

```bash
git diff --cached
```

### 3. Analyze logical relationships

Before writing the commit message, understand:

- **Cohorts / change groups**: Identify which hunks together implement a single feature, refactor, or fix. A commit may contain changes across multiple files (e.g., backend model + API endpoint + frontend component) that form one logical unit.
- **Intent**: What each change does and why. Distinguish between:
  - Bug fix (something was broken, now it works)
  - Feature addition (new capability)
  - Refactor / restructuring (same behavior, cleaner code)
  - Dependency / config update (package bump, tooling change)
  - Test addition / modification
  - Documentation
  - Migration / schema change
  - Rename / move
- **Ripple effects**: A rename or type change in one file that cascades to callers. Note these as part of the same logical change.

### 4. Review for suspicious code or bugs

Before drafting the commit message, review the full diff for any issues:

- **Suspicious patterns**: dead code, commented-out code, debugging leftovers (`console.log`, `print`, `dd`, `debugger`), TODO/FIXME markers, hardcoded credentials, overly broad catch blocks, silent error swallowing.
- **Logic bugs**: incorrect conditionals, off-by-one errors, missing edge case handling, type mismatches, unsafe mutations, race conditions.
- **Inconsistencies**: naming mismatches, mismatched imports/exports, broken references, changes that seem incomplete or contradict the stated intent.
- **Security concerns**: command injection, XSS, exposed secrets, insufficient input validation.

If **any issues are found**, do NOT proceed to commit. Instead, report the findings to the user with specific file:line references and let them decide how to proceed. Wait for their response.

If no issues are found, proceed to drafting the commit message.

### 5. Draft the commit message

Follow conventions: `type: brief description`

Common types:
- `feat:` — new feature
- `fix:` — bug fix
- `refactor:` — restructuring without behavior change
- `perf:` — performance improvement
- `docs:` — documentation only
- `test:` — adding or modifying tests
- `chore:` — build, deps, tooling
- `style:` — formatting, linting (no logic change)

Rules:
- **Subject line**: ≤ 72 chars, imperative mood, no period.
- **Body**: Write for a teammate reading `git log` 3 months from now. Explain *what* changed and *why* — skip the *how* (the diff shows that). For small changes, omit body. For large cross-module work, use `### What` / `### Why` / `### Key changes` sections. No rigid format — just make it readable.

#### Breaking Changes

If the change is breaking, use one of these forms:

```
# Exclamation mark after type/scope
refactor!: remove deprecated endpoint

# OR: BREAKING CHANGE footer
feat: allow config to extend other configs

BREAKING CHANGE: `extends` key behavior changed
```

### 6. Create the commit

```bash
git commit -m "<subject>" -m "<body>"
```

If the commit is rejected by a pre-commit hook, fix the issue and retry. Do NOT use `--no-verify` or `--amend` unless explicitly instructed.

### 7. Verify

```bash
git status
git log --oneline -3
```

Confirm the working tree is clean and HEAD points to the new commit.

## Rules

- Do NOT commit unless the user explicitly asked.
- Do NOT push unless explicitly asked.
- Do NOT use `--no-verify` or `--no-gpg-sign` (never skip hooks).
- Do NOT run `git add -i` or anything interactive.
- If the user says "commit and push", commit first, then push.
- If the commit succeeded but pre-commit hooks auto-modified files, check the situation: if `git diff --cached` is now different from HEAD, include the fixup. Only use `--amend` if the new commit was created by you this conversation and hasn't been pushed.

## Do Not

- Commit secrets, credentials, `.env` files, or `node_modules`.
- Force push to main/master without explicit user confirmation.
- Use emoji in commit messages.
