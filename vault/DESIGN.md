# Vault · Object storage provider

Proposed project · M complexity · 5–10 days / 185–450k

## Ownership

Map logical namespaces and object references to local disk or existing S3-compatible stores. Expose scoped data access, digest, size, retention and conditional writes.

**Interfaces and dependencies** — commons (integration targets, use fakes until available).

## Implementation path

Define a limited get, put, head, list and delete profile. Implement a local adapter and one S3 backend. Stream data outside MCP and verify integrity at the consumer.

### E · Distributed work

Implement local and S3-compatible adapters for the agreed operation subset and check streamed digest integrity.

Budget 3–6 days / 110–270k.

### H · Resilience pilot

Add retention, version-aware cleanup, interrupted transfer recovery and backend failure tests.

Budget 2–4 days / 75–180k.

## Evidence required

- Copy one artifact across backends and verify byte identity. Test pagination, conditional replacement, scoped prefix grants and interrupted upload cleanup.
- Deny traversal and cross-tenant keys. Race two writes, expire a grant and prove a referenced checkpoint survives cleanup.

## Boundary

No promise of full S3 parity. Vault stores bytes. Speakeasy authorizes publication history and controls subscription activation.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
