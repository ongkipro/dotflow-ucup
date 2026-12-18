# Dotflow — DE-01 handover

Status: DE-00 design freeze completed in prior delivery; runtime implementation pending. This repository currently contains the handover only; import the original source and contract packages before coding.

## Required inputs
- DOTFLOW-CONTEXT-FIRST-MVP-01-04.zip (177-file baseline)
- DOTFLOW-DE00-CONTRACT-FREEZE.zip (30-file specification bundle)

Keep extracted directories as siblings: `dotflow-mvp01-04-context/` and `dotflow-de00-freeze/`. Read the baseline AGENTS.md and the freeze README.md, REPORT.md, SEMANTICS.md, ACCEPTANCE.md, schemas and manifest. Verify FREEZE-MANIFEST.json and locked oracle hashes before implementing. Never regenerate expected results to pass tests.

## Next task: DE-01 only
Implement a generic bounded simulation kernel/compiler in an isolated Dotflow-owned directory. Preserve the baseline and frozen contracts. Run actual tests against the 28 warehouse command attempts, 33 expression vectors, 4 effect vectors and applicable acceptance families. Test authorization, evidence, atomic rollback, idempotency, stale context and resource bounds. Report exact commands, results, changes and unresolved blockers. Stop at the DE-01 acceptance gate; do not implement DE-02 or MVP-05.

## Evidence and limits
Prior reports record 274 legacy local checks and 205 DE-00 design checks; these are historical, not fresh runtime verification. 28 legacy browser tests were blocked. Native CLI integration and independent audit remain unverified. No DE-01 runtime exists in the freeze. Preserve Context-First, Conversation-First, Experience-on-Demand. Never access or modify Dotfiles, global configuration or unrelated repositories.

## Pi CLI
Open only this project workspace. Explicitly instruct the agent to read this handover and the imported contracts. Use a capable reasoning model actually available in your provider; verify via `pi --list-models`. Do not begin implementation until source import and hash verification succeed.
