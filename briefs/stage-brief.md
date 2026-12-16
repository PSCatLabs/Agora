# Stage · A / M1

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Keep an application alive between visits

Closing the chat should leave Tonight on the wall. The persistent unit is the application. A view can close, another can open, and a new agent can inspect the same app.

## First build

Begin in Agora with a host adapter and immutable revision files. Install an owner-approved app record, fsync it and atomically replace the current pointer. Keep the owner grant in local policy storage. Reconstruct each view from its binding and selected event. The host retains physical focus and may reject placement. Later add a second isolated surface and an attachable session service.

## Proposed interface

~~~
present(app_id, view_id, display, expected_rev)
update(app_id, expected_rev, changes)
inspect(view_id) → {app_rev, edition, labels, actions}
close(view_id) → closed       // keeps app record
~~~

## Recovery

Disconnecting an installer releases session handles. Check the application’s own grant before boot, attach and local policy changes. An expired control grant cannot edit a running board. Closing the last view keeps the record unless the owner explicitly uninstalls it.

## Evidence

Install as A, exit, cold boot offline and attach as authorized B. Reject an unrelated principal and a stale update. Kill a runaway second surface. The first must remain interactive with the same app ID.

## Integration context

### A · Draw a real local board

Lock working commits and fonts. In two clean directories, export three fictional events and build a second edition with a correction, a cancellation and an addition. Query it with the actual loader and render a trusted board. Keep the fixture clock fixed.

Shut down the producer and restart the reader. A local venue filter works. A torn update leaves the original frame and IDs intact. Save both queries and the captured image.

### M1 · The board stays up

Sign the export, pull from configured seeds over SSH or HTTP and boot an approved widget on a Linux kiosk. Install once through a restricted command or tool. Generate a fresh widget on edition changes. Let the host update age and connectivity between editions. Trial peer transport separately.

Two physical machines demonstrate installation, agent exit, offline reboot and reconnect. A third peer identity serves the original signature with the publisher down. State which peers shared hardware. Repeat with invalid and conflicting input.

### NeWS · Talk to the same running program

Follow PSCat epic 1813. Build hit testing and semantic inspection, a bounded host call that keeps updates, dictionary events, then open and attach operations in one session server. Expose a runtime instance ID. Treat saved-state restoration as a second experiment.

Client A installs code and exits. Authorized B updates the same instance with a data message. Capture the unchanged code digest, instance ID and zero source bytes resent. Separately restart from a checkpoint and compare replay.

### M5 · Change a live application

First add a second view and revision checks. Next test an approved behavior change with a state migration. Then test checkpoint transfer. Measure the kiosk before adding a second host backend or experimenting with replaceable window policy.

Two clients attempt conflicting edits. The winner preserves selection on both screens. Reject an unapproved grant increase. Recover the previous code and state after a failed migration.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/stage/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/stage/INIT.md
