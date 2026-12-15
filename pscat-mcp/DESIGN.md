# PSCat MCP · Stateless still rendering

Existing [repository](https://github.com/PSCatLabs/pscat-mcp) · L complexity · 0.5–1 days / 15–45k

## Ownership

Preserve the existing render contract as an optional preview service. Test compatibility with the released engine and bounded outputs.

**Interfaces and dependencies** — pscat (integration targets, use fakes until available).

## Implementation path

Run existing tests and a fixture preview. Only change adapter code for demonstrated engine compatibility gaps.

### D · Agent to device

Run existing tests and a fixture preview. Only change adapter code for demonstrated engine compatibility gaps.

Budget 0.5–1 days / 15–45k.

## Evidence required

- Render the same board through the CLI and service. Compare dimensions, text and image under pinned settings.
- Reject unsupported dimensions and confirm requests do not share mutable state.

## Boundary

No live session ownership or Commons dependency.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
