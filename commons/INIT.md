# Implement Commons · Codex / Claude Code

Work in the new commons project workspace. Your objective is peer daemon and provider contract. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release C unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Own peer identity, membership, discovery, scoped grants, provider registration, resource resolution, lease lifecycle, events and audit. Define interfaces independent of any particular transport.

Implement a local CLI and subprocess provider protocol over a private socket or pipe. Register a fake display and a dataset adapter. Add pinned remote peers, optional LAN hints and explicit rendezvous after the local tests.

Integration targets — Standalone core. Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### C · Local runtime

Ship local provider registration, a fake publication, a fake display, CLI calls and conformance vectors.

Budget 4–7 days / 150–320k.

### D · Agent to device

Add paired peers, authenticated resource discovery, scoped grants, lease fencing and reconnect tests.

Budget 5–9 days / 200–450k.

### H · Resilience pilot

Exercise opt-in LAN discovery, Internet rendezvous, relay fallback, identity rotation and partition recovery.

Budget 5–10 days / 210–500k.

## Acceptance and failure tests

- Swap two providers of the same kind without changing a client. Run a display-only node and a dataset-only node. Restart one and verify old registrations expire.
- Deny unpaired requests, cross-owner handles and expired leases. Test duplicate acquisition after a lost response and reject a stale fencing token.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

Keep large payloads, UI state and scheduling policy outside. Prefer the proven Speakeasy transport adapter where appropriate. No required cloud directory.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
