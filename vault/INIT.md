# Implement Vault · Codex / Claude Code

Work in the new vault project workspace. Your objective is object storage provider. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release E unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Map logical namespaces and object references to local disk or existing S3-compatible stores. Expose scoped data access, digest, size, retention and conditional writes.

Define a limited get, put, head, list and delete profile. Implement a local adapter and one S3 backend. Stream data outside MCP and verify integrity at the consumer.

Integration targets — commons (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### E · Distributed work

Implement local and S3-compatible adapters for the agreed operation subset and check streamed digest integrity.

Budget 3–6 days / 110–270k.

### H · Resilience pilot

Add retention, version-aware cleanup, interrupted transfer recovery and backend failure tests.

Budget 2–4 days / 75–180k.

## Acceptance and failure tests

- Copy one artifact across backends and verify byte identity. Test pagination, conditional replacement, scoped prefix grants and interrupted upload cleanup.
- Deny traversal and cross-tenant keys. Race two writes, expire a grant and prove a referenced checkpoint survives cleanup.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No promise of full S3 parity. Vault stores bytes. Speakeasy authorizes publication history and controls subscription activation.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
