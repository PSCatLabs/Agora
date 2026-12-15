# Implement Stage · Codex / Claude Code

Work in the new stage project workspace. Your objective is display server and window policy. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release A unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Own display resources, surface handles, event routing, focus, placement and semantic inspection. The host owns physical input. A replaceable policy proposes geometry subject to host constraints.

Start with a trusted local board in a native window or existing browser host. Separate create, update, describe and destroy. Add isolated runtimes, a policy interpreter and backend adapters in later slices.

Integration targets — pscat, psanim, commons (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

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

## Acceptance and failure tests

- Open two independently owned surfaces. Update one through data messages. Inspect visible event IDs and labels, then detach the client without closing either view.
- Reject foreign focus and capture. Kill a runaway surface while the second keeps responding. Restart from a compatible checkpoint with explicit fallback for missing fonts.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No peer discovery in the renderer. Keep local mode functional with no Commons daemon. Treat arbitrary bundles as untrusted.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
