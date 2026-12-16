# Oracle · M4

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Choose where inference may run and what it may cost

A venue summary is a convenience. Losing the model should leave the board, filters and original listings useful.

## First build

Begin with a deterministic fake and one local endpoint. Filter endpoints by locality, retention, supported operation and owner policy before scoring. Reserve the maximum permitted charge in a budget ledger, pass only a scoped inference request and stream numbered chunks with bounded buffers. Keep credentials in the adapter.

## Proposed interface

~~~
reserve(owner, request_id, ceiling) → reservation
infer(model, locality, max_output, reservation)
  → chunk(seq, text)* → usage | usage_unknown
~~~

## Recovery

A cancelled stream can still incur a charge. Keep its reservation outstanding until usage is reconciled. During a partition spend only preallocated credit or deny the request. A local-only request must fail closed when no local provider is available.

## Evidence

Simulate two competing requests under one budget. Drop the local backend and assert no cloud traffic. Cancel a stream, reconcile delayed usage once and show the unmodified board throughout.

## Integration context

### M4 · Add intelligence and invitations

Use a deterministic model fixture before enabling a local model. Add explicit spend and locality policy. Deliver a show link through two mailboxes, then an optional relay. Verify each new source connector on sanitized input before export.

The model disappears and the board still functions. A local-only request has no egress. Redelivery creates one visible invitation. The recipient can resolve a moved show only with their own access.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/oracle/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/oracle/INIT.md
