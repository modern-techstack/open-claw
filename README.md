# <img src="assets/icon.png" alt="Open Claw" width="32" align="absmiddle" /> Open Claw

> Create your own Agentic Software Engineering tool

[![Open Claw — Create your own Agentic Software Engineering tool](assets/open-graph.png)](https://modern-publishing.pro/books/open-claw/)

The code in this repository is free and open source. You can clone it and have every file you need, except the know-how of how to make use of it. If you already have that know-how, you probably don't need this repository. This is the companion codebase to [*Open Claw*](https://modern-publishing.pro/books/open-claw/) by Chris Dorward (Modern Publishing), which provides that know-how for £25 at **[modern-publishing.pro/books/open-claw](https://modern-publishing.pro/books/open-claw/)**. Both the software and the manuscript are developed in lockstep so the Git history verifies that the pattern and its documentation grew together from commit one.

## Get the Book

<a href="https://modern-publishing.pro/books/open-claw/">
  <img src="assets/Cover.jpg" alt="Open Claw book cover — Create your own Agentic Software Engineering tool by Chris Dorward" width="240" align="right" />
</a>

- **Title**: *Open Claw: Create your own Agentic Software Engineering tool*
- **Author**: Chris Dorward (Modern Publishing, 1st Edition)
- **Price**: £25
- **Buy now**: **[https://modern-publishing.pro/books/open-claw/](https://modern-publishing.pro/books/open-claw/)**

Read the book to learn the architecture, operational guardrails, and engineering workflows behind every skill and adapter in this repository.

<br clear="right" />

## Current Repository Layout

- `government-standard/`: Clean copy of the [Government Standard](https://github.com/modern-techstack/government-standard) v1.1.0 engineering constitution, verification harness, and audit skills (latest files only, installed as the first act in this greenfield repository).
- `AGENTS.md` → `government-standard/AGENTS.md`: Canonical repository instructions discovered by OpenClaw, Google Antigravity, and compatible agent runtimes.
- `GEMINI.md` → `government-standard/GEMINI.md`: Gemini CLI discovery adapter loading `@./AGENTS.md`.
- `CLAUDE.md` → `government-standard/CLAUDE.md`: Claude Code discovery adapter pointing to `AGENTS.md`.
- `.agents/skills/`: Workspace skill symlinks (`government-standard-audit` and Wolfpack engineering skills) so agents auto-discover playbooks without duplicating files.
- `docs/architecture.md`: Full project outline and technical architecture for the Wolfpack Engineering Operator.
- `docs/phase-0-research.md`: Phase 0 feasibility findings and technical decision log for OpenClaw, tooling, and permissions.
- `skills/`: Canonical Wolfpack engineering skills (`project-discovery`, `codebase-investigation`, `ide-navigation`, `docker-inspector`, etc.).
- `adapters/openclaw/`: Thin OpenClaw workspace adapters (`SOUL.md`, `USER.md`, `MEMORY.md`, and permission-level policy).

## Design Principles Established So Far

1. **Install the constitution first**: Place `government-standard/` at the repository root before writing application code or runtime adapters.
2. **One canonical source, thin adapters**: Point runtime-specific entry files (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `.agents/skills/`) to `government-standard/` via relative symlinks rather than copying rules across tools.
3. **Verifiable Git history**: Keep the software implementation and book development traceable in version control.
