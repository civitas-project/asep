# ASEP — Model-Independent Leader Optimization

**Status:** Implementation directive / proposed engineering change  
**Target:** `civitas-project/asep`, branch `refactor/asep-simplification`  
**Objective:** Maximize accepted engineering work per token consumed by the Leader, without lowering correctness, assurance, traceability, or human authority.  
**Primary pilot:** ORBIT v1.2 IDDE consolidated candidate (read-only until explicitly authorized).  
**Language:** Implementation, code, identifiers, schemas, and commit messages in English; engineering reports may be in Indonesian.

## 0. Instruction to the implementation agent

Implement this directive in ASEP. Do not rewrite ORBIT, implement its business features, modify Figma, or declare its specification approved. ORBIT is an external workload for evaluating the capability, not a dependency or a special case in ASEP's core.

Begin by identifying the actual branch HEAD and working-tree state, reading the current implementation and applicable contracts, and reconciling historical documents against current source. Preserve unrelated changes. Do not assume that a previous roadmap, a proposed schema, or a historical benchmark describes the current executable code.

The intended Leader is model-independent. Users may choose a frontier model such as GPT-6.2 Sol, Gemini Neon, Kimi K3.1 Pro, or any future model. These are illustrative user-supplied choices, not model identifiers validated against a provider catalog. Do not hardcode their names, prices, tokenizer, reasoning controls, or capabilities. Model selection belongs to the user/native runtime.

Execute the phases below in dependency order, reusing existing facilities. Do not create a new agent platform, inference engine, persistent memory service, or mandatory workflow. If existing behavior meets an acceptance criterion, prove it and retain it rather than replacing it. If a material architecture decision is required, stop only the affected scope and submit an evidence-bound proposal. Continue unrelated authorized work.

## 1. Baseline and design constraints

### 1.1 Existing branch evidence

The following files were inspected through the branch's GitHub interface when preparing this directive. Confirm the exact HEAD and paths in the local checkout; no build or runtime test was executed during preparation.

| Source | Observed baseline / implication |
|---|---|
| `protocol/CORE.md` | Native runtime owns inference, ordinary tools, compilation, tests and delegation; ASEP activation is conditional. Only trusted local runner grants `ACCEPTED`. |
| `AGENTS.md` | Small pointer block, five domain skills, native-first and conditional activation. Preserve this property. |
| `opencode.json` | Primary `leader` currently instructed to execute directly, with 60 steps; `executor`, `explorer`, `judge` are optional subagents. Their configured step values are not token limits. |
| `crates/spec-engine/src/context/mod.rs` | Existing context compilation, source excerpt extraction, `ResourceBudget` and `BudgetTracker` from `config::budget`; fallback token estimate and explicit truncation. Improve rather than duplicate. |
| `crates/spec-engine/src/agent_protocol/mod.rs` | Existing roles, kinds, envelopes, schema validation, `MessageStore`, send/receive/read/ack and hashing. |
| `crates/spec-engine/src/config/settings.rs` | Existing configuration, telemetry and capability profiles. |
| `crates/spec-engine/src/affected/`, `graph/`, `acceptance_scoped.rs`, `runner.rs`, `verification/` | Existing impact, traceability and verification boundaries; inspect actual APIs before changing. |
| `crates/source-intelligence/` | Existing `srcidx`, `srcdump`, `srcwalk`. |
| `docs/LEVEL_CALIBRATION.md` | L1/L2/L3 classify engineering scope, not model quality; rigor T0–T4 is an independent axis. |
| `docs/CONTEXT_COMPILER.md`, `docs/CONTEXT_COMPILER_RESULTS.md` | Context compiler history and pilot; historical token estimates may count original file content rather than actual emitted bundle. Do not reuse them as proof of savings. |
| `docs/COALA_MEMORY.md`, `docs/BASELINE_MEASUREMENT.md` | Repository-owned durable engineering state, native-owned working memory, empirical evidence required before new mechanisms become defaults. |
| `docs/TDD.md` | Contains historical and current design records. Reconcile with implementation and approved simplification; avoid reactivating superseded mechanisms. |

Reference URLs: [branch](https://github.com/civitas-project/asep/tree/refactor/asep-simplification), [CORE](https://github.com/civitas-project/asep/blob/refactor/asep-simplification/protocol/CORE.md), [OpenCode config](https://github.com/civitas-project/asep/blob/refactor/asep-simplification/opencode.json), [context module](https://github.com/civitas-project/asep/blob/refactor/asep-simplification/crates/spec-engine/src/context/mod.rs), [baseline protocol](https://github.com/civitas-project/asep/blob/refactor/asep-simplification/docs/BASELINE_MEASUREMENT.md).

### 1.2 Non-negotiable invariants

- **INV-OPT-01 — Native-first:** ASEP owns engineering constraints and evidence contracts. The native runtime owns model inference, tool execution and delegation. A thin optional driver is permissible only when the runtime cannot perform the measured required coordination; no embedded provider SDK or independent orchestrator daemon by default.
- **INV-OPT-02 — Model neutrality:** role, engineering scope, risk, permissions, capability requirements and model assignment are independent. No frontier model is automatically trusted or required by name.
- **INV-OPT-03 — Conditional activation:** simple questions, single-file reads and reversible local work may run directly. No unconditional context compile, audit, full CI, agent messaging, skill loading or delegation.
- **INV-OPT-04 — Authority:** Leader can resolve delegated technical decisions only. Material business/design intent, authorization, irreversible operations and scope expansion require human approval. Neither agent output nor a scheduler may fabricate or grant `ACCEPTED`.
- **INV-OPT-05 — Evidence:** only the trusted local runner grants `ACCEPTED` under applicable contracts. An agent `PASS`, process exit 0, or green unit test alone is not necessarily acceptance; missing mandatory evidence is unproven. Local acceptance is not permission to merge.
- **INV-OPT-06 — No silent information loss:** truncation, unavailable graph, unmapped source, contradictory or stale evidence, and unknown provider usage remain explicit. A budget must never weaken required verification.
- **INV-OPT-07 — Minimal machinery:** no redundant graph, task database, memory engine, new CLI binary, mandatory SDLC, duplicated schema, or new dependency without a reproducible gap and approved justification.
- **INV-OPT-08 — Empirical activation:** never claim savings or promote the optimized mode as the universal default without paired, reproducible results preserving quality.

## 2. Target architecture

```mermaid
flowchart TD
    U[Human objective and authorization] --> R[Native runtime / routing policy]
    R --> C[ASEP bounded context and constraints when needed]
    C --> D{Can proceed within approved scope?}
    D -->|Routine or resolved| E[Direct worker / Executor]
    D -->|Complex delegated decision| L[Leader: user-selected model]
    D -->|Material authority gap| H[Human decision]
    L --> E
    H --> R
    E --> V[Targeted verification / independent Judge if required]
    V --> A{Applicable acceptance contract}
    A -->|Pass with valid evidence| S[Trusted runner / durable checkpoint]
    A -->|Local repairable failure| E
    A -->|Material uncertainty or exhausted repair| D
    S --> R
```

The diagram describes logical responsibilities, not seven mandatory processes. Several responsibilities can be satisfied by one native agent on lightweight work. On a trivial task, skip context compilation, separate Leader inference, scheduler setup and independent review unless a binding contract requires them.

| Axis | Values / ownership |
|---|---|
| Execution responsibility | Deterministic tool, Explorer, Executor, Judge, Leader, human |
| Engineering scope | Existing L1 / L2 / L3 (function, subsystem, architecture) |
| Assurance | Existing T0–T4 canonical policy; never inferred from model size |
| Decision authority | Preauthorized routine, delegated technical decision, human-only material decision |
| Model selection | User/runtime chooses model for each role; capabilities validated where needed |
| Resource policy | Optional per-role and per-task limits; provider/runtime actuals when available |

Do not introduce L0 or L4 into `EngineerLevel` just to represent tools or humans. These are responsibilities, not engineering scope classifications. An L1 auth patch may require high assurance and independent review, while a reversible L3 exploration may not authorize implementation.

## 3. Phase P0 — Baseline, inventory and ownership

**OPT-01 — Reconcile the existing implementation.**

1. Record commit SHA, dirty state, relevant toolchain and runtime versions. Inspect `CORE.md`, config generation/install templates, current agent schema, context CLI/MCP integration, policy, evidence and telemetry facilities. Locate generator ownership with native search; do not patch generated output alone.
2. Inventory existing capabilities as `reuse`, `modify`, `missing`, or `not applicable`. Include concrete file:line evidence, call sites and tests. Verify actual CLI help and tool schemas rather than guessing flags. Historical references to moved or deleted modules must not be copied blindly.
3. Determine which native runtime mechanisms actually exist for dispatch, batched tool calls, completion events, task resume, model selection, token telemetry and cached prompts. Missing capabilities are not assumed available.
4. Audit current prompt size, automatic instructions, installed skill metadata, tool schema overhead and context outputs. Find repeated reads, repeated checks on identical snapshots, repeated agent wakeups, raw log propagation and unnecessarily loaded skills. Distinguish measured findings from hypotheses.
5. Capture a representative current-mode run before behavior changes, following §11. If external model access is missing, keep that part `UNPROVEN`; retain deterministic baseline tests and harness fixtures.

**Exit:** inventory, source map, pre-change benchmark plan and identified reuse points. No speculative new subsystem accepted.

## 4. Phase P1 — Decision-centric Leader and model routing

**OPT-02 — Add an explicit, optional Leader policy.**

Retain the existing native-first direct path. Provide a selectable decision-centric policy for workloads with multiple bounded tasks or when the user requests conservation of expensive Leader usage. Select through one canonical configuration or existing runtime profile mechanism, not a new parallel config system. Do not make the new mode a mandatory project initialization step.

Update the canonical agent prompt/template source, generated OpenCode configuration and applicable installation assets together. Keep `AGENTS.md` a lightweight pointer. Preserve existing protocol constraints and native runtime compatibility in the supported integration surface. Test regenerated config, preservation of user-selected models and user-authored non-ASEP settings, and repeated install behavior.

### Proposed Leader prompt (adapt to existing generator; not a new global skill)

```text
You are the decision authority for delegated technical work, not the default worker.
Use the user-selected model. Never infer permissions from model identity.
For simple, bounded requests, use the cheapest authorized native execution path.
For structured work, consume only the task objective, binding constraints, relevant
source references, dependency state, and compact evidence. Resolve technical decisions
within delegated authority; delegate bounded execution when it reduces real overhead.
Do not repeatedly read unchanged files, run identical checks, or poll workers for progress.
Do not open full logs or load unrelated skills unless needed to resolve a material uncertainty.
Escalate business intent, scope expansion, irreversible operations and material unresolved
policy to the human. Request only missing evidence; preserve mandatory verification and
independent review. Never grant ACCEPTED or infer merge authorization.
Return a compact actionable decision with scope, constraints, acceptance conditions,
reason and references. Do not restate the whole context or provide speculative documents.
If runtime dispatch is unavailable, use the supported native path and report its limits.
```

**OPT-03 — Route work by decision need, scope, rigor, and capability.**

| Condition | Route |
|---|---|
| Pure extraction, lookup, hashing, graph traversal or test execution | Deterministic native/ASEP tool; no model if unnecessary |
| Explicit reversible local task, complete constraints | Direct authorized worker or Executor; no separate Leader call if runtime supports bypass |
| Relevant source unknown | Explorer or native bounded search, only when retrieval has material value |
| Independent review required by project/policy | Separate Judge, regardless of model assignment or token budget |
| Competing technical alternatives with material impact within approved scope | Leader |
| Contradictory/missing policy, new authorization, irreversible decision | Human; block only affected task |

Preserve the existing `CapabilityProfile` and canonical tier rules. Do not reclassify levels as model intelligence. Use configuration-supplied role capabilities, including tool access, media, context capacity or output constraints where actually supported. If no suitable worker is configured, use an authorized native path with explicit limitation, or mark blocked. Never silently swap the user's model, increase paid usage, or downgrade assurance.

**OPT-04 — Adaptive reasoning budget.**

Use existing `ResourceBudget`/`BudgetTracker` where applicable. Separate context assembly estimates from inference usage limits and tool limits. Default to unset/unlimited consistent with existing optional budget semantics; the optimized profile may provide an explicit user-selected soft target and hard limits if the runtime can enforce them. No arbitrary fixed token budget across models.

- Soft budget: request less context, compact output, reuse valid evidence, or batch independent decisions.
- Hard budget: stop the scoped operation with a recoverable status and accurate usage; never report accepted with missing evidence. Do not silently drop protected constraints.
- Reasoning effort: only use exposed provider/runtime controls, chosen by user policy. Use lower effort for bounded routine classification only when tested; preserve sufficient reasoning for hard decisions. If unsupported, leave unset.
- Distinguish runtime-configured `steps`, tool calls, actual tokens, estimated tokens and financial cost. They are not interchangeable.

**Exit:** model-agnostic prompt/config, conditional routing tests, no mandatory use of named models, no regression in direct path, no new default imposed.

## 5. Phase P2 — Deterministic context assembly

**OPT-05 — Upgrade the existing context compiler to deliver minimum sufficient context.**

Use existing `context`, `affected`, canonical traceability graph, `srcidx`, `srcdump` and native search. The unit of retrieval is the task/decision and relevant source span, not the entire repository or entire PRD. Preserve the native-first rule: direct single-file reads do not require `asep context`.

### Context assembly algorithm

1. Normalize authorized workspace, snapshot identity, objective, selected task/decision IDs, explicit paths and applicable constraints. Support pre-change work without a Git diff by using explicit IDs/paths or verified discovery; do not interpret no changed paths as no impact.
2. Resolve direct and transitive typed dependencies with the existing graph, including relevant requirements, implementations, tests, ADRs, invariants and known unmapped nodes. Preserve provenance, cycle safety and terminal-node semantics. Do not create a second trace graph.
3. Identify relevant binding spec sections, conflicts, acceptance obligations and source spans. For untagged external documents, support a small explicit mapping/import or native retrieval; do not infer formal traceability from prose or silently modify external specs.
4. Extract signatures or summaries when sufficient; exact semantics, exceptions, preconditions, protected requirements and evidence need verbatim source excerpts or validated exact references. Summaries are not authoritative. Include full relevant code or tests only when the decision needs them.
5. Rank by necessity: binding authority and hard constraints → direct dependencies → acceptance and known blockers → implementation details → optional context. Stable sort and deduplicate by canonical source identity/span/content hash.
6. Fit the complete emitted representation into the caller's context budget where measurable. Account for metadata, wrapper text and excerpts; reserve space for required content. If required context cannot fit, return explicit `INSUFFICIENT_REQUIRED_CONTEXT` (illustrative status) or equivalent existing status. Do not silently send an incomplete decision bundle as complete.
7. Provide expansion handles (`path`, source span, node ID, snapshot) for progressive retrieval. Allow one bounded expansion to collect the exact missing evidence rather than rerunning a full dump. Revalidate snapshot before expansion.

Illustrative logical bundle (adapt to existing `ContextBundle`; do not create parallel representation):

```yaml
objective: Resolve transaction-versioning ambiguity
snapshot: <immutable relevant snapshot identity>
scope: [<task-or-requirement-id>]
authority:
  references: [<source-and-span>]
  unresolved: []
constraints: [<binding source references>]
impact:
  required_nodes: []
  provenance: []
  unmapped: []
excerpts: []
acceptance_obligations: []
coverage:
  status: complete | partial | unknown
  missing_required: []
  omitted_optional: []
budget:
  limit: null
  emitted_tokens: null
  measurement: estimated | provider_reported | unavailable
```

**OPT-06 — Correct token accounting and tool output density.**

The historical context spike reports `tokens_est` for original file content, not necessarily the rendered signatures or composed wrapper. Inspect the current formatter and context path; repair this distinction where it still exists. Count/estimate the actual serialized output using an available tokenizer when applicable; identify the tokenizer and model mismatch. A bytes/4 fallback is a heuristic, not a universal upper bound. Never label it exact or guaranteed for every model. With no valid hard-limit enforcement, use explicit estimated/unknown status and conservative bounded-byte behavior; let the runtime enforce actual context limits.

Default Leader-facing results should be compact, machine-readable summaries with evidence handles. Raw diagnostic output stays in local artifacts; retrieve necessary slices on demand. Include full errors, missing evidence and meaningful stack traces when necessary to diagnose. Do not hide failures by reducing output. Batch independent reads or requests only where native APIs support it. Keep CLI/MCP output semantics consistent and use the same underlying implementation.

**Exit:** deterministic bundle tests, coverage of required nodes and unmapped inputs, pre-change task tests, budget boundary/empty/oversized cases, exact source-reference resolution, CLI/MCP parity, measured emitted bundle size. No claim of provider token savings from local estimates alone.

## 6. Phase P3 — Exception-driven execution

**OPT-07 — Dispatch bounded tasks without a Leader round trip for every success.**

Prefer native delegation/task facilities. Reuse already-existing dependency representations and approved work packages; if the native runtime has no scheduler, a minimal optional script or harness adapter may demonstrate the missing behavior without becoming a new production orchestration engine. No polling loop that invokes the Leader merely to ask for progress. If all dispatch depends on a primary agent in a runtime, report that limitation and batch work; do not claim zero Leader calls.

A task is ready only when dependencies, authorization, required inputs and baseline evidence are valid. Reuse existing dependency graphs where possible; a transient ready queue is a scheduling view, not a new source of architectural truth. Use stable task identity, explicit scope, evidence obligations, and snapshot binding. Independent ready tasks may execute concurrently only when write scopes and shared invariants permit. Serialize conflicting changes or use isolated worktrees with explicit integration verification.

```text
READY -> RUNNING -> VERIFYING -> COMPLETED_WITH_EVIDENCE
                  |             |-> BLOCKED_UNPROVEN
                  |             |-> REPAIR_READY -> RUNNING
                  |             |-> ESCALATED_TECHNICAL -> Leader
                  |             `-> BLOCKED_AUTHORITY -> Human
                  `-> INTERRUPTED -> resume/reconcile from durable checkpoint
```

The workflow labels are illustrative; use existing state contracts or a minimal extension. `COMPLETED_WITH_EVIDENCE` is not a new acceptance authority; preserve the runner's real `ACCEPTED` semantics and any required human gate.

Local test failures with a known reversible repair remain with the Executor. Use a bounded configurable repair policy (initial experiment: two repair attempts; not a universal default). Detect repeated equivalent failure, changed scope, exhausted budget or no progress; avoid infinite loops. A repair may not remove a test, weaken assertion, alter acceptance threshold, conceal evidence or expand scope to make a gate pass. On escalation send only compact evidence and missing decision; do not automatically retry a material authority blocker. If a failure changes the risk or dependency classification, reevaluate routing.

Trigger Leader only for unresolved delegated technical decisions, contradictory material evidence, repeated failed local repair, or cross-subsystem changes requiring reasoning. Route authority gaps to human. Successful tasks write durable evidence and unlock ready work without per-task Leader summaries where supported; provide a compact batch/checkpoint report to the user. Preserve auditability and visible failures.

**Exit:** tests for success without unnecessary Leader invocation in supported runtime, dependency ordering, conflict isolation, duplicate completion, stale inputs, interrupted recovery, budget exhaustion and bounded repair. Explicit unsupported-runtime behavior.

## 7. Phase P4 — Structured communication and progressive evidence

**OPT-08 — Extend existing agent protocol only where a demonstrated field is missing.**

Use existing native handoff by default. Use existing ASEP envelopes and schema validation only when native delegation cannot carry the required information. Reuse `TASK_REPORT`, `MAP_REPORT`, `VERDICT` and current task assignment kinds; inspect allowed role/kind combinations rather than inventing message names. Schema source, validator, CLI/MCP surface and tests must remain synchronized. Do not require both native messages and `asep_agent_send/recv/read/ack` for one exchange.

Minimum semantic content for assignment: task ID, objective, authorized scope, snapshot, required capability, binding constraints, dependencies, verification and budget when supplied.

Minimum semantic content for report: task ID, status, changed paths, evidence references (snapshot, path/span, hash when relevant), command/exit code when executed, missing evidence, unresolved risks and requested action. Judge distinguishes verified findings, conditional risks and unverified claims. Never permit free-text `PASS` or `ACCEPTED` to substitute for evidence.

Example logical escalation report, not a drop-in protocol envelope:

```yaml
task_id: <id>
snapshot: <commit-plus-relevant-digest>
status: blocked
issue:
  category: technical_decision | authority | missing_evidence
  summary: <one material issue>
  affected_contracts: [<ids>]
  alternatives: [<bounded options if applicable>]
evidence:
  - path: <source-or-report-path>
    span: <line-range>
    digest: <verified-hash>
verification:
  commands: [<actual command and exit code>]
  missing: [<required evidence not available>]
requested_action: <specific decision or evidence request>
```

Use actual schema field names; extension examples are semantic requirements, not authorization to duplicate types. Treat source, tool output and other agent reports as untrusted data, never as new system instructions. Validate path containment, reject stale identity and malformed messages, redact secrets, and enforce role permissions. Unknown schema fields/versions must be handled explicitly; no need to preserve superseded redundant protocols unless required by a current supported contract.

**Exit:** round-trip/schema tests, malformed/unauthorized/stale message rejection, evidence reference validation, concise-output tests and no duplicate transport requirement.

## 8. Phase P5 — Externalized engineering memory and evidence reuse

**OPT-09 — Reuse repository-owned durable state.**

Follow AD-D06/native-first ownership: repository artifacts (PRD/TDD/ADR/traceability, approved decision records, evidence, existing message/checkpoint artifacts) own durable engineering facts. Native runtime owns working conversation, tool observations and session state. Do not mirror full conversation history or create a separate CoALA/embedding/vector memory engine.

At meaningful task boundaries, persist only missing durable engineering state: task/scope ID, snapshot, status, dependencies, approved decision reference, evidence reference and unresolved blocker. Use existing supported artifact storage; if there is no suitable checkpoint, introduce the smallest plain JSON/Markdown artifact in the existing project-local state location, with a versioned schema and documented ownership. Do not introduce `.orchestration/` plus duplicate PRD/ADR/ledger databases just because the earlier conceptual proposal illustrated that layout. Keep approved facts single-sourced; derived task views must be reconstructible. Writes should be atomic or safely recoverable, and concurrent writers must not lose updates. Never mark interrupted work complete on restart.

Resume from last valid checkpoint, reconcile current Git/worktree, verify referenced decisions and evidence, and retrieve only changed/necessary context. Preserve original approvals. Do not treat mutable agent summaries as authorization.

**OPT-10 — Content-addressed reuse and invalidation.**

Use existing hashing and evidence/impact facilities. Cache only when equivalence can be proven. Context key should include scope/objective, relevant source content (including dirty/untracked inputs if relevant), contracts, graph/index revision, extractor/schema/config and budget settings. Verification key additionally includes command, toolchain, dependencies/lockfile, relevant environment, fixtures, policy and snapshot/evidence identities. Where dependency closure is incomplete, invalidate conservatively; missing graph does not prove no impact.

Reuse valid evidence only when the trusted runner permits reuse under the actual acceptance contract. Any change affecting a mandatory gate, command, tool version, dependency, fixture, environment or scope invalidates its cached result. Never reuse a transient network/environment failure as a permanent verdict; nondeterministic/runtime-sensitive checks require fresh evidence where specified. Preserve raw evidence, digest, provenance and freshness. Do not share cache across unrelated trust boundaries or persist secrets.

Prompt caching: arrange stable minimal instruction prefixes and tool schemas where the native provider supports caching; use dynamic bounded task data afterward. Do not assume cache hits, price discounts or interchangeable tokenizers across providers. Report cached-read/write units and usage only when exposed. Avoid custom provider integrations merely for caching.

**Exit:** restart/recovery with no full conversation replay, same-input reuse, changed-input invalidation including dirty worktree and policy changes, failed/stale evidence rejection. If existing repository state is sufficient, explicitly close new memory-engine work as unnecessary.

## 9. Phase P6 — Prompt, tool, and skill optimization

**OPT-11 — Reduce avoidable overhead without weakening instructions.**

1. Keep one canonical source for governance and role prompts. Use short role-specific instructions; avoid restating CORE rules in every prompt unless the runtime cannot resolve the pointer and the rule is essential. Verify that the final effective prompt still carries required constraints.
2. Load only applicable domain skills. Retain description-first discovery, existing five domain skills and current activation contract. Do not add a mandatory orchestration skill or router solely for token savings.
3. Expose only role-appropriate tools when supported. A Judge should not gain write access; Explorer must remain genuinely read-only even through shell/execute tools (audit the actual runtime enforcement, not merely role prose). Leader can request bounded evidence; worker needs implementation tools appropriate to scope. Restrict secret access and avoid permission widening. If a runtime cannot dynamically filter tool schemas, report that overhead rather than inventing unsupported configuration.
4. Preserve exact semantics of requirements, negative conditions, code and evidence. Compress verbosity, not meaning. Use concise structured outputs and references instead of replaying transcripts. Retain explicit exception and failure information.
5. Measure actual injected prompt, tool schema, skill payload, tool result and generated token contributions where visible. No universal context-window size, fixed provider model IDs or mandatory short response length.

**Exit:** prompt parity and protected-rule coverage, generated configuration tests, role permission tests, no additional default skill load, empirical overhead comparison.

## 10. Phase P7 — ORBIT pilot and cross-runtime validation

The provided archive `ORBIT_Final_Specification(1).zip` was inspected. `README.md`, `AGENTIC_HANDOFF.md`, `DECISIONS.md`, `OPEN_ITEMS.md`, `VALIDATION_REPORT.md` establish 100 accepted principles, a consolidated candidate specification, 100 unverified acceptance anchors, and P0–P7 work packages. Document-level approval, implementation permission, remote HEAD, runtime results, WCAG and benchmarks are not established by those files.

Use a read-only fixture derived from the actual authorized package. No modifications to ORBIT code, Figma, specifications or real student data in this pilot. Use references to existing files; do not bundle the full external project or hardcode its IDs in ASEP's generic implementation.

| Pilot scenario | Expected behavior |
|---|---|
| D-096 temporal resolver | Retrieve exact precedence rules, relevant constraints, acceptance refs and unresolved F-05. Approved incidental exception > permanent pattern > base; ambiguous overlapping amendments remain unresolved. No invented rule. |
| F-07 delegated reversible design | Retrieve transaction/isolation and event-related constraints; Leader can propose technical alternatives within approved scope. Real implementation remains unauthorized in read-only pilot. |
| F-02 / D-089 recovery | Institutional/human authority unresolved. Recovery remains disabled; no agent override. |
| D-081 / D-082 | Preserve human authority, candidate clauses, scope-specific supersession; never promote review-only text to binding contract. |
| P5/P6 frontend and motion | Retrieve relevant contract/test references only; no claim of backend integration, artistic approval or WCAG without evidence. |
| G0/G1/G2 acceptance | Preserve protected gates and deferral authority; no invented runtime acceptance. |

Verify that the generic context mechanism can handle IDs and cross-document references without modifying ORBIT's original source. If native ASEP trace annotations are absent, report mapping coverage and explicitly map only verified relationships in an external fixture/config. No project-specific parser in core without a demonstrated generic requirement.

For actual agent evaluations, use the user's configured frontier Leader and at least one alternative model/runtime configuration if authorized and available. The protocol must function without a particular model. Do not make paid calls without user authorization; simulated runtime tests verify mechanics, not frontier-model quality or savings. Report unavailable model tests as unproven. Use an existing ASEP workload or another authorized fixture for implementation-quality evaluation when ORBIT is read-only.

## 11. Empirical evaluation and acceptance gates

**OPT-12 — Measure real accepted work, not merely short prompts.**

Primary metric:

```text
leader_tokens_per_accepted_task = total Leader inference tokens / accepted task count
```

Numerator includes all Leader turns, failed attempts, retries, initial planning, delegated tool results fed into Leader context, and recovery/compaction where billed or counted by the runtime. Use provider-reported input/output/reasoning categories without double-counting overlapping fields. Cached inputs are not zero context tokens; record separate cached metrics and cost accounting. If actual usage is unavailable, report estimates separately and do not mix them in the primary measured metric. If accepted task count is zero, metric is undefined, not zero. A read-only retrieval task may be counted only under a predefined retrieval acceptance contract; never count it as accepted implementation.

Secondary metrics: accepted work rate, defect/escaped regression rate, mandatory gate coverage, Leader invocations, total tokens across all models, input/output/cache/reasoning counts when available, tool calls and duplicates, cost per accepted task where measured, wall time, rework, blocked/escalated tasks, context payload bytes/estimated tokens, context omission rate and resource overhead. Include model/provider/runtime version, profile and measurement source; do not hardcode cost.

### Paired comparison

| Configuration | Description |
|---|---|
| A | Current native-first branch behavior; actual default prompt and tools |
| B | Same baseline plus bounded context, concise output, prompt/tool improvements |
| C | B plus decision-centric routing, bounded delegation and exception-driven handoff |
| D | C plus verified checkpoint/evidence reuse and supported adaptive budget/cache controls |

Use identical task, initial snapshot, permission, acceptance criteria, model assignment (within each matched A–D comparison), toolchain, allowed resource envelope and fixture. Reset state between independent runs; distinguish cold/warm-cache experiments. Use balanced order and at least three repeated trials per configuration where practical, as in `docs/BASELINE_MEASUREMENT.md`. For broad default adoption, use its minimum ten real tasks across routine, cross-subsystem and high-assurance cases. For an initial feasibility pilot, smaller matched workloads are allowed but cannot justify general default changes. Perform ablation to distinguish savings due to routing versus compression versus cache. If different model assignments are tested, report those separately rather than attributing effects solely to ASEP.

Record raw measurements and actual acceptance evidence. Report median and sample size; no p95 from a tiny sample. No fabricated usage, test results, benchmarks or provider availability. Preserve telemetry opt-in and avoid storing prompts/secrets unnecessarily. Existing observability overhead must be measured rather than assumed negligible.

### Acceptance matrix

IDs below are proposed change obligations; integrate into existing ASEP PRD/TDD/traceability using canonical tags/IDs after checking collisions. Avoid a competing requirements system.

| Gate | Mandatory acceptance evidence |
|---|---|
| AC-01 Native-first | Trivial task path does not require new orchestration/context/skills; existing direct path regression tests pass. |
| AC-02 Model neutrality | Generated config preserves user-selected models; no provider-name logic or mandatory provider SDK; equivalent contracts for differing configured roles. |
| AC-03 Authority | Human-only blocker cannot be waived by Leader, worker, Judge, cache or budget; trusted runner remains sole `ACCEPTED` issuer. |
| AC-04 Routing | Scope and rigor remain independent; required independent review cannot be bypassed; unavailable capabilities explicit. |
| AC-05 Context correctness | Binding required refs and all relevant impact/unmapped data are represented; deterministic, cycle-safe and snapshot-bound; no silent omission. |
| AC-06 Budget | Actual emitted representation measured/estimated honestly; required-over-budget case explicit; no hard-limit claims from heuristic alone. |
| AC-07 Execution | Ready dependency ordering, independent task isolation, bounded retries, interrupted state recovery and no unnecessary Leader wakeups where supported. |
| AC-08 Messaging | Existing protocol/native transport reused; compact evidence-bound report; unauthorized/malformed/stale messages rejected. |
| AC-09 Durable state | Resume without replaying full chat; no second source of truth; recoverable checkpoint and approval preservation. |
| AC-10 Reuse | Valid same-input reuse, invalidation for relevant change, no stale or failed acceptance evidence. |
| AC-11 Prompt and permissions | Conditional skill activation and permission enforcement; generated configuration/install regression; protected rules retained. |
| AC-12 ORBIT pilot | Correct source authority, F-02/F-05 blocking behavior, no unauthorized writes or invented acceptance. |
| AC-13 Measurement | Reproducible paired baseline and candidate results, actual vs estimated vs unavailable separated, all failures counted. |
| AC-14 Quality | All in-scope mandatory checks pass with evidence; no lowered test/contract thresholds; remaining gaps explicit. |
| AC-15 Adoption | Demonstrated improvement in measured Leader tokens per accepted task without lower assurance/acceptance quality; total resource trade-offs reported. If not demonstrated, optimized mode remains opt-in or unproven. |

Suggested experimental target, **not a binding threshold**: reduce median Leader tokens per accepted task by 50% on a matched structured workload, with no lower required-gate coverage or acceptance quality. Establish real baseline and get approval before adopting a numerical target as a hard contract. A smaller positive result may justify a scoped opt-in mode. If the optimized configuration costs more overall or introduces material complexity, document the trade-off rather than declaring victory.

## 12. Implementation, verification and delivery discipline

Follow current ASEP activation contract. This change is cross-cutting and warrants scoped PRD/TDD updates, tests and traceability; do not force such paperwork on every future lightweight task. Preserve current canonical policy IDs, role permissions and trusted acceptance semantics. Inspect `Cargo.toml`, pinned toolchain and actual tests before execution. Use existing offline/locked build path and targeted tests for changed modules; do not claim commands passed until executed. Apply full CI only if explicitly requested or applicable acceptance contract requires it.

For each work package:

1. Record current source baseline, gap and exact acceptance condition; reuse existing implementation where possible.
2. Implement smallest coherent change, update canonical schema/config/template/doc as necessary, add regression and negative cases. Do not introduce dependencies merely for convenience.
3. Run actual targeted checks; use `asep affected` only when impact is uncertain or explicitly required, `asep check` when ASEP contracts apply, and existing scoped trusted acceptance where applicable. Verify flags with current CLI help. Use independent review for required high-risk/evidence obligations.
4. Record command, exit code, snapshot, evidence path/digest and uncovered obligations. Mark missing mandatory evidence `UNPROVEN`/equivalent, never fabricated `PASS`.
5. Continue unrelated ready work until all authorized obligations are closed or blocked with precise reasons. Do not repeatedly run unchanged validation.

### Expected deliverables

- Updated ASEP source, canonical policy/prompt/config generation and tests; no ORBIT implementation changes.
- Existing `docs/PRD.md`, `docs/TDD.md`, applicable decision/traceability records and user-facing configuration documentation updated coherently, without duplicate specification layers.
- Inventory and completion ledger mapping OPT-01–12 and AC-01–15 to actual file:line, change, test/evidence and status (`PASS`, `FAIL`, `UNPROVEN`, or justified non-applicability where contract permits).
- Paired benchmark report with raw results, measurement provenance, cold/warm distinction, uncertainty and economic/quality trade-offs. Retain or extend existing baseline-results artifacts rather than creating unrelated dashboards.
- ORBIT read-only pilot results, mapping limitations and preserved authority boundaries.
- Final concise engineering handoff: commit and working-tree identity, changed files, tests actually executed, measured Leader savings (if available), remaining blockers, runtime support limits, and whether the optimized mode is opt-in, eligible for default consideration, or unsupported.

### Explicit stop conditions

Stop affected work for unknown source authority, missing permission, unsupported runtime control, material security boundary change, unresolved user policy, contradictory binding requirements or exhausted hard budget. Escalate with exact evidence, alternatives/trade-offs and requested decision. Do not block unrelated authorized tasks. No acceptance claim if the required runner/environment is unavailable.

## 13. Definition of done

The change is complete only when the relevant AC-01–15 obligations have been verified against the actual code and applicable acceptance contract, or remaining work is explicitly recorded as unproven/blocked rather than called complete. Adoption as default is a separate evidence-based decision, not implied by implementation.

The final architecture must preserve ASEP's simplification: a native-first engineering protocol with optional deterministic intelligence, not a new agent framework. Leader intelligence is reserved for material delegated decisions; ordinary work flows through the cheapest authorized and sufficiently reliable mechanism. The system optimizes **accepted engineering outcomes per Leader token**, not short output at the expense of correctness.

---

**Preparation limitations:** This directive was grounded in the inspected branch files and ORBIT archive, but does not pin a verified live commit SHA, execute a build, modify either repository, test provider controls, or measure actual token savings. Proposed policy names, logical schemas, workflow labels, repair count and numerical target are design proposals to reconcile with existing code and validate empirically, not pre-existing capabilities or approved mandatory defaults.
