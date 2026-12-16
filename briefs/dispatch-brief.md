# Dispatch · M3

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Choose a worker when placement matters

A busy laptop can hand the job to another machine. The owner can still name one worker directly when locality or predictability matters most.

## First build

Implement the worker’s submit, status and cancel contract over a two-worker pool. Filter on trust, data residency, runtime and budget. Rank eligible candidates using a stable tuple of data locality, projected finish time, cost and worker ID. Ask the worker to reserve capacity before recording placement.

## Proposed interface

~~~
job j7 → candidate B → reserve(slot, ttl)
       ← {worker_epoch:9, fence:34, lease:"l1"}
submit(j7, attempt:1, lease:"l1", fence:34)
~~~

## Recovery

An advertisement may be stale. On refusal rerank remaining eligible workers. Providers reject stale fences. After a lost acknowledgement, reconcile by job and attempt. Retry pure work with a guarded output commit. Surface outcome_unknown for an unconfirmed external effect.

## Evidence

Exclude a cheaper remote worker with a local-only rule. Race two schedulers for the last slot, drop the winner’s acknowledgement and restart the worker. Show one committed result. Disable Dispatch and repeat directly.

## Integration context

### M3 · Put spare compute to work

Implement a local store, one compatible remote backend and a bounded count-by-day module. Run the job directly, then add a two-worker pool with a deterministic clock. Track attempts and budget reservations.

Direct and pooled results match. Race workers, drop an acknowledgement and restart a provider. Produce one committed artifact or an explicit uncertain result. Remove Dispatch and rerun directly.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/dispatch/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/dispatch/INIT.md
