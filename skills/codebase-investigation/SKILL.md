---
name: codebase-investigation
description: >-
  Investigate where specific functionality lives and trace execution paths
  across UI components, API routes, services, and database operations using
  deterministic search and source inspection.
---

# Codebase Investigation

## Purpose

Answer "where does X live and how does it work?" with verified file paths, line numbers, symbol names, and dependency traces.

## Preconditions

- Target repository structure is known (run `project-discovery` first if needed).
- Permission level: **Level 1 (Read-only investigation)**.

## Required Tools

- `rg` (ripgrep) for fast deterministic symbol/string search
- File reader for inspecting exact function and module definitions
- `git log` / `git blame` (optional) for recent change context

## Procedure

1. Search for domain terms, route paths, or symbol names with `rg -n`.
2. Read the matching declarations and trace imports/exports across layers (UI -> API/handler -> service -> database/model).
3. Record exact file paths, line numbers, and symbol names for each hop.
4. Note any dynamic dispatch, middleware, or unverified branches as explicit uncertainties.

## Constraints

- Never treat a search snippet as full behaviour—read the surrounding implementation.
- Do not modify source files.
- Follow `AGENTS.md` and `government-standard/`.

## Expected Output

- Concise architectural explanation of the execution flow.
- Ordered list of relevant files with line ranges and roles.
- Explicit confirmation that no source files were modified, plus any gaps/uncertainties.

## Verification Criteria

- Every cited file path, line number, and symbol was directly read in this session.

## Failure Handling

- If no matches are found, report the exact search patterns tried and suggest alternative entry points.
