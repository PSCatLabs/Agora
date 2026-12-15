# Atelier · Persistent application authoring

Proposed project · H complexity · 9–18 days / 370–850k

## Ownership

Persist application IDs, versioned components, typed bindings, view definitions, state schemas and ownership. Provide inspect, propose, validate, commit and rollback operations.

**Interfaces and dependencies** — commons, stage (integration targets, use fakes until available).

## Implementation path

Represent Tonight as a versioned app with a list and selected-show detail. Add a second view while running. Store immutable revisions and apply updates with expected-revision checks.

### G · Live authoring

Implement a persisted application revision, a second live view and transactional edit and rollback.

Budget 6–12 days / 250–580k.

### H · Resilience pilot

Exercise schema migrations, permission diffs, concurrent edits and crash recovery.

Budget 3–6 days / 120–270k.

## Evidence required

- Agent A creates an app and disconnects. Authorized B adds a filter. Preserve selection on two displays and undo the edit without restarting the application.
- Reject a stale edit, incompatible state migration and privilege expansion. Crash halfway through commit and recover a consistent revision.

## Boundary

Keep executable bundle approval separate from data edits. One application can have zero, one or several surfaces.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
