# Implement Agora · Codex / Claude Code

Work in the new agora project workspace. Your objective is distribution and acceptance suite. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release A unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Own the experience across repositories. Keep a version lock, launch profiles, fixture clock, demo scripts, traces and compatibility matrix. A profile references binaries and config, never vendor credentials.

Start with two separate data roots and one synthetic evening of shows. Capture the local read before adding network dependencies. Add a third seed and a worker pool in later profiles.

Integration targets — commons, stage, twiddle, speakeasy (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### A · Local board

Build a revision lock, synthetic fixture generator entry point and clean reset command.

Budget 1–2 days / 35–75k.

### D · Agent to device

Package the two-device demo with trace collection and explicit permission setup.

Budget 1–2 days / 40–90k.

### H · Resilience pilot

Pin compatible builds, run the full rehearsal and publish a local upgrade and rollback report.

Budget 3–5 days / 100–240k.

## Acceptance and failure tests

- Start with empty directories and produce a board using one command. Record executable revisions and the dataset hash.
- Kill the publisher, restart a subscriber with networking disabled and repeat the query. Compare normalized results and revision.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

Keep protocol definitions in Commons and domain code in Twiddle. Ship no central service.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
