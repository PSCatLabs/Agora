# Agora · Distribution and acceptance suite

Proposed project · M complexity · 5–9 days / 175–405k

## Ownership

Own the experience across repositories. Keep a version lock, launch profiles, fixture clock, demo scripts, traces and compatibility matrix. A profile references binaries and config, never vendor credentials.

**Interfaces and dependencies** — commons, stage, twiddle, speakeasy (integration targets, use fakes until available).

## Implementation path

Start with two separate data roots and one synthetic evening of shows. Capture the local read before adding network dependencies. Add a third seed and a worker pool in later profiles.

### A · Local board

Build a revision lock, synthetic fixture generator entry point and clean reset command.

Budget 1–2 days / 35–75k.

### D · Agent to device

Package the two-device demo with trace collection and explicit permission setup.

Budget 1–2 days / 40–90k.

### H · Resilience pilot

Pin compatible builds, run the full rehearsal and publish a local upgrade and rollback report.

Budget 3–5 days / 100–240k.

## Evidence required

- Start with empty directories and produce a board using one command. Record executable revisions and the dataset hash.
- Kill the publisher, restart a subscriber with networking disabled and repeat the query. Compare normalized results and revision.

## Boundary

Keep protocol definitions in Commons and domain code in Twiddle. Ship no central service.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
