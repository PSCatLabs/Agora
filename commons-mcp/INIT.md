# Implement Commons MCP · Codex / Claude Code

Work in the new commons-mcp project workspace. Your objective is agent gateway. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release D unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Translate a small stable set of typed tools into authorized Commons operations. Associate each call with a principal and request ID. Return handles, bounded metadata and structured errors.

Start with list, describe, sync, present and inspect. Preserve caller scope across reconnects. Add cancellation, budget reporting and optional subscriptions once the underlying contracts exist.

Integration targets — commons (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### D · Agent to device

Expose authorized discovery and presentation to one agent and verify cross-principal isolation.

Budget 2–4 days / 70–175k.

### F · Intelligence and messaging

Add typed job, usage and message tools with cancellation and bounded, redacted output.

Budget 1–3 days / 45–120k.

## Acceptance and failure tests

- Drive the same presentation through CLI and MCP. Disconnect one agent, then let a second authorized agent inspect the same app.
- A second principal without grants cannot list or inspect it. Malicious show descriptions remain inert text. Validate size limits and redact secrets from traces.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No universal administrative invoke tool, arbitrary paths, credential forwarding or relay of bulk artifact bytes.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
