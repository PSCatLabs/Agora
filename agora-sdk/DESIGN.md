# Agora SDK · Client bindings and conformance

Proposed project · M complexity · 3–6 days / 110–260k

## Ownership

Generate or hand-maintain ergonomic clients from the Commons contract. Publish error mapping, cancellation behavior and test vectors. Start with Rust and Python for Twiddle.

**Interfaces and dependencies** — commons (integration targets, use fakes until available).

## Implementation path

Keep initial bindings in Commons. Extract only when a second consumer needs independent release cadence. Provide a fake provider harness and versioned examples.

### G · Live authoring

Keep initial bindings in Commons. Extract only when a second consumer needs independent release cadence. Provide a fake provider harness and versioned examples.

Budget 3–6 days / 110–260k.

## Evidence required

- Run identical lifecycle scenarios from both languages and compare normalized traces. Include a custom dataset resource without a core change.
- Exercise unknown fields, unsupported major versions, timeouts, cancellation and partial results. Preserve opaque handles losslessly.

## Boundary

No alternate wire definitions. Commons remains authoritative for protocol semantics.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
