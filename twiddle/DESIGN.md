# Twiddle Scene · Domain producer and offline reader

Existing [repository](https://github.com/jeromebanks/twiddle) · M complexity · 5–10 days / 190–470k

## Ownership

Own collection, deduplication, event identity, time zones, enrichment, cancellation and source policy. Publish a reviewed export of the existing dataset.json. Keep private source evidence separate from distributed content.

**Interfaces and dependencies** — speakeasy (integration targets, use fakes until available).

## Implementation path

Read docs/SCENE-ARCHITECTURE.md and the actual loader. Build fictional fixtures with the current serializer. Use TWIDDLE_SCENE_DATASET to bind a separate subscriber root. Add an explicit subscribed mode where refresh triggers sync and cannot launch the builder.

### A · Local board

Create fictional edition fixtures and a deterministic offline query test against the current reader.

Budget 1–2 days / 30–75k.

### B · Peer exchange

Implement the subscribed profile, separate sync action, validation and atomic activation.

Budget 1–2 days / 40–95k.

### F · Intelligence and messaging

Add the source-adapter and approval contract plus one authorized, recorded input connector. Keep source credentials producer-only.

Budget 3–6 days / 120–300k.

## Evidence required

- Exercise scene list against two updates including a cancellation. Verify stable IDs or document a deterministic mapping. Assert zero collector subprocesses and network calls during listing.
- Reject incomplete, future-schema and malformed inputs without losing the prior view. Confirm local build mode still works and optional playback is separate.

## Boundary

No collector credentials, raw email, private venue details or source logs in exports. Add approved connectors one at a time.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
