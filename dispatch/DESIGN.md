# Dispatch · Resource pools and placement

Proposed project · H complexity · 6–12 days / 220–535k

## Ownership

Expose a pool with the same execution contract as a worker. Filter by mandatory constraints first. Rank remaining candidates by availability, locality, cost and load. Track reservations and attempt IDs.

**Interfaces and dependencies** — commons, kiln (integration targets, use fakes until available).

## Implementation path

Build a deterministic scheduler with a fake clock, two workers and a reservation race. Add worker-side admission, expiry, cancellation, retry class and per-principal quotas.

### E · Distributed work

Implement a two-worker constrained scheduler with deterministic placement and reservations.

Budget 3–6 days / 110–275k.

### H · Resilience pilot

Add pool aggregation, quotas, durable reconciliation, fairness metrics and failure injection.

Budget 3–6 days / 110–260k.

## Evidence required

- Make the cheapest worker ineligible by locality. Pick the other worker, show the selection reason and verify direct invocation still works.
- Lose an acknowledgement after execution. Reconcile the job ID before retrying. A non-idempotent task must surface uncertain outcome rather than repeat silently.

## Boundary

No mandatory proxy for direct resources. Do not equate observed free capacity with a reservation.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
