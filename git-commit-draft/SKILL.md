---
name: git-commit-draft
description: Draft git commit messages from staged changes while mirroring recent commit subjects/bodies for style consistency. Use when a user asks for commit message drafts, especially requiring 3 options + rationale, or when a repo has AGENTS.md commit rules that must be followed.
---

# Git Commit Draft

## Overview

Draft three commit message options plus a short rationale for each. Base the content on staged changes and align wording/body style with recent commits. If AGENTS.md exists, follow its commit rules.

## Workflow

1. Gather repo context
   - Locate git root: `git rev-parse --show-toplevel`.
   - Collect staged changes: `git status -sb`, `git diff --staged --stat`, and `git diff --staged`.
   - Collect recent commit subjects/bodies: `git log -n 15 --pretty=format:'%s%n%b%n---'`.

2. Read AGENTS.md if present
   - Check the repo root first, then search for `AGENTS.md` if needed.
   - Apply any commit-specific rules found (subject style, body requirements, language, etc.).

3. Summarize staged intent
   - Identify the primary changes and group related edits.
   - Use as many body bullets as needed (up to 10) to describe distinct changes, unless AGENTS.md specifies otherwise.

4. Mine historical style
   - Extract common verbs, phrasing patterns, and body formatting from recent commits.
   - Reuse the tone and structure without copying full sentences verbatim.

5. Draft three options + rationale
   - Provide **three** distinct options.
   - Each option should reflect the staged change summary and historical style.
   - Each rationale should cite how it matches recent patterns (e.g., verb choice, body format).

6. Sanity checks
   - Ensure subject is concise and imperative.
   - Ensure body format, length, and language match AGENTS.md when present.
   - Avoid leaking paths, secrets, or unnecessary detail.

## Output Format

Use this structure (adjust body presence and language based on AGENTS.md rules and local commit history):

Option 1
<subject line>

- <body bullet 1>
- <body bullet 2>

Rationale: <1–2 sentences on how this mirrors recent commit style and matches staged changes>

Option 2
...

Option 3
...

## Notes

- If there are no staged changes, ask the user to stage files or specify a commit target.
- If AGENTS.md is missing, default to standard git conventions and inferred repo style.
