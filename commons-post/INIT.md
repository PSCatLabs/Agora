# Implement Post · Codex / Claude Code

Work in the new commons-post project workspace. Your objective is addressed messaging. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release F unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Carry recipient-specific envelopes with message ID, expiry, thread, optional publication reference and acknowledgement. Offer direct delivery and opt-in store-and-forward through a chosen peer.

Build two mailboxes plus a Mac mini relay profile. Persist an outbox, deduplicate by sender and message ID and expire pending envelopes. Add a read-only Scene link resolver.

Integration targets — commons (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### F · Intelligence and messaging

Build two mailboxes plus a Mac mini relay profile. Persist an outbox, deduplicate by sender and message ID and expire pending envelopes. Add a read-only Scene link resolver.

Budget 4–8 days / 150–360k.

## Acceptance and failure tests

- Send a fictional show reference while the recipient is offline. Reconnect, deliver once to the UI and receive a threaded reply without replicating the chat as a dataset.
- Drop an acknowledgement, replay an envelope and deny access to the linked publication. A message never grants content access.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

Keep this optional. No global chat history or assumption that access to the relay implies permission to read a conversation.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
