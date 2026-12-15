# Implement Twiddle Scene · Codex / Claude Code

Work in the existing jeromebanks/twiddle checkout. Your objective is domain producer and offline reader. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release A unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Own collection, deduplication, event identity, time zones, enrichment, cancellation and source policy. Publish a reviewed export of the existing dataset.json. Keep private source evidence separate from distributed content.

Read docs/SCENE-ARCHITECTURE.md and the actual loader. Build fictional fixtures with the current serializer. Use TWIDDLE_SCENE_DATASET to bind a separate subscriber root. Add an explicit subscribed mode where refresh triggers sync and cannot launch the builder.

Integration targets — speakeasy (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### A · Local board

Create fictional edition fixtures and a deterministic offline query test against the current reader.

Budget 1–2 days / 30–75k.

### B · Peer exchange

Implement the subscribed profile, separate sync action, validation and atomic activation.

Budget 1–2 days / 40–95k.

### F · Intelligence and messaging

Add the source-adapter and approval contract plus one authorized, recorded input connector. Keep source credentials producer-only.

Budget 3–6 days / 120–300k.

## Acceptance and failure tests

- Exercise scene list against two updates including a cancellation. Verify stable IDs or document a deterministic mapping. Assert zero collector subprocesses and network calls during listing.
- Reject incomplete, future-schema and malformed inputs without losing the prior view. Confirm local build mode still works and optional playback is separate.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No collector credentials, raw email, private venue details or source logs in exports. Add approved connectors one at a time.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
