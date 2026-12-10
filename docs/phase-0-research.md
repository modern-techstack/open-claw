# <img src="../assets/icon.png" alt="Open Claw" width="28" align="absmiddle" /> Phase 0: Research and Technical Decisions

This document records the Phase 0 feasibility findings and architectural recommendations for the **Wolfpack Engineering Operator**, mapped against the local macOS development environment and `government-standard/` v1.1.0.

> **Companion Book**: Learn how these decisions are implemented step-by-step in [*Open Claw: Create your own Agentic Software Engineering tool*](https://modern-publishing.pro/books/open-claw/) by Chris Dorward (£25 at [modern-publishing.pro/books/open-claw](https://modern-publishing.pro/books/open-claw/)).

[![Open Claw — Create your own Agentic Software Engineering tool](../assets/open-graph.png)](https://modern-publishing.pro/books/open-claw/)

## Observed Local Toolchain

- **OpenClaw**: `2026.12.6 (d2bdde9)`
- **Node.js**: `v26.15.0`
- **ripgrep**: `15.1.0`
- **Docker**: `29.9.3`
- **VS Code CLI**: `/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code` (not yet symlinked into `PATH` as `code`)

## Technical Decisions (Section 11)

### 1. Should OpenClaw run directly on the developer's Mac or inside a dedicated Docker environment?

- **Recommendation**: Run the **OpenClaw Gateway** on macOS under an isolated profile (`openclaw --profile wolfpack` or `--dev`), and use OpenClaw's built-in container isolation (`openclaw sandbox`) for untrusted or state-changing execution.
- **Rationale**: The operator needs direct access to macOS developer tooling (VS Code GUI/CLI, local Git repos, Docker Desktop socket). Running the gateway inside Docker complicates IDE invocation and file-watching on macOS, whereas `openclaw --profile` + `openclaw sandbox` separates agent state and untrusted command execution without breaking local IDE workflows.

### 2. What is the safest way to expose the host filesystem and IDE?

- **Recommendation**: Scope workspace access to explicitly approved repository roots via `openclaw agents` workspace bindings and `openclaw exec-policy`, rather than granting unrestricted home-directory shell access.
- **Rationale**: Separates Level 1 (read-only within approved workspace) from Level 3/4 (state-changing or outside workspace).

### 3. Should IDE navigation use the VS Code CLI initially, with LSP integration later?

- **Recommendation**: Yes. Start with the VS Code CLI (`code --goto <file>:<line>` and `code --reuse-window` / `code <workspace>`) in Phase 1, then add LSP integration in Phase 2.
- **Note**: On this machine, `/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code` is present; symlink it to `/usr/local/bin/code` (or invoke the full path via a wrapper) so the `ide-navigation` skill works deterministically.

### 4. Which TypeScript compiler APIs and AST tooling provide the greatest value?

- **Recommendation**:
  - **Phase 1–2**: `ripgrep` (`rg --json`) for fast deterministic text/symbol search, paired with `tsc --noEmit` and TypeScript Language Service (`ts.createLanguageService`) for type resolution, go-to-definition, and import-graph tracing.
  - **AST inspection**: Use the TypeScript Compiler API (`ts.createSourceFile` / `ts.forEachChild`) directly rather than adding a separate parser for TS/JS, keeping dependencies minimal.

### 5. How should Wolfpack skills be packaged and distributed?

- **Recommendation**: Store canonical `SKILL.md` files in `skills/<skill-name>/SKILL.md` inside this repository, and expose them via relative symlinks under `.agents/skills/` (matching `.agents/skills/government-standard-audit`).
- **Rationale**: Zero duplication across OpenClaw, Antigravity, and Claude Code; version-controlled alongside code and standards.

### 6. How should OpenClaw load version-controlled engineering standards?

- **Recommendation**: Keep `government-standard/` as the canonical source at the repository root. Symlink `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and `.agents/skills/` to it, and map OpenClaw workspace files (`SOUL.md`, `USER.md`, `MEMORY.md`, `AGENTS.md`) as thin adapters in `adapters/openclaw/`.
- **Important**: Per `government-standard/AGENTS.md`, markdown instructions are context only—never a substitute for enforceable tool permissions (`openclaw approvals` / `exec-policy`).

### 7. Which local LLM provides sufficient reasoning at acceptable latency and cost?

- **Recommendation**: Design skills so deterministic tools (`rg`, `git`, `tsc`, `docker`) produce structured JSON/line-numbered evidence first, reducing reasoning burden on the model. OpenClaw's `openclaw models` and `openclaw infer` allow swapping local models (e.g., Ollama-hosted Qwen/Llama/Gemma coding models) against cloud models without changing skills or standards.

### 8. Which operations should be native OpenClaw tools versus dedicated MCP servers?

- **Recommendation**:
  - **Native OpenClaw / CLI skills (Phase 1)**: `rg`, `git`, `docker`, `code` CLI, and `npm test`/`lint`/`tsc` wrapped behind `exec-policy` allowlists.
  - **Dedicated MCP servers (Phase 2+)**: TypeScript Language Service / LSP bridge and structured AST query tools where persistent indexing avoids cold-start overhead.

### 9. How should tool execution be audited?

- **Recommendation**: Use OpenClaw's built-in `openclaw audit` and `openclaw transcripts` alongside explicit `exec-approvals` logging, and require every verification skill to record exact commands, exit codes, and observed output.

### 10. How should multiple repositories and concurrent projects be isolated?

- **Recommendation**: Use `openclaw agents` (isolated agent workspaces + auth + routing) and `openclaw worktrees` for parallel branch work, paired with `--profile <name>` when separating client or environment contexts.
