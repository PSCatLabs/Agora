# Implement PSCat MCP · Codex / Claude Code

Work in the existing PSCatLabs/pscat-mcp checkout. Your objective is stateless still rendering. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release D unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Preserve the existing render contract as an optional preview service. Test compatibility with the released engine and bounded outputs.

Run existing tests and a fixture preview. Only change adapter code for demonstrated engine compatibility gaps.

Integration targets — pscat (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### D · Agent to device

Run existing tests and a fixture preview. Only change adapter code for demonstrated engine compatibility gaps.

Budget 0.5–1 days / 15–45k.

## Acceptance and failure tests

- Render the same board through the CLI and service. Compare dimensions, text and image under pinned settings.
- Reject unsupported dimensions and confirm requests do not share mutable state.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No live session ownership or Commons dependency.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
