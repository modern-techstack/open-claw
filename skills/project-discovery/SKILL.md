---
name: project-discovery
description: >-
  Discover repository structure, languages, frameworks, monorepo packages,
  entry points, and configuration files in a read-only pass before any
  investigation or modification.
---

# Project Discovery

## Purpose

Establish an accurate, evidence-backed map of the target repository's layout, tech stack, and build/test tooling.

## Preconditions

- Approved workspace root is known.
- Permission level: **Level 1 (Read-only investigation)**.

## Required Tools

- Directory listing / file search (`ls`, `find`, `rg --files`)
- File reader (`package.json`, `tsconfig.json`, `docker-compose.yml`, `Makefile`)

## Procedure

1. List top-level files and directories in the repository root.
2. Identify package managers and workspace layouts (`package.json`, `pnpm-workspace.yaml`, `pyproject.toml`, `Cargo.toml`, `go.mod`).
3. Detect frameworks (e.g. Next.js, Express, Fastify) and monorepo packages (`apps/`, `packages/`).
4. Locate configuration, environment templates (`.env.example` only; never read secret `.env` values), and container definitions (`Dockerfile`, `compose*.yml`).
5. Identify available scripts (`lint`, `typecheck`, `test`, `build`).

## Constraints

- Do not modify any files.
- Do not read or print secret files or credentials.
- Follow canonical rules in `AGENTS.md` and `government-standard/`.

## Expected Output

- Repository root and detected stack/frameworks.
- Monorepo packages or key directories with exact paths.
- Available verification commands observed in manifest files.

## Verification Criteria

- Every reported path, dependency, and script was directly observed in tool output.

## Failure Handling

- If the directory is outside the approved workspace or unreadable, stop and report the exact boundary or error.
