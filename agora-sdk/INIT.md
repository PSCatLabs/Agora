# Implement Agora SDK · Codex / Claude Code

Work in the new agora-sdk project workspace. Your objective is client bindings and conformance. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release G unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Generate or hand-maintain ergonomic clients from the Commons contract. Publish error mapping, cancellation behavior and test vectors. Start with Rust and Python for Twiddle.

Keep initial bindings in Commons. Extract only when a second consumer needs independent release cadence. Provide a fake provider harness and versioned examples.

Integration targets — commons (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### G · Live authoring

Keep initial bindings in Commons. Extract only when a second consumer needs independent release cadence. Provide a fake provider harness and versioned examples.

Budget 3–6 days / 110–260k.

## Acceptance and failure tests

- Run identical lifecycle scenarios from both languages and compare normalized traces. Include a custom dataset resource without a core change.
- Exercise unknown fields, unsupported major versions, timeouts, cancellation and partial results. Preserve opaque handles losslessly.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No alternate wire definitions. Commons remains authoritative for protocol semantics.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
