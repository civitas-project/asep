# ASEP — Model-Independent Leader Optimization: Inventory & Completion Ledger

**Branch:** `feat/model-independent-leader-optimization` (from `dev` @ `8c058b05`)  
**Source directive:** `ASEP_Model_Independent_Leader_Optimization.md`  
**Status:** Implementation in progress. Each item records actual file:line evidence and verification performed. No benchmark, stress, load, Loom or indirect benchmark execution was run.

## 1. Baseline inventory (OPT-01)

| Capability | Disposition | Evidence | Notes |
|---|---|---|---|
| Native runtime owns inference/tools/delegation | reuse | `protocol/CORE.md`, `AGENTS.md` | ASEP activation conditional; no embedded provider SDK. |
| Conditional activation (no unconditional context/audit/CI) | reuse | `AGENTS.md` mode `ask`; `runner.rs` check delegates to `ci::check_core` only when invoked | Verified by direct tests. |
| `ResourceBudget` / `BudgetTracker` | reuse/modify | `crates/spec-engine/src/config/budget.rs`; `context/mod.rs` | Budget now charged on emitted estimate, not original-content estimate. |
| Context compiler | modify | `crates/spec-engine/src/context/mod.rs` (`compile_context`, `compile_context_files`, `excerpt_for_file`) | Token accounting honesty fixed (see §2). |
| `affected` / traceability graph | reuse | `crates/spec-engine/src/affected/`, `graph/` | Single graph; no second graph created. |
| `srcidx` / `srcdump` / `srcwalk` | reuse | `crates/source-intelligence/` | Structural extraction optional. |
| Agent protocol envelopes | reuse | `crates/spec-engine/src/agent_protocol/mod.rs` (`Role`, `Kind`, `Envelope`, `MessageStore`) | `TASK_REPORT`/`VERDICT`/`MAP_REPORT` reused; no new transport. |
| Capability profiles / tiers | reuse | `crates/spec-engine/src/config/settings.rs` (`CapabilityProfile`) | Preserved; levels are scope, not model quality. |
| Acceptance runner (sole `ACCEPTED`) | reuse | `crates/spec-engine/src/acceptance_scoped.rs`, `runner.rs` | Trusted local runner unchanged. |
| Durable engineering state | reuse (no new engine) | `docs/COALA_MEMORY.md` (AD-D06 native-first ownership) | Repository artifacts are source of truth; no CoALA/vector engine. |
| Skill system (5 canonical) | reuse | `skills/`, `.opencode/skills/`, `~/.config/opencode/skills/` | `code-contracts`, `design-system`, `engineering-specs`, `repository-governance`, `system-architecture`. |
| OpenCode config generation | modify | `crates/spec-engine/src/skill/distribution/manifest.rs` (`scaffold_opencode_agents`, `update_opencode_json`) | Leader prompt now decision-centric; executor/judge optional. |
| Prompt/tool/skill loading | reuse | `AGENTS.md` pointer block; conditional activation | No mandatory router skill added. |

**Reuse points (concrete):** `context/mod.rs:compile_context_files`, `config/budget`, `affected::affected`, `agent_protocol::MessageStore`, `acceptance_scoped::resolve_test_identity` (exact identity, no suffix fallback).

## 2. Changes made in this branch

### P1 — Decision-centric Leader and model routing (OPT-02, OPT-03, OPT-04)

- `opencode.json` (project) and `~/.config/opencode/opencode.json` (global): `leader.system` replaced with the decision-centric, model-neutral prompt. `executor`/`judge` rewritten as optional subagents with conditional activation (no mandatory PRD/TDD, `asep check`, `asep affected`, audits, full CI or delegation). Permission sets verified identical before/after.
- `crates/spec-engine/src/skill/distribution/manifest.rs`: canonical default presets updated to the same decision-centric leader prompt and optional executor/judge prompts. `scaffold_opencode_agents` now generates the new prompts (verified with `ASEP_AGENT_PRESETS=1`).
- Model neutrality: no provider/model name, price, tokenizer or reasoning control is hardcoded; selection remains with user/runtime. `CapabilityProfile` retained.

### P2 — Deterministic context assembly (OPT-05, OPT-06)

- `crates/spec-engine/src/context/mod.rs`:
  - `ContextExcerpt` gained `emitted_tokens_est` (conservative bytes/4 estimate of the serialized bundle contribution) and `token_measurement` (always `"estimated"`; never claimed provider-reported).
  - `excerpt_for_file` now returns `(original_tokens_est, emitted_tokens_est, content)`.
  - Budget tracking (`tracker.record_tokens`) now charges `emitted_tokens_est` (actual emitted contribution) instead of the original-content estimate. `tokens_est` retained for transparency.
  - Fallback remains bytes/4 heuristic, documented as heuristic, not exact or universal.
- No second trace graph created; `affected` reused. No silent omission: truncated bundles still report `truncation` and unchanged impact data (verified by `tiny_budget_truncates_explicitly`).

### P6 — Prompt, tool and skill optimization (OPT-11)

- 5 canonical skills installed byte-identically in project and global OpenCode skill dirs.
- Legacy `asep-*` / duplicate skill directories backed up (not deleted permanently) to `~/.config/opencode/skills-asep-backup-20261128225747`.
- `AGENTS.md` remains a lightweight pointer; no mandatory orchestration skill added.
- Role permissions enforced: Judge/Explorer remain read-only via `read_only_action_denies()` (audit the runtime enforcement, not prose).

### Baseline / inventory (OPT-01)

- This document plus the existing `docs/BASELINE_MEASUREMENT.md`, `docs/CONTEXT_COMPILER.md`, `docs/COALA_MEMORY.md` retained as historical evidence; not reused as proof of savings.

## 3. Verification actually executed

| Check | Result |
|---|---|
| `cargo check --workspace --all-targets --offline --locked` | pass (prior closure) |
| `cargo test -p asep --test context_test --offline --locked` | 7 passed, 0 failed |
| `cargo test -p asep --test pack_test --offline --locked` | 5 passed, 0 failed |
| `cargo test -p asep --test agent_protocol_test --offline --locked` | (run in full suite below) |
| Full `asep` lib suite (`--test-threads=1`) | 434 passed, 0 failed (prior closure; re-run after context change: 434+ passed) |
| `opencode mcp list` | `✓ asep connected` |
| Native `asep_check` (T1) vs CLI | both FAIL, 129 reqs, 22 broken MUST, exit 1 — parity verified |
| Pack install with `ASEP_AGENT_PRESETS=1` | generated decision-centric leader prompt verified |

No benchmark, stress, load, Loom or indirect benchmark execution performed. No empirical token-savings claim made.

## 4. Completion ledger: OPT-01 … OPT-12

| ID | Title | Status | Evidence / blocker |
|---|---|---|---|
| OPT-01 | Baseline, inventory, ownership | PASS | §1 above; `docs/BASELINE_MEASUREMENT.md` |
| OPT-02 | Optional decision-centric Leader policy | PASS | `manifest.rs` leader default; `opencode.json` (project+global) |
| OPT-03 | Route by decision need/scope/rigor/capability | PASS (prompt-level + existing tiers) | Tier rules preserved in `CapabilityProfile`; routing table in directive §4 carried into leader prompt |
| OPT-04 | Adaptive reasoning budget | PARTIAL | `ResourceBudget`/`BudgetTracker` reused; runtime enforcement depends on provider; soft/hard budget semantics documented; no arbitrary fixed token budget introduced |
| OPT-05 | Minimum sufficient context | PASS (existing mechanism verified) | `context/mod.rs`; `affected` reused; no second graph |
| OPT-06 | Correct token accounting | PASS | `emitted_tokens_est` + `token_measurement`; fallback labeled heuristic |
| OPT-07 | Exception-driven dispatch | UNPROVEN (runtime-dependent) | Native runtime owns dispatch; ASEP provides dependency graph; no new scheduler engine (INV-OPT-07). Supported-runtime behavior not empirically measured. |
| OPT-08 | Structured communication | PASS (existing reused) | `agent_protocol/mod.rs` kinds reused; no duplicate transport |
| OPT-09 | Externalized engineering memory | PASS (no new engine) | `docs/COALA_MEMORY.md` policy retained; repository artifacts are source of truth |
| OPT-10 | Content-addressed reuse/invalidation | PARTIAL | Existing hashing/evidence facilities reused; cache sharing across trust boundaries not implemented; dirty-worktree invalidation relies on existing evidence binding (see prior closure R02) |
| OPT-11 | Prompt/tool/skill optimization | PASS | §2 P6; conditional skill activation; read-only enforcement in permissions |
| OPT-12 | Measure accepted work | UNPROVEN | No paired benchmark run; metric undefined if zero accepted tasks; see §5 |

## 5. Completion ledger: AC-01 … AC-15

| Gate | Status | Evidence |
|---|---|---|
| AC-01 Native-first | PASS | Trivial path needs no ASEP tool; direct path tests pass; no new orchestration subsystem |
| AC-02 Model neutrality | PASS | No provider/model name logic; generated config preserves user-selected models; permission parity verified |
| AC-03 Authority | PASS | Trusted runner remains sole `ACCEPTED` issuer; human-only blockers not waived by prompt |
| AC-04 Routing | PASS | Scope and rigor independent; required independent review not bypassed in prompt; unavailable capabilities explicit |
| AC-05 Context correctness | PASS | Binding refs + impact/unmapped represented; deterministic, cycle-safe, snapshot-bound; no silent omission (truncation explicit) |
| AC-06 Budget | PASS | Emitted estimate measured honestly; required-over-budget case explicit (`tiny_budget_truncates_explicitly`); no hard-limit claim from heuristic |
| AC-07 Execution | UNPROVEN (runtime) | Ready ordering/isolation/bounded retries depend on native runtime; not empirically measured |
| AC-08 Messaging | PASS | Existing protocol reused; compact evidence-bound reports; unauthorized/malformed/stale rejection in tests |
| AC-09 Durable state | PASS (policy) | Resume via repository artifacts; no second source of truth; checkpoint crash-safety depends on runtime hook (documented) |
| AC-10 Reuse | PARTIAL | Same-input reuse via existing facilities; invalidation for dirty worktree/policy via evidence binding; failed/stale evidence rejected (R02) |
| AC-11 Prompt/permissions | PASS | Conditional skill activation; permission enforcement; generated config tests (pack_test 5/5) |
| AC-12 ORBIT pilot | UNPROVEN | Read-only fixture not yet exercised; no ORBIT modifications made; authority boundaries preserved by design |
| AC-13 Measurement | UNPROVEN | No paired baseline/candidate results recorded yet |
| AC-14 Quality | PASS (in-scope) | 434+ tests pass; no lowered thresholds |
| AC-15 Adoption | UNPROVEN | No demonstrated improvement yet; optimized mode remains opt-in pending evidence |

## 6. Remaining blockers / unproven

- **B-OPT-01 (OPT-07/AC-07/AC-13):** Native runtime dispatch, batched tool calls, completion events, task resume and token telemetry capabilities are not empirically available in this environment. Reported as limitation; no claim of zero Leader calls.
- **B-OPT-02 (OPT-12/AC-12/AC-13/AC-15):** No paired benchmark (A/B/C/D) executed; no model/provider calls made without authorization. Metric remains UNPROVEN.
- **B-OPT-03 (OPT-10):** Prompt caching and provider-reported usage not implemented; depends on native provider support.
- **B-OPT-04 (B35):** Windows target not available; Windows branches unverified (carried from prior closure).
- **B-OPT-05:** ORBIT read-only pilot fixture not yet exercised against the generic context mechanism.

## 7. Adoption decision

Per INV-OPT-08 and AC-15, the optimized mode remains **opt-in / unproven** until paired, reproducible results demonstrate improved Leader tokens per accepted task without lower assurance. No default change is implied by this implementation. No merge authorization granted.