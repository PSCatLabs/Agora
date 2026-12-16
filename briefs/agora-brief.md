# Agora · A

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Reproduce the whole system

A recording of a successful run is persuasive once. An engineer who can reproduce that run on a clean laptop can start changing the design. Agora ties the cooperating versions to a single experiment.

## First build

In this repo, start with a profiles/local directory, a lock file and an integration runner. Create disposable publisher and subscriber directories under a marked test root. Pin the Twiddle reader, PSCat binary, template, fonts, time zone and fixture clock. Run export, copy, activate, query and draw as separate steps. Replace only the copy step when moving to networked seeds.

## Proposed interface

~~~
agora demo local --profile tonight
  lock.json       revisions, binary and font hashes
  run/events.jsonl  stage, run_id, edition, elapsed_ms, result
  run/board.png     captured frame
  run/query.json    ordered show IDs and active digest
~~~

## Recovery

Stop the producer after copying. Restart with networking denied and a clean process environment. Reset may remove only a marked scratch root. Report a missing binary or mismatched hash before touching subscriber state.

## Evidence

Run twice from empty roots. Compare the normalized query and rendered frame, excluding measured durations. Keep the revision lock and both traces. A network denial or collector invocation during a local query fails the run.

## Integration context

### A · Draw a real local board

Lock working commits and fonts. In two clean directories, export three fictional events and build a second edition with a correction, a cancellation and an addition. Query it with the actual loader and render a trusted board. Keep the fixture clock fixed.

Shut down the producer and restart the reader. A local venue filter works. A torn update leaves the original frame and IDs intact. Save both queries and the captured image.

### M6 · Rehearse failure and recovery

Lock a compatible set of releases. Rehearse a partition, an interrupted upgrade, key rotation and rollback. Evaluate an optional relay and collect traces from the real devices. Keep sensitive feeds out of the pilot until offline and revocation policy has passed review.

A second operator can reproduce the demo, diagnose the active version and restore the prior release. Publish the failure matrix, operating envelope and any gaps in hardware or deployment coverage.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/agora/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/agora/INIT.md
