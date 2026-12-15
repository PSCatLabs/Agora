# psanim MCP · Stateless animation rendering

Existing [repository](https://github.com/PSCatLabs/psanim-mcp) · L complexity · 0.5–1 days / 15–45k

## Ownership

Expose bounded clip previews while preserving existing request isolation. Keep interactive clocks in Stage.

**Interfaces and dependencies** — psanim (integration targets, use fakes until available).

## Implementation path

Run a recorded input sequence through the clip service. Add an optional fixture for supported payloads only after psanim stabilizes.

### D · Agent to device

Run a recorded input sequence through the clip service. Add an optional fixture for supported payloads only after psanim stabilizes.

Budget 0.5–1 days / 15–45k.

## Evidence required

- Compare a selected output frame with the equivalent offline render. Check output limits and backward compatibility.
- Cancel a failed render and confirm the next request has clean state.

## Boundary

No background app lifetime or display placement.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
