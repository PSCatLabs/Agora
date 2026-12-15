# Implement PSCat · Codex / Claude Code

Work in the existing PSCatLabs/pscat checkout. Your objective is imaging engine and postscript libraries. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release A unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Keep rendering, font and path operations, object semantics, canvas library and bounded stateful host entry points reusable. Preserve existing rendering APIs and resource accounting.

Reproduce the desk.ps example. First render a static show board from a trusted template. Exercise a state change across calls and document existing behavior before adding an opt-in stateful API.

Integration targets — Standalone core. Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### A · Local board

Establish a trusted, escaped text template and image fixture with current APIs.

Budget 0.5–1 days / 15–40k.

### C · Local runtime

Add needed stateful host hooks, bounded updates and reusable canvas and hit-test primitives after the gap analysis.

Budget 3–6 days / 100–260k.

## Acceptance and failure tests

- Render a fixture twice and compare image, shown text and named hit regions. Prove isolated instances never share mutable state.
- Exhaust a budget during an update and recover from the last checkpoint. Test repeated allocations and frees against the configured limit.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

Keep discovery, peer permissions, remote fetching and window policy outside the interpreter.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
