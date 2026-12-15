# Registry · Application and provider distribution

Proposed project · H complexity · 4–8 days / 145–360k

## Ownership

Resolve versioned names to immutable bundles, provenance, permission requests, dependencies and compatibility ranges. Support pinning, staged installation, withdrawal and rollback.

**Interfaces and dependencies** — commons, vault (integration targets, use fakes until available).

## Implementation path

Begin with a local index and digest-pinned artifacts in an existing store. Verify trust and show permission changes before installation. Keep install separate from execution.

### G · Live authoring

Begin with a local index and digest-pinned artifacts in an existing store. Verify trust and show permission changes before installation. Keep install separate from execution.

Budget 4–8 days / 145–360k.

## Evidence required

- Install the Tonight app offline from a cached bundle, upgrade, then restore a prior release with its state migration plan.
- Reject substituted artifacts, unapproved publishers, incompatible runtimes and an upgrade requesting broader permissions.

## Boundary

No public marketplace required. Registry distributes software. Speakeasy distributes subscribed data. Share integrity primitives where practical.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
