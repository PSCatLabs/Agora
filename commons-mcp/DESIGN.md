# Commons MCP · Agent gateway

Proposed project · M complexity · 3–7 days / 115–295k

## Ownership

Translate a small stable set of typed tools into authorized Commons operations. Associate each call with a principal and request ID. Return handles, bounded metadata and structured errors.

**Interfaces and dependencies** — commons (integration targets, use fakes until available).

## Implementation path

Start with list, describe, sync, present and inspect. Preserve caller scope across reconnects. Add cancellation, budget reporting and optional subscriptions once the underlying contracts exist.

### D · Agent to device

Expose authorized discovery and presentation to one agent and verify cross-principal isolation.

Budget 2–4 days / 70–175k.

### F · Intelligence and messaging

Add typed job, usage and message tools with cancellation and bounded, redacted output.

Budget 1–3 days / 45–120k.

## Evidence required

- Drive the same presentation through CLI and MCP. Disconnect one agent, then let a second authorized agent inspect the same app.
- A second principal without grants cannot list or inspect it. Malicious show descriptions remain inert text. Validate size limits and redact secrets from traces.

## Boundary

No universal administrative invoke tool, arbitrary paths, credential forwarding or relay of bulk artifact bytes.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
