# ParseLiveQuery-Android — Project Context Hub

## Project Overview

Parse LiveQuery Client for Android. Java Android library (`ParseLiveQuery` module, namespace `com.parse.livequery`) that subscribes to `ParseQuery` over WebSocket (OkHttp3) and dispatches realtime events (CREATE/UPDATE/ENTER/LEAVE/DELETE). 100% Java, no Kotlin/Compose. Core classes: `ParseLiveQueryClient` (interface + Factory), `ParseLiveQueryClientImpl`, `Subscription`/`SubscriptionHandling`, `ClientOperation` family, `WebSocketClient` + `OkHttp3SocketClientFactory`. Tests: Robolectric + JUnit4 + Mockito under `ParseLiveQuery/src/test`.

## Setup & Dev Commands

- Build: `./gradlew :ParseLiveQuery:assembleDebug --no-daemon` (full gate: `./gradlew --no-daemon clean :ParseLiveQuery:testDebugUnitTest :ParseLiveQuery:createDebugUnitTestCoverageReport`)
- Test: `./gradlew :ParseLiveQuery:testDebugUnitTest --no-daemon` (fast loop); CI gate adds `clean` plus `createDebugUnitTestCoverageReport` (JDK 17)
- Lint: `./gradlew spotlessCheck --no-daemon`
- Dev: N/A (library — no dev server; verify via unit tests)

## Actionable Guardrails (Do's & Don'ts)

- **Don't** start any task from the Orchestrator text alone.
  -> **Do** read `AGENTS.md` first, then `DECISIONS.md`, `docs/architecture.md`, `docs/data_model.md`, and `docs/conventions.md` before planning (`DESIGN.md` is absent here — library with no UI surface, skipped gracefully).

- **Don't** bypass the reconnect backoff (`scheduleReconnect`/`cancelPendingReconnect`) or call `new Date()`/direct clocks in business logic.
  -> **Do** route time via injectable `Clock` and keep reconnect discipline (see `docs/conventions.md`).
- **Don't** mutate subscription state without thread-safe handling (`ConcurrentHashMap`-backed subscriptions).
  -> **Do** keep subscribe/unsubscribe paths synchronized as in `ParseLiveQueryClientImpl`.
- **Don't** read `context-reports/` markdown files yourself.
  -> **Do** generate them using the MCP server — context reports via `custom_context_read_source_files`, tree reports via `custom_context_create_tree_report` ("create a tree of the project") — and hand the file path to the Manager.
- **Don't** execute Git commands like `git add`, `git commit`, or `git mv` autonomously or try to guess when to stage code.
  -> **Do** execute Git commands ONLY when explicitly instructed by an Orchestrator task block. Otherwise, rely on the `custom_context_stage_and_inject_diff` MCP tool.
  -> **Exception:** `git mv` is permitted autonomously for moving task files between Kanban directories.
- **Don't** guess blindly when facing complex bugs, deadlocks, or silent timeouts.
  -> **Do** utilize the `debug-instrumentation` skill to inject strategic logs and trace the runtime execution path.
- **Don't** write bash scripts without strict mode or mask errors with `2>/dev/null` on data commands.
  -> **Do** follow the Defensive Shell Protocol: `set -euo pipefail`, ban error masking, sidecar isolation for Docker backups. See `docs/conventions.md`.
- **Don't** perform financial mutations without snapshotting the prior state or allow nulls in monetary aggregations.
  -> **Do** follow the Universal Financial Ledger Standard: snapshot-on-write, `$ifNull` precedence, discrepancy alerting, deep config merging. See `docs/conventions.md`.
- **Don't** leave task numbers in visible prompt prose, section headings, or skill instructions.
  -> **Do** keep task-number references in code comments, CHANGELOG entries, task files, history archives, and HTML comments only. See `docs/conventions.md`.
- **Don't** carry over assumptions, partial results, or architectural hypotheses from a previous task.
  -> **Do** flush context and treat every task as contextually independent (Buffer Isolation directive in validation-phase).
- **Don't** execute raw, informal, or non-English prompts directly.
  -> **Do** load the `prompt-refactor` skill to translate and expand the intent into an elite English spec first. (Note: If you receive a standard XML task block, skip this and execute normally).
- **Don't** attempt to resolve cross-disciplinary ambiguity within a single persona.
  -> **Do** trigger the Multi-Agent Brainstorming Loop if the Manager explicitly requests brainstorming or a task exhibits cross-disciplinary ambiguity. Interpret the `<brainstorming_session>` results in backlog tasks as non-functional guidelines that govern execution.
- **Don't** stage blindly with `git add -A .` or leave shared-file hunks mixed across tasks.
  -> **Do** pass an explicit `modified_files` list to `custom_context_stage_and_inject_diff`; for shared files unstage foreign hunks via `custom_context_unstage_files`, redo hunk surgery, then re-stage with `skip_add=True`. `git commit`/`checkout`/`push` stay forbidden everywhere.
- **Don't** keep deprecated `Manager Decisions` / `Admin Decision` sections in AGENTS.md or active task files.
  -> **Do** purge deprecated decision sections when found and record the purge; never recreate them.
- **Don't** silently alter slice architecture or domain invariants without updating the sibling README.md and appending a dated ADR to DECISIONS.md.
  -> **Do** inspect sibling README.md and DECISIONS.md before modifying code, and keep them in sync with implementation changes.

## Documentation Sync Rules

When modifying this repository, you must keep these files synchronized:

1. Active task file in `tasks/` (single source of truth for current work items)
2. `CHANGELOG.md` (Keep a Changelog format)
3. `DESIGN.md` (absent — library with no UI; skipped per Absent-File Policy)
4. `docs/conventions.md` (syntax rules, datetime standard, SOLID guidelines)
5. Relevant `SKILL.md` files (if structural patterns were altered)

## 🛑 GATEKEEPER VALIDATION (HALT PROTOCOL)

You (the Hands) are the final gatekeeper. Before executing any implementation task, you MUST evaluate the Orchestrator's instructions against this file and any referenced specs (`docs/architecture.md`, `docs/data_model.md`, etc.). If the instructions violate project rules, ignore them. HALT immediately and output a `⚠️ RULE VIOLATION WARNING` back to the Manager explaining exactly what the Orchestrator got wrong, forcing it to self-correct.

## 🛑 CORE FILE LOCATIONS

You MUST strictly adhere to these exact paths. Do not create duplicates elsewhere:

- **Global Rules:** `AGENTS.md` (Root)
- **Decisions:** `DECISIONS.md` (Root ADR log)
- **UI/UX Specs:** `DESIGN.md` (absent — no UI surface in this library; skipped gracefully)
- **Agent Skills:** `.opencode/skills/<skill-name>/SKILL.md` (Local workspace — optional; only include if project utilizes OpenCode)
- **Active Tasks:** `tasks/backlog/<task-number>-<name>.md` (backlog), `tasks/in-progress/`, `tasks/qa/`, `tasks/completed/`, `tasks/archive/`
- **Conventions:** `docs/conventions.md`
- **Architecture:** `docs/architecture.md`
- **Data Model:** `docs/data_model.md`

## 🛑 SKILL LOADING RULES

You MUST follow these skill loading rules in every session:

- **Kanban Lifecycle Skill:** Before creating, linting, bundling, or archiving task files, you MUST load the `kanban-lifecycle` skill using the `skill` tool to ensure correct template format and lifecycle transitions.
- **Project Skills:** Before implementing any task, scan for a stack-specific blueprint skill and record an explicit skip when none matches. Marker scan list: `build.gradle`, `ParseLiveQuery/build.gradle`, `settings.gradle`. Matched skills: none. Reason: 100% Java 8 library with no Kotlin, no Compose, no DI framework, and no database, while the only Android blueprint mandates Compose, MVI, Hilt, and SQLDelight. Never load a non-matching blueprint to satisfy this rule. Re-evaluate only if Kotlin or Compose is introduced.

## 🛑 CONTEXT BOOTSTRAPPING

At the start of every task, you MUST call `search_memory` or `list_namespaces` to load any hidden project quirks relevant to your domain before implementing.

## 🛑 MANDATORY END-OF-TASK SEQUENCE

When finishing a task, you MUST execute these exact steps in order:

1. **Update Changelog:** You MUST insert a formal entry into CHANGELOG.md logging your modifications.
2. **Write your Summary:** Manually write your architectural reasoning, local TODO checks, and execution notes into the active `tasks/XX-task.md` file under "Execution Log & Reasoning".
3. **QA Transition (single atomic tool call):** Call `custom_context_qa_transition` with the `tasks/in-progress/` path plus the full explicit `modified_files` array. It moves the task file to `tasks/qa/`, rewrites the `**File:**` header, stages the listed files, and injects the factual git diff in one operation. Do not run `git mv` or `git add` yourself for this transition.
4. **Chain the review turn, never relay it:** Invoke the next review turn directly with `brain_turn` under the active session id. Chain QA first when the diff touches logic, build configuration, dependency resolution, or persisted state, then Code Reviewer. Documentation-only diffs go straight to Code Reviewer. The Manager never copies or forwards task text. No commit exists at this stage: `custom_context_commit_and_clean_task` runs ONLY after the Manager says "Approved for closure" or "Close task".
5. **Report once:** Output the single line "Task implemented, reasoning logged, Git diff injected, and QA/review chained via `brain_turn`." and stop. Never ask the Manager to copy a task file back for review.

## 🛑 LITE MODE PROTOCOL (`<lite_mode_protocol>`)

When eligible (single-file, no security/financial impact, obvious simplicity), the full 9-step production line can be bypassed with a `[LITE]` justification in the task's `## Execution Log & Reasoning` section. Escalation to Full Mode is mandatory if hidden complexity is discovered. Lite-eligible changes still run Seat Check + verification; login/auth, money, and security-surface changes are never Lite.

## 🛑 BUFFER ISOLATION

Treat every task as contextually independent: flush working execution assumptions between tasks; do not carry over hypotheses or partial results. Session threads persist under the active session ID until sprint completion — flushing covers working assumptions only.

## Living Folder Docs

Before editing code inside any component directory, inspect sibling `README.md` and `DECISIONS.md`; update them in the same task when contracts or decisions change. Primary source files carry a top-line sibling-docs pointer.
