# Atelier · M5

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Edit an installed app while people use it

An agent adds a detail pane to the living-room board while the owner keeps browsing on a laptop. Both views retain the same selection.

## First build

Build a revision editor over the Stage record. Propose changes against an expected revision and validate typed bindings, privileges and state migration on a copy. Render candidate views, commit a new immutable revision with compare-and-swap, then notify each host. Store the current selection by event ID independently of the view layout.

## Proposed interface

~~~
propose(app:"tonight", base:4, add_view:"details")
validate → preview + permission_diff + migration_plan
commit(expected:4) → revision 5 | conflict
~~~

## Recovery

Two edits based on revision 4 cannot both replace it. Return the current revision to the loser. A disconnected screen shows its own applied revision and catches up later. A change to executable behavior additionally requires a trusted bundle and explicit approval for new rights.

## Evidence

Edit from two clients, crash before and after pointer replacement, then restore the previous layout. Verify a consistent revision, preserved selection, and a visible pending state on the disconnected host.

## Integration context

### M5 · Change a live application

First add a second view and revision checks. Next test an approved behavior change with a state migration. Then test checkpoint transfer. Measure the kiosk before adding a second host backend or experimenting with replaceable window policy.

Two clients attempt conflicting edits. The winner preserves selection on both screens. Reject an unapproved grant increase. Recover the previous code and state after a failed migration.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/atelier/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/atelier/INIT.md
