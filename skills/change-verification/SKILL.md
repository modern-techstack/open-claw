---
name: change-verification
description: >-
  Run targeted linting, type checking, tests, and repository verification
  commands and report observed pass/fail/not-executed evidence.
---

# Change Verification

## Purpose

Establish whether code or configuration changes actually pass project checks, reporting exact commands and observed outcomes.

## Preconditions

- Relevant verification commands have been identified (e.g. via `project-discovery`).
- Permission level: **Level 2 (Non-destructive operation)**.

## Required Tools

- Project test/lint/typecheck runners (`npm test`, `npm run lint`, `tsc --noEmit`, `make verify`)

## Procedure

1. Select the narrowest targeted check for the affected area first (targeted test, typecheck, lint).
2. Execute the command and capture exit code and summary output.
3. Classify each check explicitly as **Passed**, **Failed**, **Not executed**, or **Inconclusive**.

## Constraints

- Never claim a check passed without running it after the final edit and observing the output.
- Do not run destructive or external deployment commands.
- Follow `government-standard/` verification rules.

## Expected Output

- Exact command(s) run, working directory, exit code, and status classification (`Passed` / `Failed` / `Not executed` / `Inconclusive`).
- Concise summary of any failures with file/line references.

## Verification Criteria

- Every reported result corresponds to an observed command execution in the current session.

## Failure Handling

- If a command fails or a test runner is missing, report the exact failure output and do not mask it.
