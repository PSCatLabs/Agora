# Oracle · Inference routing and accounting

Proposed project · H complexity · 6–12 days / 240–555k

## Ownership

Expose model descriptions, streaming chat and embeddings with hard locality, retention and spend constraints. Keep provider keys inside adapters. Record usage without logging raw prompts by default.

**Interfaces and dependencies** — commons (integration targets, use fakes until available).

## Implementation path

Begin with a deterministic fake provider and local endpoint. Add an explicitly enabled commercial adapter. Reserve a conservative maximum cost before opening a stream and reconcile actual usage.

### F · Intelligence and messaging

Implement fake, local and opt-in cloud adapters with locality filters, streaming and budget reservations.

Budget 4–8 days / 160–365k.

### H · Resilience pilot

Validate provider failover, reconciliation and audit under cancellation and partial billing information.

Budget 2–4 days / 80–190k.

## Evidence required

- Route a private prompt locally. Exercise a cloud-allowed request with a synthetic price table. Expose source, token counts, estimated cost and final charge.
- Remove the local backend. A local-only request fails without egress. Cancel midstream and reconcile outstanding reservations or flag unknown usage.

## Boundary

No hidden cloud fallback or uncontrolled recursive model calls. The agent decides what task to delegate.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
