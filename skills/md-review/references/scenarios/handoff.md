# HANDOFF Scenario Checklist — Handoff Record & Contract

Enabled when the scenario parameter is `handoff`. Checks whether a handoff document — a contract defining the handoff envelope and state machine, or a Markdown record embedding handoff JSON envelopes, execution/review/verification packets, and verification receipts — contains the following content and assesses its completeness. Scope note: the path gate accepts a single `*.md` file, so this scenario reviews handoff contracts and handoff records written as Markdown (including JSON embedded in fenced blocks); sidecar record files (e.g. `handoffs/*.json`) are verified by reference for existence only, never reviewed as subjects.

## Core Questions (editors must address)
1. Can the receiving session start work without redesigning context (identity, roots, authoritative inputs, revisions, scope, dependencies, checks, and acceptance criteria all in the envelope)?
2. Is the state machine decidable and monotonic (declared states, allowed transitions, one writer per transition, no dead ends)?
3. Is completion attestation tamper-evident (issued digest, return digest, receipt written outside the agent's write scope, no self-attestation)?
4. Does every drift path have a defined outcome (revision/scope/dependency/acceptance drift → expired, not silently tolerated)?

## Key Focus
Complete envelope + machine-judgeable state machine + digest-chained attestation + drift expiry

## Required Content — count-based scoring: each applicable item adds 1 to the denominator, a satisfied item adds 1 to the numerator, a missing or under-specified item is unmet, and N/A items (justified in the report) are excluded from both.

### Envelope Identity (each checkbox in this section counts once per handoff envelope defined in the document)
- [ ] **Handoff ID**: Does every handoff carry a unique ID with a declared grammar (allowed charset, max length, leading character, no trailing dot)?
- [ ] **Framework Binding**: Is the owning framework or adapter declared explicitly (never silently assumed), together with the envelope schema version?
- [ ] **Workspace Paths**: Are the project and implementation roots stated as absolute paths, with the authority store excluded from implementation-agent filesystem capability?
- [ ] **Task & Stage Identity**: Do task, delivery, stage/round, and state fields appear (with declared `none` values where a dimension is not applicable)?

### Scope & Inputs (each checkbox in this section counts once per handoff envelope defined in the document)
- [ ] **Input Revision**: Are authoritative inputs mapped to `sha256:<digest>` revisions inside the envelope?
- [ ] **Implementation Scope**: Is the exact write scope declared as `path:` entries, with writes outside the scope a violation?
- [ ] **Dependencies & Blockers**: Are dependencies and blockers declared, with empty arrays as `[]`?
- [ ] **Required Checks**: Are check commands exact — with medium/heavy verification withheld from execution packets and reserved for verification where the governing protocol imposes that separation, and check ownership otherwise following the declared protocol?
- [ ] **Acceptance Criteria**: Is each criterion binary and decidable (no qualitative descriptors)?
- [ ] **Base Commit**: Is the base commit recorded so the changed file set can be computed exactly?

### State Machine
- [ ] **States Enumerated**: Are all states declared (forward states plus terminal failure states such as `expired`, `conflict`, `blocked`)?
- [ ] **Allowed Transitions**: Is the forward chain declared explicitly (issue → accept → work → return → verify or declared variant), including which failure transitions exist?
- [ ] **Single Writer**: Is it stated that only the orchestrating session creates the issued state and records verification, and that agent reports do not change task/unit state?
- [ ] **State History**: Does the envelope keep a per-transition history (state, actor, timestamp)?
- [ ] **Drift Rule**: Is revision, scope, dependency, or acceptance drift defined to expire the handoff, with expired/conflict/blocked states unable to support completion?
- [ ] **Single Active Handoff**: Is at most one handoff per task allowed in the issued/accepted/working states?

### Issuance & Attestation (each checkbox in this section counts once per handoff envelope defined in the document)
- [ ] **Issued Digest**: Is the canonical issued-envelope digest recorded at issuance so later returns can be chained to it?
- [ ] **Return Record**: Does the return echo the issued digest and carry the implementation commit, scope digest, exact changed file set, every required check with exit code/output digest/revision, findings, and summary?
- [ ] **Clean-Worktree Gate**: Does return acceptance require a clean worktree outside the handoff and verification-receipt paths?
- [ ] **Verification Receipt**: Is the receipt written outside the implementation scope, carrying the handoff ID, issued digest, verifier identity/time, canonical return digest, and evidence digest (plus per-check results where verification checks exist)?
- [ ] **No Self-Attestation**: Is it stated that the handoff file cannot attest its own verification?

### Packets & Reports (when the document defines agent packets)
- [ ] **Packet Completeness**: Does each packet state role, identifiers, objective, workspace roots, authoritative inputs and precedence, boundaries/non-goals, allowed reads/writes, forbidden writes, acceptance checks, evidence requirements, and stop conditions?
- [ ] **Report Contract**: Does each role have a required report field set with terminal result enums (e.g. `completed|partial|blocked|failed`, `clean|findings`, `pass|fail|blocked`)?
- [ ] **Open-Work Rule**: Is it stated that unsupported completion claims stay open and partial coverage counts as incomplete verification, with `ignored`/`waived` requiring an explicit decision source?

## Completeness Issue Markers
- Envelope without an issued digest or state history (returns cannot be chained to what was issued)
- Acceptance criteria phrased qualitatively (no binary judge possible)
- Medium/heavy verification suites embedded in an execution packet's required checks
- Verification receipt (or authority store) inside the implementation scope the agent can write
- Failure transitions undefined (dead ends: blocked/conflict states with no release or expiry path)
- A handoff declaring its own verification inside the same envelope (self-attestation)
