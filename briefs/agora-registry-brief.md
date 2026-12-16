# Registry · M5

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Upgrade software without silently expanding its rights

A signed package can be authentic and still request a capability the owner never intended to grant. Installation is the moment to make that choice visible.

## First build

Start with a local name-to-digest index. Reuse immutable transfer and signature verification from Speakeasy. Independently validate the software publisher, dependencies, compatible engine and manifest permissions. Stage the candidate beside the active version and checkpoint compatible app state before switching.

## Proposed interface

~~~
bundle = {name, version, digest, signer, runtime,
          dependencies, requested_grants, state_schema}
resolve → verify → approve → stage → switch
~~~

## Recovery

Reject digest substitution, an unfamiliar signer or an unapproved permission increase. Withdrawal prevents new installs according to local policy. Rollback restores the matching code and state pair. Never run a downloaded package merely because a feed advanced.

## Evidence

Install Tonight offline from cache. Attempt an upgrade requesting microphone access and deny it. Interrupt a later approved migration and confirm that the prior app and its state remain usable.

## Integration context

### M5 · Change a live application

First add a second view and revision checks. Next test an approved behavior change with a state migration. Then test checkpoint transfer. Measure the kiosk before adding a second host backend or experimenting with replaceable window policy.

Two clients attempt conflicting edits. The winner preserves selection on both screens. Reject an unapproved grant increase. Recover the previous code and state after a failed migration.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/agora-registry/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/agora-registry/INIT.md
