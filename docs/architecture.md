# <img src="../assets/icon.png" alt="Open Claw" width="28" align="absmiddle" /> Wolfpack Engineering Operator

## A precision engineering assistant powered by OpenClaw

**Project outline and technical architecture**

[![Open Claw — Create your own Agentic Software Engineering tool](../assets/open-graph.png)](https://modern-publishing.pro/books/open-claw/)

> **Companion Book**: This architecture is explained in full in [*Open Claw: Create your own Agentic Software Engineering tool*](https://modern-publishing.pro/books/open-claw/) by Chris Dorward (£25 at [modern-publishing.pro/books/open-claw](https://modern-publishing.pro/books/open-claw/)).

## 1. Vision and purpose

Build a precision software engineering assistant using OpenClaw as its agent runtime, Wolfpack as its engineering workflow and skills ecosystem, and `government-standards` as its canonical engineering governance layer.

The objective is not to build another autonomous AI coding agent.

The objective is to build an exceptionally capable engineering assistant that helps developers understand, navigate, operate and maintain software systems with precision.

It should be able to identify exactly where work needs to happen, understand the surrounding code, prepare the developer's environment, operate development infrastructure and verify outcomes.

The developer remains in control of engineering decisions and consequential source changes.

### Core proposition

**An intelligent engineering operator that does the legwork, prepares the workspace and gives developers precise control over software changes.**

The system should be useful even when powered by relatively inexpensive or locally hosted LLMs. Much of its intelligence should reside in deterministic tools, structured workflows, repository metadata and engineering standards rather than relying exclusively on model intelligence.

## 2. Core design principles

1. Precision over autonomy.
2. Investigation before implementation.
3. Evidence before assertion.
4. Deterministic tools wherever possible.
5. Human approval for consequential operations.
6. One engineering constitution across multiple agent runtimes.
7. Small, composable and reusable skills.
8. Least-privilege access to development environments.
9. Explicit verification of outcomes.
10. No claiming success without evidence.

The system should distinguish between identifying a change, proposing a change, implementing a change and verifying a change.

These are separate operations with different permission requirements.

---

# 3. System architecture

## 3.1 OpenClaw: Agent runtime

OpenClaw provides the underlying agent infrastructure.

Responsibilities:

- LLM integration and reasoning.
- Natural-language interaction.
- Task planning and orchestration.
- Skill discovery and execution.
- Tool invocation.
- Session and conversational context.
- Persistent operational memory.
- Integration with external applications and services.

OpenClaw should orchestrate specialist capabilities rather than attempting to implement every engineering operation through unrestricted shell commands.

## 3.2 Wolfpack: Engineering workflow ecosystem

Wolfpack provides the engineering-specific capabilities and operational patterns.

Responsibilities:

- Engineering skills.
- Repository investigation workflows.
- Code navigation.
- Infrastructure management.
- Change management.
- Verification workflows.
- Standards compliance.
- Reusable development procedures.

Wolfpack should remain reusable independently of OpenClaw wherever practical.

## 3.3 government-standards: Canonical engineering constitution

`government-standards` provides the authoritative engineering rules.

It should remain independent of any particular agent runtime, LLM, IDE or vendor.

Responsibilities:

- Engineering principles.
- Security requirements.
- Operational guardrails.
- Code quality expectations.
- Dependency management.
- Input validation.
- Authorisation requirements.
- Testing and verification standards.
- Human oversight requirements.
- Documentation standards.

Individual agent runtimes should consume these standards through lightweight adapters.

## 3.4 Developer environment

The operator interacts with the developer's actual working environment.

Initial target:

- macOS.
- Visual Studio Code.
- Git.
- Node.js.
- TypeScript.
- Next.js.
- Docker Desktop.
- Terminal and shell utilities.

The architecture should permit additional IDEs, operating systems and development stacks later.

---

# 4. Capability domains

## 4.1 Codebase intelligence

Purpose: Understand existing software systems before making changes.

Capabilities:

- Discover repository structure.
- Identify frameworks and languages.
- Identify applications and packages in monorepos.
- Locate components, functions, hooks and classes.
- Identify API routes and backend services.
- Trace imports and dependencies.
- Identify database interactions.
- Locate configuration and environment files.
- Understand relationships between frontend and backend.
- Identify where particular behaviours are implemented.
- Explain execution paths.
- Identify potentially affected files when a change is proposed.

Example request:

"Find everywhere publishing status is changed in this application. Trace the flow from the UI through the API to the database."

Expected result:

A verified explanation of the relevant implementation, its dependencies and the files involved.

## 4.2 Surgical IDE navigation

Purpose: Put the developer directly into the relevant parts of the codebase.

Initial IDE target: Visual Studio Code.

Capabilities:

- Open a project.
- Open one or more files.
- Open a file at a specific line.
- Navigate to a symbol.
- Reveal files in the editor.
- Open related dependencies.
- Prepare a workspace for a particular task.
- Present the relevant source files in a useful order.

Potential tool interface:

- `open_project(path)`
- `open_file(path, line)`
- `open_files(paths[])`
- `reveal_symbol(file, symbol)`
- `open_workspace(paths[])`

Initial implementation can use the VS Code command-line interface.

More sophisticated navigation should use Language Server Protocol integration.

The developer should be able to ask for a particular piece of functionality and arrive directly at the relevant source code.

## 4.3 Code intelligence infrastructure

Purpose: Reduce dependence on LLM guessing.

Integrate deterministic code-analysis tools.

### Initial tools

**ripgrep**
- Fast repository-wide text searches.
- Search for functions, variables and strings.
- Find references to particular identifiers.

**Git**
- Inspect repository history.
- Identify recent changes.
- Examine diffs.
- Understand file ownership and modification patterns.

**TypeScript compiler APIs**
- Understand TypeScript symbols.
- Resolve types.
- Analyse imports.
- Identify relationships between declarations.

**Language Server Protocol**
- Go to definition.
- Find references.
- Navigate symbols.
- Obtain diagnostics.
- Understand project structure.

**AST parsing**
- Inspect code structure.
- Identify function declarations and calls.
- Analyse imports and exports.
- Identify specific patterns without relying on text matching alone.

The LLM should coordinate these tools and interpret their results.

It should not pretend that an unverified text search is a complete understanding of the codebase.

## 4.4 Docker and environment management

Purpose: Give the operator controlled access to development infrastructure.

Capabilities:

- List running containers.
- Inspect container configuration.
- Inspect container health.
- Read container logs.
- Identify exposed ports.
- Inspect Docker Compose projects.
- Start development environments.
- Stop services.
- Restart services.
- Inspect container processes.
- Diagnose common infrastructure problems.

Potential tool interface:

- `docker_list()`
- `docker_inspect(container)`
- `docker_logs(container, lines)`
- `docker_health()`
- `docker_compose_status(project)`
- `docker_compose_start(project)`
- `docker_compose_restart(service)`

Operations should be divided into:

**Read-only**
- Inspect containers.
- Read logs.
- Check health.
- Inspect configuration.

**State-changing**
- Start and stop containers.
- Restart services.
- Rebuild images.
- Modify configuration.

State-changing operations should have appropriate approval controls.

Destructive operations should require explicit confirmation.

## 4.5 Git and change management

Purpose: Understand and manage source-code changes safely.

Capabilities:

- Inspect Git status.
- Inspect branches.
- Review recent commits.
- Examine diffs.
- Identify modified files.
- Identify uncommitted changes.
- Compare branches.
- Identify affected components.
- Review proposed patches.
- Prepare commit messages.
- Check changes against engineering standards.

Potential tool interface:

- `git_status()`
- `git_diff()`
- `git_log()`
- `git_branch()`
- `git_changed_files()`
- `git_review_diff()`

Initially, the operator should not commit or push without explicit developer approval.

It must never silently overwrite or discard existing developer changes.

## 4.6 Testing and verification

Purpose: Establish whether engineering operations have actually succeeded.

Capabilities:

- Identify available test suites.
- Run targeted tests.
- Execute linting.
- Execute TypeScript checks.
- Run builds.
- Inspect test output.
- Identify failures.
- Correlate errors with recent changes.
- Report verification evidence.

Potential tool interface:

- `run_lint(project)`
- `run_typecheck(project)`
- `run_tests(project, filter)`
- `run_build(project)`
- `inspect_test_results(project)`

Verification reports should distinguish:

- Passed.
- Failed.
- Not executed.
- Inconclusive.

The operator must never report a successful build or test suite without observing the actual result.

## 4.7 Engineering intelligence

Purpose: Identify potential problems and improve understanding of existing systems.

Capabilities:

- Identify duplicated code.
- Identify architectural inconsistencies.
- Identify obsolete dependencies.
- Identify potentially unsafe patterns.
- Locate authentication and authorisation boundaries.
- Identify unvalidated inputs.
- Identify missing tests.
- Identify undocumented interfaces.
- Audit implementation against government-standards.

Findings should include source locations and supporting evidence.

The system should distinguish confirmed defects from recommendations and hypotheses.

## 4.8 Controlled implementation

Purpose: Introduce carefully controlled source-code modification capabilities.

This should be introduced after the investigation and navigation capabilities are proven.

Workflow:

1. Developer describes intended change.
2. Operator investigates the existing implementation.
3. Operator identifies affected files.
4. Operator explains dependencies and risks.
5. Operator proposes an implementation plan.
6. Developer approves implementation.
7. Changes are made.
8. Developer reviews the diff.
9. Operator runs relevant verification.
10. Results are reported.
11. Developer approves any commit or deployment.

The operator should be capable of making small, targeted changes without unnecessarily refactoring unrelated code.

---

# 5. Wolfpack engineering skill library

Skills should be small, reusable and independently maintainable.

Initial proposed library:

| Skill | Responsibility |
|---|---|
| `project-discovery` | Understand repository structure |
| `codebase-investigation` | Investigate existing functionality |
| `code-search` | Locate symbols and references |
| `dependency-trace` | Trace imports and dependencies |
| `ide-navigation` | Navigate the developer's IDE |
| `docker-inspector` | Inspect container environments |
| `docker-management` | Manage development services |
| `log-analysis` | Analyse application logs |
| `git-inspector` | Examine source-control state |
| `test-runner` | Execute targeted verification |
| `standards-audit` | Check against government-standards |
| `change-planning` | Prepare implementation plans |
| `change-review` | Review proposed modifications |
| `change-verification` | Verify completed changes |

Each skill should contain:

- Purpose.
- Preconditions.
- Required tools.
- Procedure.
- Constraints.
- Expected output.
- Verification criteria.
- Failure handling.

Skills should reference canonical engineering standards rather than duplicating them.

---

# 6. government-standards integration

## 6.1 Architectural principle

One engineering constitution. Multiple agent runtimes.

The same canonical engineering principles should apply whether the developer uses:

- Google Antigravity.
- OpenClaw.
- Claude Code.
- Other compatible agent frameworks.

## 6.2 Standards structure

Potential repository structure:

```text
government-standards/
├── README.md
├── AGENTS.md
├── standards/
│   ├── security.md
│   ├── verification.md
│   ├── dependencies.md
│   ├── operational-guardrails.md
│   ├── code-quality.md
│   └── human-oversight.md
├── skills/
│   ├── codebase-investigation/
│   │   └── SKILL.md
│   ├── docker-management/
│   │   └── SKILL.md
│   ├── security-review/
│   │   └── SKILL.md
│   └── change-verification/
│       └── SKILL.md
└── adapters/
    ├── antigravity/
    ├── openclaw/
    └── claude-code/
```

This is a proposed structure, not a requirement to reorganise the existing repository wholesale.

## 6.3 OpenClaw integration

Map canonical standards to OpenClaw workspace conventions:

- `AGENTS.md`: Engineering operating instructions.
- `SOUL.md`: Agent identity and behaviour.
- `USER.md`: Developer preferences and context.
- `MEMORY.md`: Persistent operational knowledge.
- `skills/*/SKILL.md`: Specialist engineering capabilities.

OpenClaw-specific files should act as adapters.

The canonical standards should remain authoritative.

Markdown instructions must not be treated as substitutes for enforceable permissions.

---

# 7. Security and permissions architecture

Security must be designed into the operator from the beginning.

## 7.1 Permission levels

### Level 1: Read-only investigation

Automatically permitted within an approved workspace.

- Search source code.
- Read files.
- Inspect Git status.
- Read logs.
- Inspect Docker containers.
- Analyse dependencies.

### Level 2: Non-destructive operations

Permitted through controlled tools.

- Open files in IDE.
- Run approved tests.
- Execute linting.
- Run type checks.
- Run builds.
- Inspect diagnostics.

### Level 3: State-changing operations

Require approval.

- Modify source files.
- Install dependencies.
- Start or stop containers.
- Restart services.
- Modify configuration.
- Create branches.

### Level 4: High-impact operations

Require explicit confirmation and potentially additional safeguards.

- Delete files.
- Reset Git history.
- Force push.
- Remove containers or volumes.
- Modify production infrastructure.
- Deploy applications.
- Change credentials or security configuration.

## 7.2 Enforcement

Implement:

- Filesystem workspace restrictions.
- Shell command allowlists where practical.
- Container isolation.
- Least-privilege execution.
- Explicit approval policies.
- Audit trails.
- Secret-handling controls.
- Separation of development and production environments.

Tool permissions must enforce the rules independently of the LLM.

---

# 8. Interaction model

The operator should accept natural-language requests but execute structured workflows.

Examples:

### Investigation

"Find the authentication middleware and explain how it works."

### Navigation

"Open the publishing component and its associated API route in VS Code."

### Dependency tracing

"Find everywhere this database model is referenced."

### Infrastructure

"Show me the Docker containers associated with this project and identify anything unhealthy."

### Diagnostics

"The application isn't starting. Investigate the logs and identify the likely cause. Don't change anything."

### Standards compliance

"Review this authentication implementation against government-standards."

### Change planning

"I want to change the publishing workflow. Identify all affected components and propose a minimal implementation plan."

### Verification

"Review my uncommitted changes, identify potential problems and run the relevant tests."

The operator should communicate clearly, cite file paths and line numbers, and distinguish facts from assumptions.

---

# 9. Reference operational workflow

A representative end-to-end interaction:

**Developer request:**

"Find where publishing status is changed in this Next.js application. Identify all relevant components and API routes. Open the important files in VS Code. Don't modify anything."

**Operator execution:**

1. Identify the active repository.
2. Inspect its project structure.
3. Identify relevant application packages.
4. Search for publishing-related symbols.
5. Trace references and imports.
6. Identify the UI components.
7. Identify API endpoints.
8. Identify database operations.
9. Verify findings against source code.
10. Open relevant files in VS Code.
11. Present a concise architectural explanation.
12. Report any uncertainties.

**Expected response:**

- What was found.
- Where it lives.
- How the functionality works.
- Which files are most important.
- What dependencies are involved.
- Which files would likely need modification for a proposed change.
- Confirmation that no source files were modified.

---

# 10. Development roadmap

## Phase 0: Research and architecture

Establish feasibility and define the implementation.

Deliverables:

- Review OpenClaw architecture.
- Review its workspace and skill mechanisms.
- Identify supported LLM providers.
- Identify local execution requirements.
- Review security and sandboxing.
- Map government-standards.
- Define Wolfpack skill interfaces.
- Establish permission levels.

## Phase 1: Minimum viable engineering operator

Build a working local proof of concept.

Deliverables:

- OpenClaw installation on macOS.
- One test repository.
- Initial LLM connection.
- government-standards integration.
- Project discovery skill.
- Codebase investigation skill.
- IDE navigation skill.
- Docker inspection skill.
- Read-only source access.
- Basic audit logging.

Acceptance criteria:

The operator can reliably investigate a repository, locate relevant code, open files in VS Code and inspect Docker without modifying source code.

## Phase 2: Code intelligence

Add deterministic code-analysis capabilities.

Deliverables:

- ripgrep integration.
- Git inspection.
- TypeScript compiler API integration.
- LSP navigation.
- Dependency tracing.
- AST-based code inspection.
- More sophisticated investigation workflows.

Acceptance criteria:

The operator can trace a feature across a real application and provide evidence-backed findings.

## Phase 3: Engineering operations

Expand operational capabilities.

Deliverables:

- Docker Compose management.
- Log analysis.
- Test execution.
- Linting.
- Type checking.
- Build verification.
- Standards auditing.
- Improved diagnostic reporting.

Acceptance criteria:

The operator can investigate common development problems and verify solutions.

## Phase 4: Controlled code modification

Introduce carefully governed implementation.

Deliverables:

- Change planning.
- Proposed patches.
- Developer approval.
- Diff inspection.
- Targeted modifications.
- Automated verification.
- Commit preparation.

Acceptance criteria:

The operator can implement small, well-defined changes without modifying unrelated code and can provide evidence of successful verification.

## Phase 5: Multi-project and multi-runtime ecosystem

Make the architecture reusable.

Deliverables:

- Multiple repository support.
- Reusable Wolfpack skill library.
- Antigravity adapter.
- Claude Code adapter.
- OpenClaw adapter.
- Shared standards versioning.
- Centralised skill distribution.
- Consistent operational policies.

Acceptance criteria:

Different agent runtimes can consume the same canonical engineering standards and reusable workflows.

---

# 11. Technical decisions to investigate

These should be research tasks before committing to implementation choices.

1. Should OpenClaw run directly on the developer's Mac or inside a dedicated Docker environment?
2. What is the safest way to expose the host filesystem and IDE?
3. Should IDE navigation use the VS Code CLI initially, with LSP integration later?
4. Which TypeScript compiler APIs and AST tooling provide the greatest value?
5. How should Wolfpack skills be packaged and distributed?
6. How should OpenClaw load version-controlled engineering standards?
7. Which local LLM provides sufficient reasoning at acceptable latency and cost?
8. Which operations should be native OpenClaw tools versus dedicated MCP servers?
9. How should tool execution be audited?
10. How should multiple repositories and concurrent projects be isolated?

Avoid premature abstraction. Prove the initial workflow before building a comprehensive framework.

---

# 12. Success criteria

The project should ultimately demonstrate that:

- A developer can ask where particular functionality lives and receive accurate, evidence-backed answers.
- The operator can navigate directly to relevant source code.
- The operator understands project dependencies and relationships.
- Docker environments can be inspected and managed safely.
- Development diagnostics can be performed without manual command-line work.
- Engineering standards are applied consistently.
- Consequential operations require appropriate human approval.
- Changes can be verified rather than merely asserted.
- The system remains useful with modest LLMs.
- The same engineering constitution can be used across multiple agent runtimes.

## 13. Long-term vision

Wolfpack Engineering Operator should become a reusable precision engineering layer that sits between developers, AI models, development environments and software infrastructure.

It should make agentic software engineering more disciplined, observable and controllable.

It is not primarily about generating more code.

It is about making developers significantly more effective at understanding and changing existing software.

**The LLM is replaceable. The engineering constitution is not.**

**The agent does the legwork. The developer remains the engineer.**
