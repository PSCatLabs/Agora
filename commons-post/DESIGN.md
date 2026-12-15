# Post · Addressed messaging

Proposed project · M complexity · 4–8 days / 150–360k

## Ownership

Carry recipient-specific envelopes with message ID, expiry, thread, optional publication reference and acknowledgement. Offer direct delivery and opt-in store-and-forward through a chosen peer.

**Interfaces and dependencies** — commons (integration targets, use fakes until available).

## Implementation path

Build two mailboxes plus a Mac mini relay profile. Persist an outbox, deduplicate by sender and message ID and expire pending envelopes. Add a read-only Scene link resolver.

### F · Intelligence and messaging

Build two mailboxes plus a Mac mini relay profile. Persist an outbox, deduplicate by sender and message ID and expire pending envelopes. Add a read-only Scene link resolver.

Budget 4–8 days / 150–360k.

## Evidence required

- Send a fictional show reference while the recipient is offline. Reconnect, deliver once to the UI and receive a threaded reply without replicating the chat as a dataset.
- Drop an acknowledgement, replay an envelope and deny access to the linked publication. A message never grants content access.

## Boundary

Keep this optional. No global chat history or assumption that access to the relay implies permission to read a conversation.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
