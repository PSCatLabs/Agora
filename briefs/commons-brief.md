# Commons · M2

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Find resources and check authority

A laptop can ask for the kitchen display by name. Replacing that display or adding a second provider should leave the caller’s application intact.

## First build

Register operator-installed providers over bounded local JSON pipes. Separate a provider’s capabilities and instance epoch from its many resource advertisements. Resolve names in the authenticated caller’s namespace, filter before pagination, then send an opaque resource handle to the chosen provider. Record the decision and request ID. Keep bytes on the data path.

## Proposed interface

~~~
register {provider:"stage", epoch:7, kinds:["display/1"]}
advertise {provider:"stage", epoch:7, resource:"tv3"}
call {resource:"tv3", method:"inspect", grantRef:"g9",
      request:"r42", deadlineMs:1500}
~~~

## Recovery

A peer hint has no authority. On restart retire stale advertisements and reject old epochs. A lease is issued and fenced by the provider. On cursor loss, refresh a filtered snapshot before resuming events. Bound stdout frames and send diagnostics to a separate stream.

## Evidence

Swap two display providers, advertise multiple resources from one instance, then restart it. Compare two principals’ catalogs. Require fake conditional writes, acknowledged messages and a cancelled stream before freezing a version.

## Integration context

### M2 · Make two providers interchangeable

Extract registration and permission checks from the working presentation and publication paths. Add a paired peer, fresh epochs and event cursors. Preserve the separate still and clip services. Run the same examples through CLI, MCP and a second client implementation.

Swap a provider without changing the caller. Deny a cross-owner request. Lose an event cursor and reconcile. Exercise conditional storage, message acknowledgements and a cancelled stream before freezing the API.

### M6 · Rehearse failure and recovery

Lock a compatible set of releases. Rehearse a partition, an interrupted upgrade, key rotation and rollback. Evaluate an optional relay and collect traces from the real devices. Keep sensitive feeds out of the pilot until offline and revocation policy has passed review.

A second operator can reproduce the demo, diagnose the active version and restore the prior release. Publish the failure matrix, operating envelope and any gaps in hardware or deployment coverage.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/commons/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/commons/INIT.md
