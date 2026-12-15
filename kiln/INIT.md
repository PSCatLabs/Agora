# Implement Kiln · Codex / Claude Code

Work in the new kiln project workspace. Your objective is portable wasm execution. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release E unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Run approved modules against declared inputs. Control memory, execution time, fuel, output size and explicit host imports. Report queued, running and terminal states and artifact references.

Embed an existing runtime behind a narrow adapter. Run a deterministic count-by-day module over fictional shows. Start with no ambient filesystem, network or environment access.

Integration targets — commons (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### E · Distributed work

Run the bounded aggregation module with explicit inputs, cancellation and reproducible outputs.

Budget 4–8 days / 160–360k.

### H · Resilience pilot

Harden execution isolation, audit host access and test failure containment under resource pressure.

Budget 2–5 days / 85–215k.

## Acceptance and failure tests

- Execute locally and through Dispatch. Compare output hash, status, logs and accounting. Cancel a long-running module and reclaim its slot.
- Test denied imports, oversized output, runaway CPU and a crashed runtime. A following job must start cleanly.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No fleet scheduling, native execution by default or model credentials in a workload. Keep third-party modules disabled until isolation review.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
