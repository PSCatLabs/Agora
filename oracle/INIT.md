# Implement Oracle · Codex / Claude Code

Work in the new oracle project workspace. Your objective is inference routing and accounting. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release F unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Expose model descriptions, streaming chat and embeddings with hard locality, retention and spend constraints. Keep provider keys inside adapters. Record usage without logging raw prompts by default.

Begin with a deterministic fake provider and local endpoint. Add an explicitly enabled commercial adapter. Reserve a conservative maximum cost before opening a stream and reconcile actual usage.

Integration targets — commons (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### F · Intelligence and messaging

Implement fake, local and opt-in cloud adapters with locality filters, streaming and budget reservations.

Budget 4–8 days / 160–365k.

### H · Resilience pilot

Validate provider failover, reconciliation and audit under cancellation and partial billing information.

Budget 2–4 days / 80–190k.

## Acceptance and failure tests

- Route a private prompt locally. Exercise a cloud-allowed request with a synthetic price table. Expose source, token counts, estimated cost and final charge.
- Remove the local backend. A local-only request fails without egress. Cancel midstream and reconcile outstanding reservations or flag unknown usage.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

No hidden cloud fallback or uncontrolled recursive model calls. The agent decides what task to delegate.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
