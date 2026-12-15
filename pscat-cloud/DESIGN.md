# PSCat Cloud · Deployment compatibility

Existing [repository](https://github.com/PSCatLabs/pscat-cloud) · L complexity · 1–2 days / 30–80k

## Ownership

Keep existing rendering infrastructure independently deployable. Validate service image pins, configuration, observability and rollback instructions.

**Interfaces and dependencies** — pscat-mcp (integration targets, use fakes until available).

## Implementation path

Prepare a local deployment plan and staging smoke-test script for preview compatibility. Document the previous known-good image.

### H · Resilience pilot

Prepare a local deployment plan and staging smoke-test script for preview compatibility. Document the previous known-good image.

Budget 1–2 days / 30–80k.

## Evidence required

- Check health, bounded preview, latency and failure logs in an authorized test environment or local emulator. Record untested cloud operations.
- Demonstrate a reversible pin change in a disposable configuration. Confirm no new peer ingress or unrequested deployment.

## Boundary

No mandatory Agora cloud hosting. Do not apply infrastructure changes or use production secrets in this task.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
