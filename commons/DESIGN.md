# Commons · Peer daemon and provider contract

Proposed project · H complexity · 14–26 days / 560–1270k

## Ownership

Own peer identity, membership, discovery, scoped grants, provider registration, resource resolution, lease lifecycle, events and audit. Define interfaces independent of any particular transport.

**Interfaces and dependencies** — Standalone core.

## Implementation path

Implement a local CLI and subprocess provider protocol over a private socket or pipe. Register a fake display and a dataset adapter. Add pinned remote peers, optional LAN hints and explicit rendezvous after the local tests.

### C · Local runtime

Ship local provider registration, a fake publication, a fake display, CLI calls and conformance vectors.

Budget 4–7 days / 150–320k.

### D · Agent to device

Add paired peers, authenticated resource discovery, scoped grants, lease fencing and reconnect tests.

Budget 5–9 days / 200–450k.

### H · Resilience pilot

Exercise opt-in LAN discovery, Internet rendezvous, relay fallback, identity rotation and partition recovery.

Budget 5–10 days / 210–500k.

## Evidence required

- Swap two providers of the same kind without changing a client. Run a display-only node and a dataset-only node. Restart one and verify old registrations expire.
- Deny unpaired requests, cross-owner handles and expired leases. Test duplicate acquisition after a lost response and reject a stale fencing token.

## Boundary

Keep large payloads, UI state and scheduling policy outside. Prefer the proven Speakeasy transport adapter where appropriate. No required cloud directory.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
