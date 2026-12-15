# Implement Dispatch · Codex / Claude Code

Work in the new dispatch project workspace. Your objective is resource pools and placement. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release E unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Expose a pool with the same execution contract as a worker. Filter by mandatory constraints first. Rank remaining candidates by availability, locality, cost and load. Track reservations and attempt IDs.

Build a deterministic scheduler with a fake clock, two workers and a reservation race. Add worker-side admission, expiry, cancellation, retry class and per-principal quotas.

Integration targets — commons, kiln (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### E · Distributed work

Implement a two-worker constrained scheduler with deterministic placement and reservations.

Budget 3–6 days / 110–275k.

### H · Resilience pilot

Add pool aggregation, quotas, durable reconciliation, fairness metrics and failure injection.

Budget 3–6 days / 110–260k.

## Acceptance and failure tests

- Make the cheapest worker ineligible by locality. Pick the other worker, show the selection reason and verify direct invocation still works.
- Lose an acknowledgement after execution. Reconcile the job ID before retrying. A non-idempotent task must surface uncertain outcome rather than repeat silently.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No mandatory proxy for direct resources. Do not equate observed free capacity with a reservation.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
