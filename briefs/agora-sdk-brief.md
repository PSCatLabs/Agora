# Agora SDK · M2 / M5

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Keep client behavior consistent across languages

A Twiddle reader in Python and a Rust display service must agree on what happened when the connection drops halfway through a request.

## First build

Keep the first clients inside Commons. Use a shared set of wire fixtures, typed opaque handles and a fake clock. Decode optional fields permissively, check major versions strictly, and retain unknown error details for bounded diagnostics. Extract a standalone SDK only when clients need independent releases.

## Proposed interface

~~~
client.submit(input_ref, key, deadline)
  → JobHandle | Conflict | Denied | OutcomeUnknown
client.watch(job, cursor) → events | SnapshotRequired
~~~

## Recovery

A reconnect does not justify replaying an effect. Preserve an idempotency key for the same request and principal. If the caller cancels the wait, retain the handle until the provider reports a terminal state. Never coerce opaque IDs to numbers.

## Evidence

Run both clients against the same fake provider. Diff traces for a lost response, expired lease, duplicate cursor, malformed frame and unsupported major version. New optional fields should leave behavior unchanged.

## Integration context

### M2 · Make two providers interchangeable

Extract registration and permission checks from the working presentation and publication paths. Add a paired peer, fresh epochs and event cursors. Preserve the separate still and clip services. Run the same examples through CLI, MCP and a second client implementation.

Swap a provider without changing the caller. Deny a cross-owner request. Lose an event cursor and reconcile. Exercise conditional storage, message acknowledgements and a cancelled stream before freezing the API.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/agora-sdk/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/agora-sdk/INIT.md
