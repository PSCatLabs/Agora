# Implement psanim · Codex / Claude Code

Work in the existing PSCatLabs/psanim checkout. Your objective is clock and animation runtime. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release C unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Supply time, typed input, sleep, redraw and replay for live surfaces alongside the existing film path. Specify monotonic ticks and checkpoint versioning.

Replay a selection, timeout and update at known ticks. Add a data-only event payload path if missing. Persist app-defined state plus logical time and the consumed event offset.

Integration targets — pscat (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### C · Local runtime

Replay a selection, timeout and update at known ticks. Add a data-only event payload path if missing. Persist app-defined state plus logical time and the consumed event offset.

Budget 3–5 days / 100–220k.

## Acceptance and failure tests

- Replay from tick zero and from a checkpoint. Compare state at the same tick, with a pinned font bundle and seed.
- Inject duplicate events, clock suspension and malformed payloads. Confirm offline film frame ordering and deterministic tests remain intact.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

Stage owns sessions and compositor buffers. Never serialize an unrestricted interpreter heap.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
