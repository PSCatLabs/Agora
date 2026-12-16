# Post · M4

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Send a friend a link that survives a correction

“Meet me there?” belongs to a conversation. The show belongs to a publication. A recipient can receive the message even if the edition arrives tomorrow.

## First build

Persist a sender outbox before transmission. Address the envelope to a recipient with a thread, expiry and stable show reference. Support direct delivery first, then an explicitly chosen relay. Commit deduplication and inbox insertion together before acknowledging. Resolve the link against the recipient’s permitted local edition.

## Proposed interface

~~~
{from:"p1", to:"p2", msg:"m9", thread:"t2",
 expires_at, ref:{publication:"eastbay", event:"ev7"}}
ack(sender, msg) → delivered
~~~

## Recovery

When an acknowledgement disappears, resend the same envelope and acknowledge the duplicate without creating a second visible row. With no publication grant, show an unavailable link. Resolve a cancellation to its status. Expire undelivered entries and suppress stale retries.

## Evidence

Queue while the recipient is offline. Correct the venue, reconnect, lose the first acknowledgement and replay. Verify one message, the corrected venue and a threaded reply. Repeat with publication access denied.

## Integration context

### M4 · Add intelligence and invitations

Use a deterministic model fixture before enabling a local model. Add explicit spend and locality policy. Deliver a show link through two mailboxes, then an optional relay. Verify each new source connector on sanitized input before export.

The model disappears and the board still functions. A local-only request has no egress. Redelivery creates one visible invitation. The recipient can resolve a moved show only with their own access.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/commons-post/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/commons-post/INIT.md
