# Dotflow — Master Handover
Status: roadmap and product intent; DE-00 freeze historically delivered, DE-01 pending. This document supplements HANDOVER.md, not the frozen technical contracts.

## Mission
Build a portable, independent AI skill that enables a nontechnical product owner to understand, discover, design, compare and experience business logic, system flows, user flows and UI/UX before committing to production development. Also support on-demand invocation during existing development when a decision or workflow is unclear. Success means the owner understands the work and consequences, not merely that a prototype looks convincing.

## Non-negotiable boundaries
- Never modify or access Dotfiles. Keep all work inside the Dotflow repository. No global configuration changes.
- Support two eventual profiles: standalone general AI agents (Pi, Codex, AGY and others), and optional Dotfiles-enhanced collaboration. Both must retain equivalent core capabilities and be usable together without duplicate ownership. Integration is a future verified capability, not a current claim.
- Dotflow is a discovery and decision-support layer, not a production backend, database or automatic authorization to implement business policy.
- Prefer conversation; do not force users to open HTML, review every screen, or supply technical specifications they do not understand.

## Target capabilities
1. Entry and scope: detect greenfield vs existing project, inspect authorized project evidence, identify relevant roles, business goals, constraints, dependencies and missing facts.
2. Context intelligence: explain who is doing what, why, current state, goal, decision, alternatives and consequences before asking questions. Reuse known context without repetition.
3. Business discovery: research relevant workflows and UX patterns, distinguish verified facts, assumptions, proposals, unknowns and approved rules; cite evidence where available. Do not invent policies.
4. Flow design: map roles, handoffs, states, permissions, data inputs, dependencies, exceptions and completion evidence. Explain why each field and action exists; avoid duplicate entry and unnecessary UI.
5. Decision advisory: compare meaningful alternatives under equivalent initial conditions, recommend one with rationale, tradeoffs and downstream impacts. Ask only consequential unresolved questions. Example values are synthetic, not approved policy.
6. Experience delivery: automatically select Explain (chat), Simulate (focused dynamic scenario), or Experience (interactive prototype). Escalate only when needed. Standalone artifacts must be understandable without chat history.
7. Dynamic scenario generation: generate structured scenarios from new development cases without manually coding a simulator per case. Use a bounded compiler and reusable runtime operations; unsupported behavior must be explicit.
8. Adaptive UX composition: choose suitable lists, action workspaces, timelines, side panels, guided flows, boards, exception inboxes or comparison views based on user work, not menu names. UI and simulation share authoritative state.
9. Automated validation: test normal, negative, boundary and exception paths; permissions, evidence, state transitions, atomic rollback, retry/idempotency, resource bounds, stale decisions and invariant preservation. Freeze expected outcomes before execution; never rewrite tests just to pass.
10. Decision records and development handoff: preserve context, rationale, approval status, assumptions, unresolved issues, evidence and downstream implications. Produce usable inputs for PRD, development kit and existing implementation without silently approving production changes.
11. Portability: verify installation, invocation, context exchange and collaboration on real supported agent environments. Keep provider/model selection configurable and avoid provider-specific core logic.

## Architecture
Context Intelligence -> Dynamic Scenario Generator -> Scenario Compiler -> Universal Simulation Runtime -> UX Experience Composer -> Automatic Validation & Audit -> Conversation-First Delivery -> Decision/Handoff.
AI proposes scenarios and UX; the compiler checks supported contracts; runtime executes bounded deterministic operations; independent expectations evaluate observations. No arbitrary generated code execution. Keep authority, evidence and decision freshness separate. Existing follow-up and parent-task simulators are regression references, not the desired final architecture.

## Roadmap and gates
- MVP-01 Entry/scope and MVP-02 records/advisory: historically implemented; reverify baseline.
- MVP-03 interactive experience and MVP-04 automated validation: historically implemented with two case-specific simulators; expand via DE stages below.
- DE-00: technical contract freeze. Import original package, verify manifest and oracle hashes. Do not alter frozen contracts silently.
- DE-01: generic compiler/kernel; implement only frozen semantics; run applicable vectors and warehouse traces. Stop at acceptance gate.
- DE-02: dynamic scenario generation; demonstrate generation from previously unseen domains without runtime code changes. Reject unsupported operations transparently.
- DE-03: adaptive experience delivery; demonstrate conversation-first explanation and focused interactive views using shared state. Validate accessibility and user comprehension.
- DE-04: automatic audit and integration; verify independent expectations, bounded repair, decision records, regression and failure reporting.
- DE-05: end-to-end acceptance; test unseen cases across domains, including existing-project invocation, with actual user comprehension and browser evidence.
- MVP-05: portability and optional collaboration; only after preceding gates. Test actual Pi/Codex/AGY environments as available, without touching Dotfiles. Any unavailable environment remains BLOCKED, not PASS.
- Release readiness: verified package, reproducible installation, usage examples, documented limitations, clean source, regression evidence and user acceptance. No release claim based solely on design or synthetic demonstrations.

## Acceptance targets
A user with no prior domain knowledge can explain the workflow, role responsibilities, choice and consequences after a Dotflow session. The agent researches and recommends before asking; no irrelevant decisions. New supported scenarios require data/specification changes only, not custom simulator code. Equivalent alternatives share initial conditions. Unsupported or unknown rules are surfaced. Tests cannot self-certify evidence. UI actions agree with runtime state. Decision records become stale when relevant context changes. Existing functionality remains intact. Actual test outcomes are distinguished from planned, blocked and unverified tests.

## Historical evidence and blockers
Prior reports state 177 baseline files, 274 local checks, 28 blocked browser scenarios, 205 DE-00 design checks, 10 contracts, 26 acceptance families, 28 warehouse command attempts, 33 expression vectors and 4 effect vectors. These are historical reports, not fresh verification. Native CLI compatibility, independent audit, browser execution and generic runtime are not yet proven. The earlier warehouse chat demonstration was conceptual. Import original packages before coding; repository documentation alone is insufficient.

## Operating procedure for the next agent
Read this document, HANDOVER.md, imported baseline AGENTS.md, DE-00 README, SEMANTICS, ACCEPTANCE, REPORT, schemas and manifest. Verify repository state and hashes. Report discrepancies instead of guessing. Work one stage at a time; maintain traceability from requirement to test to result. Review and audit before advancing; record actual commands, failures, limitations and next gate. Do not silently expand scope or modify Dotfiles. Use English technical artifacts and accessible Indonesian explanations for the owner.
