---
name: git-inspector
description: >-
  Inspect Git status, branches, recent commits, and diffs in read-only mode to
  understand current changes and repository history.
---

# Git Inspector

## Purpose

Provide an accurate summary of working-tree state, branches, recent commits, and diffs without altering repository history.

## Preconditions

- Target directory is a Git repository inside the approved workspace.
- Permission level: **Level 1 (Read-only investigation)**.

## Required Tools

- `git status`, `git branch`, `git log`, `git diff`

## Procedure

1. Check current branch and working tree (`git status --short --branch`).
2. Inspect recent commits (`git log -n 10 --oneline`) when historical context is needed.
3. Inspect uncommitted changes (`git diff` / `git diff --cached --stat`) to identify affected components.

## Constraints

- Strictly read-only: never stage, commit, checkout, reset, stash, or push.
- Never discard existing developer changes.

## Expected Output

- Current branch, modified/untracked files, and concise summary of observed diffs.

## Verification Criteria

- All reported branches, commits, and file statuses match observed `git` output.

## Failure Handling

- If not a Git repository, report that fact and stop.
