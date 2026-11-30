# CHECKLIST Scenario Checklist — Verification Checklist Document

Enabled when the scenario parameter is `checklist`. Checks whether a cumulative acceptance/verification checklist document — one entry per criterion, machine-checkable status, evidence and revision binding — contains the following content and assesses its completeness. Distinct from `tcd` (test-case documents describing scenario coverage with inputs and expected results): `checklist` reviews acceptance checklists whose entries are verified against an implementation, input, or external target with recorded status, evidence, and failure history.

## Core Questions (editors must address)
1. Is every criterion verifiable as written (observable result + executable check or observation + evidence target)?
2. Can a machine decide each entry's state (status enum, evidence-for-pass, revision binding on what was verified)?
3. Is coverage cumulative and traceable (each criterion sourced from a task or finding; every new finding adds a criterion)?
4. Does repeated failure escalate to a human decision instead of silently retrying?

## Key Focus
Executable criteria + evidence/revision binding + cumulative coverage + failure escalation & decision linkage

## Required Content — count-based scoring: each applicable item adds 1 to the denominator, a satisfied item adds 1 to the numerator, a missing or under-specified item is unmet, and N/A items (justified in the report) are excluded from both.

### Entry Skeleton (each checkbox in this section counts once per checklist entry defined in the document)
- [ ] **Stable ID**: Does every entry carry a unique stable ID (C001, C002, ...)?
- [ ] **Source**: Is every criterion traced to its originating task or finding ID?
- [ ] **Criterion**: Does each entry state an observable required result — a generic instruction to reread the task table is not an acceptance check?
- [ ] **Check**: Is the exact command or observation declared (medium/heavy suites allowed here, unlike task tables)?
- [ ] **Target**: Is the verification target declared (`implementation` / `input` / `external`)?

### Status, Evidence & Revision
- [ ] **Status Enum**: Do statuses come from the declared enum (`pending`/`pass`/`fail`/`blocked`/`not_applicable`/`waived` or declared variant)?
- [ ] **Evidence on Pass**: Does every `pass` entry cite concrete evidence?
- [ ] **Revision Binding**: Do passing `implementation`/`input` entries record a `sha256:` revision of what was verified, with `external` entries using `none`?
- [ ] **Revision Currency**: Is the rule stated that later scope changes invalidate a passing revision and reopen the entry?
- [ ] **Escape Hatch Discipline**: Do `not_applicable` and `waived` entries require evidence plus a `source=<source>; reason=<reason>; evidence=<evidence>` disposition?

### Failure Handling
- [ ] **Cumulative Failure Count**: Is a non-negative per-entry failure history recorded, counting at most one failure per entry per verification batch (reruns within a batch do not multiply)?
- [ ] **Escalation Threshold**: Is the declared threshold stated at which the entry becomes `blocked` and a human decision row is raised?
- [ ] **Decision Board Linkage**: Does a pending decision row match the linked blocked entry's current failure count, and does a resolved row record `source`/`decision`/`evidence` while remaining as history?
- [ ] **Release Rule**: Is it stated that a resolved decision re-opens the criterion as `pending` for re-verification (or a justified terminal status) and clears the blocker only when no pending decisions remain?
- [ ] **Pending Budget**: Is a cap on concurrent pending decisions declared, with the stop rule when it is exceeded?

### Cumulative Coverage
- [ ] **One Entry per Criterion**: Does every acceptance criterion have exactly one cumulative entry (no duplicates, no orphans)?
- [ ] **Findings Add Criteria**: Is the rule stated that every review finding becomes a checklist entry?
- [ ] **Verification Tier Ownership**: Where the governing protocol separates execution from verification, does this checklist own the formal verification suites (medium/heavy automated suites, built-`dist` canary deployment, device acceptance), with them absent from execution task tables? Where no such separation is declared, is the checklist's owned verification scope stated explicitly?
- [ ] **Completion Predicate**: Is completion defined mechanically — every entry `pass`/`not_applicable`/`waived` with justified dispositions, final review clean, and final revision matching the current implementation scope?

## Completeness Issue Markers
- Criteria phrased as generic instructions instead of executable checks ("review the code", "reread the task table")
- `pass` without evidence, or without the revision binding of what was verified
- `waived`/`not_applicable` without source/reason/evidence (silent skips)
- No cumulative failure history — failed verifications retry forever without human escalation
- Duplicate criteria, or entries with no source linkage to a task or finding
- A completion claim while any entry is still `pending`/`fail`/`blocked`
