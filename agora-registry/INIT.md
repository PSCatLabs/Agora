# Implement Registry · Codex / Claude Code

Work in the new agora-registry project workspace. Your objective is application and provider distribution. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release G unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Resolve versioned names to immutable bundles, provenance, permission requests, dependencies and compatibility ranges. Support pinning, staged installation, withdrawal and rollback.

Begin with a local index and digest-pinned artifacts in an existing store. Verify trust and show permission changes before installation. Keep install separate from execution.

Integration targets — commons, vault (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### G · Live authoring

Begin with a local index and digest-pinned artifacts in an existing store. Verify trust and show permission changes before installation. Keep install separate from execution.

Budget 4–8 days / 145–360k.

## Acceptance and failure tests

- Install the Tonight app offline from a cached bundle, upgrade, then restore a prior release with its state migration plan.
- Reject substituted artifacts, unapproved publishers, incompatible runtimes and an upgrade requesting broader permissions.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No public marketplace required. Registry distributes software. Speakeasy distributes subscribed data. Share integrity primitives where practical.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
