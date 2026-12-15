# Implement Atelier · Codex / Claude Code

Work in the new atelier project workspace. Your objective is persistent application authoring. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release G unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Persist application IDs, versioned components, typed bindings, view definitions, state schemas and ownership. Provide inspect, propose, validate, commit and rollback operations.

Represent Tonight as a versioned app with a list and selected-show detail. Add a second view while running. Store immutable revisions and apply updates with expected-revision checks.

Integration targets — commons, stage (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### G · Live authoring

Implement a persisted application revision, a second live view and transactional edit and rollback.

Budget 6–12 days / 250–580k.

### H · Resilience pilot

Exercise schema migrations, permission diffs, concurrent edits and crash recovery.

Budget 3–6 days / 120–270k.

## Acceptance and failure tests

- Agent A creates an app and disconnects. Authorized B adds a filter. Preserve selection on two displays and undo the edit without restarting the application.
- Reject a stale edit, incompatible state migration and privilege expansion. Crash halfway through commit and recover a consistent revision.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

Keep executable bundle approval separate from data edits. One application can have zero, one or several surfaces.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
