# Decisions

> History is append-only. ADR-001 through ADR-006 were removed in error during the 2026-11-29 governance pass and reinstated verbatim. New entries continue from ADR-007.

## [2026-10-10] ADR-001: Initial Slice Baseline

- **Context:** Baseline documentation initialized via init-folder-docs during Phase 0.
- **Decision:** Adopting Living Folder Docs standard for this component.
- **Consequences:** All future structural or contract changes must be recorded here.
- **Rollback:** N/A (baseline adoption).

## [2026-10-10] ADR-002: Preserve OkHttp transport + Java-only surface

- **Context:** Discovery found 100% Java with OkHttp 5.4.0 transport and Parse SDK 4.4.0; god nodes cluster on `OkHttp3SocketClientFactory` open/send/close.
- **Decision:** Keep OkHttp transport SPI (`WebSocketClient`/`WebSocketClientFactory`) and Java-only public API; no Kotlin/Compose migration in Phase 0.
- **Consequences:** Stack skill runs in Java-compat mode; transport swaps stay behind the factory interface.
- **Rollback:** Revisit if minSdk or OkHttp major forces migration; record new ADR.

## [2026-10-10] ADR-003: Fork-ahead changelog (upstream comparison)

- **Context:** `upstream/master..origin/master` holds exactly `d5823ce` plus `9d2ef80`; reverse range is empty, tags match through `1.2.2`.
- **Decision:** Treat the fork as upstream plus: modernized build and deps, `clientKey` in connect, tuned and hardened OkHttp transport, two-pass reconnect backoff hardening, `objectId`-guaranteed subscribe fields, three new test files.
- **Consequences:** Any upstream merge must re-verify `TestReconnectBackoff` and `TestAdversarialFixes`; see `docs/architecture.md` section 10.
- **Rollback:** Cherry-pick revert per commit; transport and backoff changes are independent of the build changes.

## [2026-10-10] ADR-004: Injectable clock for reconnect timing

- **Context:** Two direct `System.currentTimeMillis()` reads lived on the reconnect path, violating the Clock Injection rule and blocking deterministic tests.
- **Decision:** New public `ParseLiveQueryClock` interface with a `SYSTEM` default; `ParseLiveQueryClientImpl` takes it via a new constructor overload and a new `Factory.getClient` overload. All prior overloads delegate to the system clock, so the public API stays backward compatible.
- **Consequences:** Tests can inject a fake clock; see `TestParseLiveQueryClock`.
- **Rollback:** Drop the overloads and restore direct reads; single-file revert.

## [2026-10-10] ADR-005: Keep reconnecting with zero subscriptions (disputed QA revert)

- **Context:** QA asked to restore the `subscriptions.isEmpty()` guard in `scheduleReconnect`. The guard was deliberately removed (see `9d2ef80` era notes) so the client keeps retrying even when the subscription map is momentarily empty, and reconnects on socket close regardless of map state.
- **Decision:** Keep the guard out; cover the empty path with `connectedWithEmptySubscriptions_sendsNothing` instead of reverting.
- **Consequences:** Reconnect attempts continue with zero subscriptions (by design); the connected handler iterates an empty map and sends nothing.
- **Rollback:** Re-add `|| subscriptions.isEmpty()` to the `scheduleReconnect` early return; no data impact.

## [2026-10-11] ADR-006: JitPack publishing with capped OkHttp

- **Status:** Accepted (historical; repository-resolution policy superseded by ADR-008 on 2026-11-29)
- **Context:** JitPack 1.2.3 errored on the missing `publishToMavenLocal` task; `singleVariant` alone ships pom-only; okhttp-android 5.5.0 requires compileSdk 37.
- **Decision:** maven-publish with an explicit `release` publication from `components.release` plus artifactId override; cap OkHttp at 5.4.0 with compileSdk 36.
- **Consequences:** Local publish verified with JitPack flags (AAR plus sources plus pom under release coordinates). The coordinate and repository policy changed later under ADR-008.
- **Rollback:** Drop the publication block; JitPack falls back to pom-only failure.

## ADR-007 - 2026-11-29 - Adopt the governance baseline for this fork

- **Status:** Accepted
- **Context:** This fork needed explicit governance, task discipline, and living-folder docs to reduce drift and make review auditable.
- **Decision:** `AGENTS.md` is the routing entry point, `docs/architecture.md` plus `docs/data_model.md` plus `docs/conventions.md` are the specification set, and Kanban task files are the single source of truth for work items.
- **Consequences:** Every task starts by reading `AGENTS.md` and specification files are updated in the same task that changes behavior.
- **Rollback:** Revert the governance edits in the working tree, because this task creates no commit.

## ADR-008 - 2026-11-29 - Resolve all dependencies from Google plus Maven Central

- **Status:** Accepted (supersedes ADR-006 for repository resolution)
- **Context:** After the Parse SDK moved to the Maven Central coordinate `io.github.mokhtarabadi:parse:4.4.5`, nothing in the graph needs JitPack. (SDK bumped to 4.4.6 in 1.2.6 release.)
- **Decision:** `jitpack.io` is removed from `allprojects.repositories`.
- **Consequences:** A future JitPack-hosted dependency fails resolution loudly instead of silently resolving through a third-party build service.
- **Rollback:** Re-add `maven { url "https://jitpack.io" }` in `allprojects.repositories` if a required dependency is unavailable on Maven Central.

## ADR-009 - 2026-11-29 - Defer source-file sibling-doc pointers

- **Status:** Accepted
- **Context:** Governance prefers one-line sibling-doc pointers in primary source files, but this task is a governance/documentation review and should avoid noisy source churn across the protocol implementation.
- **Decision:** Keep living-folder docs in `README.md` and `DECISIONS.md` now and defer adding pointer comments to Java source files until a behavior-changing task touches them.
- **Consequences:** Discoverability relies on directory docs; future code edits must add or preserve pointers when touching primary source files.
- **Rollback:** Add the one-line pointer comments to primary source files in a dedicated small change.

## [2026-10-11] ADR-010: Deep-review hardening plus SDK 4.4.4

- **Status:** Accepted (merged from origin/master during conflict resolution; SDK note is historical — current SDK is 4.4.5 per ADR-008/Task 012)
- **Context:** Deep review found token logging, dropped global errors, transport lock-order risk, brittle source-text tests, jitter-free retry, and stale CI majors.
- **Decision:** Redact `sessionToken` in send-path logs; route global errors to `dispatchServerError`; invoke transport callbacks outside the socket monitor; replace source-text asserts with behavioral tests; add clock-driven jitter (0-249ms) to infinite capped backoff; bump CI to checkout v4, cache v4, wrapper-validation v3; keep fork SDK at 4.4.3 (4.4.4 not published on JitPack at verification time).
- **Consequences:** Logs stay token-free; global errors reach listeners; no socket-to-client lock inversion; suite asserts behavior; retry storms dampened; CI tracks current majors.
- **Rollback:** Revert single concerns independently; drop SDK to 4.4.3 if JitPack resolution fails.
