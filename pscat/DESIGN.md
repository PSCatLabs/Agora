# PSCat · Imaging engine and PostScript libraries

Existing [repository](https://github.com/PSCatLabs/pscat) · H complexity · 3.5–7 days / 115–300k

## Ownership

Keep rendering, font and path operations, object semantics, canvas library and bounded stateful host entry points reusable. Preserve existing rendering APIs and resource accounting.

**Interfaces and dependencies** — Standalone core.

## Implementation path

Reproduce the desk.ps example. First render a static show board from a trusted template. Exercise a state change across calls and document existing behavior before adding an opt-in stateful API.

### A · Local board

Establish a trusted, escaped text template and image fixture with current APIs.

Budget 0.5–1 days / 15–40k.

### C · Local runtime

Add needed stateful host hooks, bounded updates and reusable canvas and hit-test primitives after the gap analysis.

Budget 3–6 days / 100–260k.

## Evidence required

- Render a fixture twice and compare image, shown text and named hit regions. Prove isolated instances never share mutable state.
- Exhaust a budget during an update and recover from the last checkpoint. Test repeated allocations and frees against the configured limit.

## Boundary

Keep discovery, peer permissions, remote fetching and window policy outside the interpreter.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
