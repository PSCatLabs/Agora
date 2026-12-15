# psanim · Clock and animation runtime

Existing [repository](https://github.com/PSCatLabs/psanim) · H complexity · 3–5 days / 100–220k

## Ownership

Supply time, typed input, sleep, redraw and replay for live surfaces alongside the existing film path. Specify monotonic ticks and checkpoint versioning.

**Interfaces and dependencies** — pscat (integration targets, use fakes until available).

## Implementation path

Replay a selection, timeout and update at known ticks. Add a data-only event payload path if missing. Persist app-defined state plus logical time and the consumed event offset.

### C · Local runtime

Replay a selection, timeout and update at known ticks. Add a data-only event payload path if missing. Persist app-defined state plus logical time and the consumed event offset.

Budget 3–5 days / 100–220k.

## Evidence required

- Replay from tick zero and from a checkpoint. Compare state at the same tick, with a pinned font bundle and seed.
- Inject duplicate events, clock suspension and malformed payloads. Confirm offline film frame ordering and deterministic tests remain intact.

## Boundary

Stage owns sessions and compositor buffers. Never serialize an unrestricted interpreter heap.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
