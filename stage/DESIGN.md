# Stage · Display server and window policy

Proposed project · H complexity · 13–26 days / 510–1220k

## Earlier work

[PSCat PR #1812](https://github.com/PSCatLabs/pscat/pull/1812) and [PR #1818](https://github.com/PSCatLabs/pscat/pull/1818) show object animation and event handling within a surface. Use the [sketches and films](../BACKGROUND.md) as a baseline. Verify cross-client isolation, focus and reconnection separately.

## Ownership

Own display resources, surface handles, event routing, focus, placement and semantic inspection. The host owns physical input. A replaceable policy proposes geometry subject to host constraints.

**Interfaces and dependencies** — pscat, psanim, commons (integration targets, use fakes until available).

## Implementation path

Start with a trusted local board in a native window or existing browser host. Separate create, update, describe and destroy. Add isolated runtimes, a policy interpreter and backend adapters in later slices.

### A · Local board

Display the board and change the venue filter using the simplest existing host.

Budget 1–2 days / 40–90k.

### C · Local runtime

Implement two isolated live surfaces, lifecycle operations, local focus and semantic inspection.

Budget 4–8 days / 160–390k.

### D · Agent to device

Register a display provider, enforce grants and support an independent application lifetime.

Budget 2–4 days / 70–170k.

### G · Live authoring

Add replaceable PostScript window policy, multi-view placement, checkpoint transfer and a second host backend.

Budget 6–12 days / 240–570k.

## Evidence required

- Open two independently owned surfaces. Update one through data messages. Inspect visible event IDs and labels, then detach the client without closing either view.
- Reject foreign focus and capture. Kill a runaway surface while the second keeps responding. Restart from a compatible checkpoint with explicit fallback for missing fonts.

## Boundary

No peer discovery in the renderer. Keep local mode functional with no Commons daemon. Treat arbitrary bundles as untrusted.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
