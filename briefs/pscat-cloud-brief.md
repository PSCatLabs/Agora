# PSCat Cloud · M6

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Keep previews available independently

A hosted preview can serve a reader who has no renderer installed. The local board should be equally useful when that endpoint is unavailable.

## First build

Use a disposable deployment profile pinned to an image digest and renderer version. Run a health probe, one bounded board preview and one expected rejection. Capture latency, errors and build identity without source text. Save the previous known-good image and its compatible configuration together.

## Proposed interface

~~~
release = {image_digest, config_version, engine_rev}
probe = {request_id, result, latency_ms, output_size}
rollback → previous release + same probes
~~~

## Recovery

Simulate an unavailable endpoint and incompatible renderer in a local deployment rehearsal. Fail the upgrade check, return to the previous pin and keep peer services private. A preview failure must never block application startup.

## Evidence

Compare the restored preview with its pinned reference. Disconnect the service and boot Tonight offline. Report local rehearsal and actual hosted verification separately.

## Integration context

### M6 · Rehearse failure and recovery

Lock a compatible set of releases. Rehearse a partition, an interrupted upgrade, key rotation and rollback. Evaluate an optional relay and collect traces from the real devices. Keep sensitive feeds out of the pilot until offline and revocation policy has passed review.

A second operator can reproduce the demo, diagnose the active version and restore the prior release. Publish the failure matrix, operating envelope and any gaps in hardware or deployment coverage.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/pscat-cloud/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/pscat-cloud/INIT.md
