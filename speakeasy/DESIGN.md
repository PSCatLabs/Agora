# Speakeasy · Verified publication and replication

Existing [repository](https://github.com/jeromebanks/speakeasy) · H complexity · 11–22 days / 425–1000k

## Ownership

Provide opaque, versioned publications, a local subscription catalog, trusted publisher verification, resumable fetching and optional reseeding. A publisher and a byte-serving peer have distinct authority.

**Interfaces and dependencies** — Standalone core.

## Implementation path

Honor the existing INIT.md and AGENTS.md. Trial Iroh and iroh-blobs behind an adapter. Separate the signed manifest from provider hints. Export immutable local paths through JSON CLI output. Add a Commons adapter only after standalone replication.

### B · Peer exchange

Complete the transport spike and standalone signed exchange with a third seed, resume and version tests.

Budget 5–10 days / 190–460k.

### D · Agent to device

Add the optional publication adapter, catalog and head events using Commons without adding a required daemon.

Budget 2–4 days / 75–170k.

### H · Resilience pilot

Exercise private invitations, key rotation, seed authorization, missed updates and a relay-assisted network trial.

Budget 4–8 days / 160–370k.

## Evidence required

- Publish two fictional artifacts. Let B validate and seed A’s bytes to C after A exits. Verify original publisher identity, digest and version on C. Show B and C can query offline.
- Interrupt writes, inject a stale signed head and a wrong hash, then resume. Quarantine conflicting heads at the same sequence. Never activate partial bytes.

## Boundary

Keep Twiddle schemas, SQL indexes and scraping outside. No public catalog. Private group key management needs its own milestone.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
