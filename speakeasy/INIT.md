# Implement Speakeasy · Codex / Claude Code

Work in the existing jeromebanks/speakeasy checkout. Your objective is verified publication and replication. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release B unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Provide opaque, versioned publications, a local subscription catalog, trusted publisher verification, resumable fetching and optional reseeding. A publisher and a byte-serving peer have distinct authority.

Honor the existing INIT.md and AGENTS.md. Trial Iroh and iroh-blobs behind an adapter. Separate the signed manifest from provider hints. Export immutable local paths through JSON CLI output. Add a Commons adapter only after standalone replication.

Integration targets — Standalone core. Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### B · Peer exchange

Complete the transport spike and standalone signed exchange with a third seed, resume and version tests.

Budget 5–10 days / 190–460k.

### D · Agent to device

Add the optional publication adapter, catalog and head events using Commons without adding a required daemon.

Budget 2–4 days / 75–170k.

### H · Resilience pilot

Exercise private invitations, key rotation, seed authorization, missed updates and a relay-assisted network trial.

Budget 4–8 days / 160–370k.

## Acceptance and failure tests

- Publish two fictional artifacts. Let B validate and seed A’s bytes to C after A exits. Verify original publisher identity, digest and version on C. Show B and C can query offline.
- Interrupt writes, inject a stale signed head and a wrong hash, then resume. Quarantine conflicting heads at the same sequence. Never activate partial bytes.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

Keep Twiddle schemas, SQL indexes and scraping outside. No public catalog. Private group key management needs its own milestone.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
