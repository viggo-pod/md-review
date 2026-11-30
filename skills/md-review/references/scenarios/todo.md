# TODO Scenario Checklist — Task Registry & TODO Document

Enabled when the scenario parameter is `todo`. Checks whether a protocol-managed task document — a global task registry, a unit task table, or a review-findings round file — contains the following content and assesses its completeness. Section groups apply to the role the document declares for itself; the other groups are N/A (justified in the report). Distinct from `tld` (a generic planning task list): `todo` reviews machine-checkable task authorities whose state, evidence, and disposition fields are protocol-governed.

## Core Questions (editors must address)
1. Can task state be read and advanced mechanically (one sole state source, a declared status enum, no duplicate canonical tables or Markdown task checkboxes)?
2. Is every terminal status evidence-backed (`resolved` carries evidence; `ignored`/`deferred`/`waived` carries source + reason + evidence)?
3. Are authoritative inputs, implementation scope, and revisions declared precisely enough that concurrent work cannot overlap or drift?
4. Does every blocked item state what unblocks it (blocker type, blockers, resume condition, decision escalation)?

## Key Focus
Single state authority + evidence-bound terminal states + scope & revision binding + blocker/resume semantics

## Required Content — count-based scoring: each applicable item adds 1 to the denominator, a satisfied item adds 1 to the numerator, a missing or under-specified item is unmet, and N/A items (justified in the report) are excluded from both.

### Managed Authority
- [ ] **Managed Marker**: Does the document declare its managed marker and schema version so tooling can recognize and check it?
- [ ] **Sole State Source**: Is the marked table declared the only task-state authority, with additional canonical task tables and Markdown task checkboxes excluded?
- [ ] **Record Identity**: Does every unit/task/finding carry a unique stable ID (unit name, T-ids, F-ids)?
- [ ] **Empty-Value Convention**: Are empty values written `none` and empty arrays `[]` (never blank cells)?

### Registry Record (when the document is a global registry; each checkbox in this section counts once per registry record defined in the document)
- [ ] **State & Phase**: Does every record carry an explicit state and phase from declared enums (e.g. `pending`/`active`/`paused`/`blocked`/`deferred`/`complete`; phases in a declared order)?
- [ ] **State Coherence**: Are cross-field state invariants satisfied (a `pending` unit holds only `pending` tasks and findings; declared phase-state requirements hold, e.g. `pending` requires `plan` and `complete` requires the verification phase; active records keep hierarchy coherence — exactly one active stage in an active delivery where the model declares one)?
- [ ] **Routing Fields**: Are the current input/report document, round number, and result declared per record?
- [ ] **Authoritative Inputs**: Are inputs listed as a JSON string array of `path:<repo-relative>` or versioned `external:<identifier>@<version>` entries — no project-root paths, absolute paths, parent traversal, or duplicates?
- [ ] **Input Revision**: Is the input revision recorded as `sha256:<digest>`, with the rule that input changes invalidate it?
- [ ] **Implementation Scope**: Are exact write scopes declared as `path:` entries (plus `external:` where allowed), following the same path rules?
- [ ] **Dependencies**: Are dependencies declared, required to exist, and required to complete before execution starts?
- [ ] **Lineage & Freeze Fields**: Are repair-lineage and scope-freeze fields declared where the governing protocol uses them (e.g. a source unit linking a repair to the unit it fixes, a frozen revision recorded when verification freezes the implementation scope)?
- [ ] **Blocker Fields**: Are blocker type (`none`/`unit`/`shared`/`external`/`decision` or declared variant), blockers, resume condition, and disposition present with `none` defaults?
- [ ] **Concurrency Rule**: Is concurrent work restricted to non-overlapping `path:` scopes (equal and ancestor-descendant paths treated as overlapping)?

### Task Table (when the document carries the task table; each checkbox in this section counts once per task table defined in the document)
- [ ] **Column Contract**: Does the task table use one consistent declared column set (ID, task, check, status, evidence, disposition at minimum), applied to every row?
- [ ] **Status Enum**: Do all statuses come from the declared enum (`pending`/`in_progress`/`blocked`/`resolved`/`ignored` or declared lifecycle variant)?
- [ ] **Evidence on Resolution**: Does every `resolved` task cite concrete evidence?
- [ ] **Ignored Disposition**: Does every `ignored` task record `source=<source>; reason=<reason>; evidence=<evidence>`?
- [ ] **Check Tiering**: Where the document's declared protocol imposes a light/verification split, do open tasks carry only execution-only light checks (syntax, type, lint, static analysis, source inspection), with medium/heavy suites (`npm test`, Playwright, E2E, integration, full regression, device acceptance) reserved for verification/checklist documents? Where no such split is declared, are medium/heavy check results and their evidence owned and recorded at the task level per the declared protocol?
- [ ] **Check Kinds & Unavailable Semantics**: Are check kinds declared with their own result rules — including which kinds may report `not_available`, and which failed/blocked/unavailable outcomes require a next-step repair plan (e.g. semantic/typecheck/mock kinds with `not_available` restricted to typecheck)?
- [ ] **Baseline Preservation**: Are `resolved`/`ignored` items kept as the historical baseline of the round-1 input?

### Findings & Evidence (when the document records findings or completion evidence; each checkbox in this section counts once per findings or evidence table defined in the document)
- [ ] **Finding Contract**: Does each finding record expected behavior, actual behavior, scope, evidence, status, resolution evidence, and disposition?
- [ ] **Finding Linkage**: Does every finding link to its source task or checklist entry, and do round files contain at least one finding with contiguous round numbering (a clean review creates no round file)?
- [ ] **Evidence Binding**: Is completion evidence bound to a revision (`git:<commit>` or `sha256:<scope-digest>`), validated in format, and compared to the current worktree unless archived?
- [ ] **Review & Audit Fields**: Do evidence records carry review/audit state (`pending`/`clean`) with `clean` requiring a stated inspected revision?

### Blocking & Decisions
- [ ] **Pause Semantics**: Is `paused` reserved for an explicit user stop?
- [ ] **Blocked Semantics**: Does `blocked` record the unmet condition, blocker type, and resume condition?
- [ ] **Decision Escalation**: Do exhausted verifications raise a decision-board row (pending rows counted toward a stop threshold, resolved rows kept as history with source/decision/evidence, release rule stated)?

## Completeness Issue Markers
- Terminal statuses without evidence (`resolved` with `none` in Evidence)
- `ignored`/`deferred`/`waived` without a `source=...; reason=...; evidence=...` disposition
- Markdown task checkboxes duplicating the canonical table (two competing state authorities)
- Medium/heavy suites listed as task-level light checks where the declared protocol imposes the light/verification split (verification leaking into execution)
- Dependencies referencing unknown units, or execution starting over incomplete dependencies
- Scope paths that are project-root, absolute, traverse parents, or duplicate across concurrently active records
- Blocked rows with no resume condition (the unit can never unblock)
