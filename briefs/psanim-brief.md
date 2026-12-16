# psanim · M1 / NeWS

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Give programs a clock and input

A user taps a room and the board responds immediately. The same input stream can later reproduce what a user saw. That makes interaction testable with the tools used to render a film.

## First build

For M1, use a trusted widget with named hits and a host-held venue filter. On edition change generate a fresh program, restore the filter, and switch only after its first good frame. For the engine track add a bounded data event queue, deterministic ordering by tick and sequence, and an explicit checkpoint schema.

## Proposed interface

~~~
event  = {tick:96, seq:18, type:"select", id:"ev7"}
resume = {program_digest, schema, tick, last_seq,
          seed, state:{selected:"ev7"}}
~~~

## Recovery

A redraw may run more than once for the same tick. Consume input during the state update and keep painting side-effect free. On wake, cap catch-up work and refresh displayed age from wall time. Reject a checkpoint from an incompatible program.

## Evidence

Replay selection, timeout and update from zero and from a checkpoint. Compare the selected ID, state hash and frame at tick 120. A duplicate sequence changes nothing. Keep film exports deterministic.

## Integration context

### M1 · The board stays up

Sign the export, pull from configured seeds over SSH or HTTP and boot an approved widget on a Linux kiosk. Install once through a restricted command or tool. Generate a fresh widget on edition changes. Let the host update age and connectivity between editions. Trial peer transport separately.

Two physical machines demonstrate installation, agent exit, offline reboot and reconnect. A third peer identity serves the original signature with the publisher down. State which peers shared hardware. Repeat with invalid and conflicting input.

### NeWS · Talk to the same running program

Follow PSCat epic 1813. Build hit testing and semantic inspection, a bounded host call that keeps updates, dictionary events, then open and attach operations in one session server. Expose a runtime instance ID. Treat saved-state restoration as a second experiment.

Client A installs code and exits. Authorized B updates the same instance with a data message. Capture the unchanged code digest, instance ID and zero source bytes resent. Separately restart from a checkpoint and compare replay.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/psanim/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/psanim/INIT.md
