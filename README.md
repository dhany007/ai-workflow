# AI Workflow

This repository stores Codex custom agents, skills, notes, and supporting scripts for AI-assisted development workflows.

## Install on Another Laptop

Install Python 3.9+, Git, Node.js, and a Codex CLI version that supports `codex plugin`. Ensure `python` (or `python3`), `git`, `node`, and `codex` are on your terminal's PATH. Clone this repository, then run from its root:

```bash
python scripts/install.py
```

On Linux/macOS/WSL, use `python3 scripts/install.py` if Python is named `python3`. No Python packages or `make` are required. The command installs all repository skills, custom agents, and notes into `$CODEX_HOME` or, when unset, your user's `~/.codex`. It also registers the official [Ponytail marketplace](https://github.com/DietrichGebert/ponytail) and installs/enables its plugin through Codex CLI. Network access is needed to download Ponytail. On Windows, run in PowerShell for Windows Codex; run inside WSL only to install into WSL's separate Codex home.

The installer preserves unrelated files and `.system` skills. Before replacing different files with repository versions, it saves the previous files under `<Codex home>/backups/ai-workflow-<timestamp>-<unique suffix>/`. Identical files are skipped. An installed and enabled Ponytail is left at its current version. You can rerun after a failure; partial installation is reported rather than claimed as complete. Plugin configuration is managed by Codex CLI, separate from workflow file backups.

Preview local file changes without writes or plugin commands:

```bash
python scripts/install.py --dry-run
```

After installation, restart Codex and start a new chat. For Ponytail's automatic lifecycle hooks, open `/hooks` in Codex CLI and review/trust the plugin's hooks as described in [Ponytail's installation guide](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md). The installer does not automatically approve hooks. The embedded Ponytail principles in `coding-standard`, `tdd-workflow`, and `review-feature` work when those skills are used, even without hooks.

To check the installer offline:

```bash
python -m unittest discover -s scripts -p test_install.py
```

## Project Structure

```text
.
├── agents/
│   ├── architect.toml
│   ├── code-reviewer.toml
│   └── stack-reviewer.toml
├── notes/
├── scripts/
│   ├── sync-agents-from-codex.sh
│   ├── install.py
│   ├── test_install.py
│   └── sync-from-codex.sh
└── skills/
    ├── accessibility/
    ├── api-contract-review/
    ├── coding-standard/
    ├── commit/
    ├── data-reconciliation/
    ├── database-migrations/
    ├── deployment-runbook/
    ├── docker-compose-ops/
    ├── effective-python/
    ├── env-config-management/
    ├── error-handling/
    ├── figma-to-code/
    ├── frontend-build-resolver/
    ├── frontend-design-system/
    ├── g6-fleet/
    ├── go-build-resolver/
    ├── go-lint-workflow/
    ├── go-patterns/
    ├── java-build-resolver/
    ├── java-legacy-discovery/
    ├── java-legacy-extraction/
    ├── java-migration-mapping/
    ├── java-patterns/
    ├── mysql-patterns/
    ├── observability-check/
    ├── php-build-resolver/
    ├── php-lint-workflow/
    ├── php-patterns/
    ├── php-testing/
    ├── postgres-patterns/
    ├── pr-summary/
    ├── prompt-optimizer/
    ├── production-readiness-audit/
    ├── python-lint-workflow/
    ├── python-patterns/
    ├── python-testing/
    ├── react-patterns/
    ├── react-performance/
    ├── react-native-patterns/
    ├── react-testing/
    ├── review-feature/
    ├── review-pr/
    ├── review-pr-followup/
    ├── rust-build-resolver/
    ├── rust-lint-workflow/
    ├── rust-patterns/
    ├── security-review/
    ├── six-hats-codex/
    ├── solve-conflict-pr/
    ├── tdd-workflow/
    ├── tech-plan/
    └── typescript-patterns/
```

## Skills

Available skills in the `skills/` directory:

- `accessibility`: applies practical web accessibility guidance for semantic HTML, keyboard and focus behavior, forms, ARIA, color and contrast, dynamic UI, WCAG-aligned behavior, and testable UI outcomes.
- `api-contract-review`: reviews backend API compatibility for endpoints, request and response shapes, status codes, error models, validation, auth or tenant boundaries, pagination, versioning, generated contracts, and contract tests.
- `coding-standard`: applies shared Go, Rust, and Python maintainability guidance, repository conventions, and toolchain setup; use language-specific skills for focused patterns, testing, linting, and build work.
- `data-reconciliation`: compares source and target data for migrations, backfills, imports, exports, rewrites, ETL, and synchronization using counts, identity mapping, financial or quantity checks, deterministic sampling, and explicit mismatch classification.
- `database-migrations`: applies production-safe migration practices for PostgreSQL, MySQL/MariaDB, and common ORM migration tools, including rollout, rollback, backfills, indexes, constraints, and zero-downtime changes.
- `deployment-runbook`: creates and reviews human-followable deployment runbooks with prerequisites, environment preparation, deploy and restart commands, validation, rollback, troubleshooting, and handoff guidance.
- `docker-compose-ops`: operates and troubleshoots Docker Compose stacks through entrypoint discovery, scoped startup, service health, logs, rebuilds, dependencies, ports, volumes, and safe database or cache handling.
- `effective-python`: applies deeper Python idiom and design judgment for API clarity, data modeling, iteration, resource lifecycle, exceptions, typing, protocols, object design, imports, async, performance tradeoffs, and maintainability.
- `env-config-management`: designs and reviews environment configuration, structured config files, `.env` handling, secrets, defaults, startup validation, and local/staging/production separation.
- `error-handling`: reviews and designs backend error behavior for validation, auth, database, external service, timeout, retry, worker, transaction, and observable failure paths.
- `figma-to-code`: implements one or more Figma nodes or frames for a feature in the current web project through Figma inspection, repository-native reuse, an approval-required responsive implementation plan, and visual validation per frame.
- `frontend-build-resolver`: diagnoses and fixes scoped frontend lint, typecheck, test, dev-server, build, bundler, SSR/hydration, CSS pipeline, and framework validation failures without broad dependency or config churn.
- `frontend-design-system`: applies design-system engineering guidance for reusable UI primitives, tokens, variants, theming, responsive behavior, component documentation, and accessible shared components.
- `g6-fleet`: coordinates an explicitly requested, single-level GPT-6 Luna implementation fleet; the main thread plans, dispatches, integrates, and reviews.
- `go-build-resolver`: diagnoses and fixes scoped Go build, test, vet, module, lint, compile, and `golangci-lint` failures without broad unrelated refactors.
- `go-lint-workflow`: runs and interprets scoped Go linting with `golangci-lint`, `go vet`, and `go fmt`, including `mnd`, `lll`, complexity, and test-file judgment while separating new issues from existing baseline debt.
- `go-patterns`: applies idiomatic Go backend patterns for error handling, context propagation, interfaces, packages, dependency injection, concurrency, testing, and performance tradeoffs.
- `java-build-resolver`: diagnoses and fixes scoped Java compile, test, Maven/Gradle, dependency, profile, resource-filtering, WAR packaging, plugin, and classpath failures while proving whether tests actually ran.
- `java-legacy-discovery`: reconstructs source-linked business rules and end-to-end runtime behavior from legacy Spring MVC, service, MyBatis, JSP, SQL, scheduler, cache, and integration paths.
- `java-legacy-extraction`: creates an evidence-backed inventory of legacy Java modules, entry points, call paths, data access, UI actions, jobs, configuration variants, and cross-cutting behavior.
- `java-migration-mapping`: maps classified legacy Java behavior, APIs, data, transactions, jobs, and integrations to a target architecture with parity decisions, validation, reconciliation, and rollout criteria.
- `java-patterns`: applies maintainable, version-aware Java patterns for Java 8+, Spring MVC/Spring Boot, Maven/Gradle, MyBatis/JPA, servlet applications, transactions, errors, resources, concurrency, and testing.
- `mysql-patterns`: applies MySQL and MariaDB production patterns for schema design, migrations, indexes, query performance, transactions, locks, replicas, connection pools, and operational validation.
- `observability-check`: reviews backend logging, metrics, tracing, error context, cardinality, dashboard or alert hooks, and PII or secret leakage risks for operationally important changes.
- `php-build-resolver`: Diagnose and fix PHP runtime, Composer dependency, autoload, framework bootstrap and failing PHP test or CI errors with minimal changes.
- `php-lint-workflow`: Run scoped PHP syntax, formatting and static analysis checks with project tools such as Pint, PHPCS, PHP-CS-Fixer, PHPStan, Larastan or Psalm.
- `php-patterns`: Apply idiomatic PHP design when implementing, reviewing, or refactoring PHP services, controllers, jobs, and libraries.
- `php-testing`: Design, write and run PHP unit, integration and feature tests with PHPUnit, Pest or the existing framework test harness.
- `postgres-patterns`: applies PostgreSQL and Supabase production patterns for schema design, migrations, indexes, query plans, keyset pagination, JSONB, full-text search, transactions, locks, RLS, replicas, and security.
- `commit` drafts concise `type(module): short description` messages from staged changes and creates local commits on request.
- `pr-summary`: generates a ready-to-paste pull request title and body from local branch or worktree changes, including JIRA/context/release notes when provided.
- `prompt-optimizer`: rewrites an explicitly provided rough software request into a scoped, copy-ready Codex prompt using relevant skills and repository conventions; it does not execute the task.
- `production-readiness-audit`: audits build evidence, runtime health, security, data safety, observability, performance, deployment, rollback, and documentation before staging, stakeholder testing, or production cutover.
- `python-lint-workflow`: runs and interprets Python linting, formatting, import, type-checking, packaging, pre-commit, tox/nox, and CI validation failures while separating new issues from baseline debt.
- `python-patterns`: applies idiomatic Python backend and application patterns for typing, API boundaries, error handling, data modeling, package organization, dependency management, async/concurrency, testing patterns, tooling, performance tradeoffs, and anti-patterns.
- `python-testing`: applies practical Python testing strategy for pytest or repository-standard tests, RED/GREEN when appropriate, fixtures, mocks/fakes, async tests, coverage, deterministic state, and scoped validation.
- `react-patterns`: applies practical React web patterns for React DOM, hooks, forms, browser data flow, and server/client boundaries.
- `react-performance`: reviews React and Next.js performance issues such as waterfalls, bundle size, hydration scope, server/client boundaries, render cascades, long lists, layout stability, and interaction responsiveness.
- `react-native-patterns`: guides Expo and bare React Native implementation, native platform behavior, accessibility, native integrations, testing, Metro, and Android/iOS validation.
- `react-testing`: applies behavior-focused React DOM testing strategy for web components, hooks, pages, forms, async UI, network interactions, and browser user flows.
- `review-feature`: reviews local feature work before a PR exists and automatically delegates non-trivial, stack-specific, or architecture-sensitive analysis to read-only custom agents when available.
- `review-pr`: performs first-pass GitHub pull request reviews and automatically coordinates `code-reviewer`, per-stack `stack-reviewer` instances, and conditional `architect` analysis before consolidating findings.
- `review-pr-followup`: re-reviews a GitHub pull request after the author pushes updates, then verifies whether prior findings are resolved, partially resolved, unresolved, regressed, or need clarification.
- `rust-build-resolver`: diagnoses and fixes scoped Rust `cargo check`, build, test, clippy, dependency, feature, lifetime, borrow-checker, and `Cargo.toml` failures without broad unrelated refactors.
- `rust-lint-workflow`: runs and interprets scoped Rust validation with `cargo fmt`, `cargo check`, `cargo clippy`, and tests, while separating new warnings from existing workspace debt.
- `rust-patterns`: applies idiomatic Rust backend patterns for ownership, borrowing, errors, enums, traits, modules, async/concurrency, unsafe boundaries, testing, and performance tradeoffs.
- `security-review`: reviews application security risks for authentication, authorization, tenant boundaries, input/output handling, XSS, CSRF, injection, secrets, sessions, cookies, files, webhooks, third-party integrations, logging, and sensitive data.
- `six-hats-codex`: runs an explicitly requested, multi-agent decision analysis that separates facts, intuition, benefits, risks, alternatives, and synthesis; it stops before implementation.
- `solve-conflict-pr`: resolves GitHub pull request merge conflicts by reproducing the conflict locally, preserving behavior from both sides, and running focused validation.
- `tdd-workflow`: implements backend Go or Rust features, fixes, and refactors with a RED/GREEN/refactor test-driven workflow, using language-specific patterns, error handling guidance, lint workflows, and build resolvers during implementation and validation.
- `tech-plan`: creates backend-only technical implementation plans before coding and conditionally consults `architect` for material boundary, contract, data, migration, integration, deployment, or legacy-rewrite decisions.
- `typescript-patterns`: applies practical TypeScript type-design patterns for strict-mode-aware code, narrowing, unions, generics, API boundaries, React props, async behavior, generated clients, and maintainable TS/TSX.

Each skill lives in its own directory and should include at least a `SKILL.md` file.

## Custom Agents

Custom agents in `agents/` are Codex-native, read-only specialist roles:

- `code-reviewer`: reviews language-neutral correctness, regressions, security, contracts, data safety, and missing tests using a strict evidence gate.
- `stack-reviewer`: reviews one assigned Go, Rust, Java, Python, React/TypeScript, or React Native stack using the matching skill lane and repository tooling.
- `architect`: analyzes repository-aware boundaries, data flow, contracts, migrations, rewrites, trade-offs, and implementation sequencing without editing code.

The main Codex thread remains the orchestrator. It chooses agents through `review-pr`, `review-feature`, or `tech-plan`, verifies their evidence, removes duplicate findings, and owns the final output. Agent files omit a fixed model so they inherit the active parent configuration, and all three enforce `sandbox_mode = "read-only"`.

## Notes

Project notes are stored in `notes/`. `codex-skills-flow.md` summarizes skill routing and `codex-agents-flow.md` documents custom-agent orchestration, stack selection, evidence rules, and growth criteria. Notes are synced from `~/.codex/notes` by the skill-and-note sync script.

## Suggested Workflow

For day-to-day usage, the intended flow is:

```text
tech-plan
  -> implement this feature
  -> review-feature
  -> pr-summary
  -> review-pr
  -> review-pr-followup
```

Review and planning skills delegate automatically when subagents are available:

```text
review-pr / review-feature
  -> code-reviewer for non-trivial review
  -> one stack-reviewer per changed stack
  -> architect only for material architecture changes
  -> main Codex verifies and consolidates findings

tech-plan
  -> architect only when architecture analysis materially improves the plan
  -> main Codex writes the planning artifact
```

The short prompt remains sufficient:

```text
review-pr https://github.com/owner/repo/pull/123
```

For Go and Rust backend implementation, the `implement this feature` step is handled by `tdd-workflow`, with `coding-standard`, language patterns, and scoped lint workflows applied as needed:

```text
tdd-workflow
  -> coding-standard
     -> go-patterns / rust-patterns
     -> go-lint-workflow / rust-lint-workflow
     -> go-build-resolver / rust-build-resolver
  -> error-handling
```

For a legacy Java rewrite such as 6HC, extract and understand evidence before mapping it to the target architecture:

```text
java-legacy-extraction
  -> java-legacy-discovery
  -> java-migration-mapping
  -> target implementation skills
```

When the task changes or validates Java itself, use:

```text
java-patterns
  -> java-build-resolver when validation fails
```

For Python implementation and review, use `coding-standard` with the Python-focused skills:

```text
coding-standard
  -> python-patterns
  -> effective-python
  -> python-testing
  -> python-lint-workflow
  -> error-handling
```

For React frontend implementation and review, use the React-focused skills:

```text
react-patterns
  -> frontend-design-system
  -> typescript-patterns
  -> accessibility
  -> react-testing
  -> react-performance
  -> frontend-build-resolver
```

For React Native implementation and review, use the native-focused lane:

```text
react-native-patterns
  -> typescript-patterns when using TypeScript
  -> focused component/device tests from the repository's existing tooling
  -> project-configured Metro and native build checks when relevant
```

For an approved implementation from one or more supplied Figma nodes or frames, use:

```text
figma-to-code
  -> figma:figma-design-to-code
  -> repository inspection and approval-required plan
  -> approved implementation and Playwright visual comparison
```

For operational handoff and release readiness, use:

```text
env-config-management
  -> docker-compose-ops
  -> data-reconciliation when data moved or changed shape
  -> deployment-runbook
  -> production-readiness-audit
```

For a consequential or hard-to-reverse decision that needs independent perspectives, invoke `$six-hats-codex`. It returns a decision brief and does not implement or apply a proposed change.

Use `solve-conflict-pr` whenever a PR branch cannot be merged cleanly into its target branch.

Use focused skills directly when the task is centered on one layer:

- `go-patterns`, `rust-patterns`, or `python-patterns` for idiomatic design and implementation guidance.
- `java-legacy-extraction` for a source-linked inventory of a large or unfamiliar Java application before interpretation.
- `java-legacy-discovery` for reconstructing business rules, runtime variants, failures, transactions, and side effects from legacy Java evidence.
- `java-migration-mapping` for Java-to-target parity matrices, source-to-target data mapping, validation, reconciliation, and cutover planning.
- `java-patterns` for version-aware Java and Spring implementation or review.
- `java-build-resolver` when Java compile, test, Maven/Gradle, profile, dependency, WAR, or classpath validation fails.
- `effective-python` for deeper Python API, object design, typing, resource lifecycle, and maintainability refinement.
- `python-testing` for Python test strategy, fixtures, mocks/fakes, async tests, RED/GREEN loops, and coverage guidance.
- `python-lint-workflow` for Ruff, Black, mypy, Pyright, import/package issues, pre-commit hooks, tox/nox, and Python CI validation.
- `react-patterns` for React DOM components, hooks, state, forms, browser data flow, and frontend composition.
- `react-native-patterns` for Expo or bare React Native screens, native accessibility, platform behavior, native dependencies, tests, Metro, and Android/iOS builds.
- `frontend-design-system` for reusable UI primitives, tokens, variants, theming, visual states, responsive behavior, and Storybook-style documentation.
- `typescript-patterns` for TypeScript type design, narrowing, API boundaries, React props, generics, async modeling, and safe TS/TSX refactors.
- `accessibility` for semantic HTML, keyboard access, focus management, labels, ARIA, contrast, dynamic UI behavior, and WCAG-aligned review.
- `react-testing` for React Testing Library, Vitest/Jest, MSW, accessibility assertions, and E2E/component-test boundaries.
- `react-performance` for React/Next.js waterfalls, bundles, hydration, rendering, and interaction performance.
- `frontend-build-resolver` when frontend lint, typecheck, test, build, bundler, SSR/hydration, CSS, or dev-server validation fails.
- `go-lint-workflow` or `rust-lint-workflow` for scoped formatting, linting, and validation.
- `go-build-resolver` or `rust-build-resolver` when validation fails and needs a minimal fix.
- `api-contract-review` when client-observable API behavior changes.
- `database-migrations`, `postgres-patterns`, or `mysql-patterns` for schema, query, transaction, and rollout work.
- `data-reconciliation` when migrated, imported, backfilled, rewritten, or synchronized data must be proven equivalent beyond row counts.
- `env-config-management` for environment variables, structured configuration, defaults, secrets, startup validation, and environment drift.
- `docker-compose-ops` for Compose startup, health, logs, rebuilds, dependencies, ports, volumes, databases, and local stack troubleshooting.
- `deployment-runbook` for repeatable deployment, restart, validation, rollback, troubleshooting, and operational handoff instructions.
- `production-readiness-audit` for an evidence-backed readiness decision before staging, stakeholder testing, or production cutover.
- `error-handling` when failure behavior, retries, timeouts, transactions, or API errors change.
- `observability-check` when a change affects production debugging, logging, metrics, tracing, alerts, workers, external calls, or critical flows.
- `security-review` when authentication, authorization, tenant isolation, user input, rendering, secrets, sessions, webhooks, files, third-party integrations, logging, or sensitive data changes.

## Skill Triggers

Each skill can be invoked explicitly by name, for example:

```text
/tech-plan
/tdd-workflow
/coding-standard
/accessibility
/api-contract-review
/data-reconciliation
/database-migrations
/deployment-runbook
/docker-compose-ops
/env-config-management
/error-handling
/figma-to-code
/frontend-build-resolver
/frontend-design-system
/go-patterns
/go-lint-workflow
/go-build-resolver
/java-legacy-extraction
/java-legacy-discovery
/java-migration-mapping
/java-patterns
/java-build-resolver
/mysql-patterns
/observability-check
/php-build-resolver
/php-lint-workflow
/php-patterns
/php-testing
/postgres-patterns
/production-readiness-audit
/python-patterns
/effective-python
/python-testing
/python-lint-workflow
/react-patterns
/react-testing
/react-performance
/typescript-patterns
/rust-patterns
/rust-lint-workflow
/rust-build-resolver
/security-review
/review-feature
/pr-summary
/review-pr
/review-pr-followup
/solve-conflict-pr
```

Codex can also invoke skills implicitly when the user request matches the skill description.

## Sync from Local Codex

Use `make sync` to copy skills, custom agents, and notes from `~/.codex` into this project:

```bash
make sync
```

The underlying scripts remain independently usable. Sync skills and notes with:

```bash
scripts/sync-from-codex.sh
```

Sync custom agents with:

```bash
scripts/sync-agents-from-codex.sh
```

By default, the scripts:

- reads from `~/.codex/skills`;
- copies into `./skills`;
- reads standalone custom-agent TOML files from `~/.codex/agents`;
- copies them into `./agents`;
- reads notes from `~/.codex/notes`;
- copies notes into `./notes`;
- copies user skills only;
- skips the `.system` directory;
- does not delete extra files in the target directory.

### Dry Run

Preview changes without writing files:

```bash
scripts/sync-from-codex.sh --dry-run
```

Or:

```bash
make dry-run
```

### Sync Specific Skills

```bash
scripts/sync-from-codex.sh review-pr tech-plan
```

Or:

```bash
make sync-skills SKILLS="review-pr tech-plan"
```

### Sync Agents Only

```bash
scripts/sync-agents-from-codex.sh
```

Or:

```bash
make sync-agents
```

### Include System Skills

To also copy `.system` skills:

```bash
scripts/sync-from-codex.sh --include-system
```

### Skip Notes

If you only want to sync skills:

```bash
scripts/sync-from-codex.sh --skip-notes
```

### Sync Notes Only

If you only want to sync notes:

```bash
scripts/sync-from-codex.sh --notes-only
```

Or:

```bash
make sync-notes
```

### Make Targets

```text
make help
make sync
make dry-run
make sync-skills SKILLS="review-pr tech-plan"
make sync-agents
make sync-notes
make sync-system
make sync-delete
make validate
```

### Mirror Target with Source

Use the matching `--delete` option when a target should mirror its source and obsolete files should be removed:

```bash
scripts/sync-from-codex.sh --delete
scripts/sync-agents-from-codex.sh --delete
```

Use this option carefully because it can delete files inside the corresponding target directory.

## Script Options

```text
Usage: scripts/sync-from-codex.sh [options] [skill ...]

Options:
  --source DIR       Source skills directory (default: ~/.codex/skills)
  --target DIR       Target skills directory (default: ./skills)
  --notes-source DIR Source notes directory (default: ~/.codex/notes)
  --notes-target DIR Target notes directory (default: ./notes)
  --skip-notes       Do not sync notes
  --notes-only       Sync notes without syncing skills
  --include-system   Also copy .system skills
  --delete           Delete target files that no longer exist in source
  -n, --dry-run      Show what would be copied without changing files
  -h, --help         Show help
```

```text
Usage: scripts/sync-agents-from-codex.sh [options]

Options:
  --source DIR  Source agents directory (default: ~/.codex/agents)
  --target DIR  Target agents directory (default: ./agents)
  --delete      Delete target TOML files that no longer exist in source
  -n, --dry-run Show what would be copied without changing files
  -h, --help    Show help
```

## Development Notes

- Do not edit `.system` unless this project intentionally needs to store system skills.
- Run `scripts/sync-from-codex.sh --dry-run` before large syncs.
- After changing a shell script, validate syntax with:

```bash
bash -n scripts/sync-from-codex.sh
bash -n scripts/sync-agents-from-codex.sh
```
