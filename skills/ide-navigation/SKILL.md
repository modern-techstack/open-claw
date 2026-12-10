---
name: ide-navigation
description: >-
  Open a project workspace or specific source files at exact line numbers in
  Visual Studio Code so the developer lands directly on the relevant code.
---

# IDE Navigation

## Purpose

Prepare the developer's editor with the exact files and line numbers identified during investigation.

## Preconditions

- Target file paths and line numbers have been verified via read-only inspection.
- VS Code CLI (`code`, or `/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code` on macOS) is available.
- Permission level: **Level 2 (Non-destructive operation)**.

## Required Tools

- VS Code CLI (`code`)

## Procedure

1. Resolve the `code` binary (`command -v code` or macOS app bundle path).
2. Open the project root if not already open: `code --reuse-window <project-path>`.
3. Open relevant files at their target lines in logical reading order (e.g. UI -> API -> data layer): `code --goto <file>:<line>`.

## Constraints

- Only open files inside the approved workspace.
- Do not modify files or editor settings.

## Expected Output

- List of files opened in VS Code with their target line numbers.

## Verification Criteria

- `code` command exited with status 0 for each invocation.

## Failure Handling

- If `code` is not installed or fails, report the exact error and provide clickable `file://` paths and line numbers so the developer can open them manually.
