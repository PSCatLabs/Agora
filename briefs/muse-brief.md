# Muse · M1

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Make the second screen an appliance

A kiosk earns its place when someone can pull the plug, put it back and see useful information without opening a terminal.

## First build

Use a Linux mini PC and a local Chromium kiosk first. A service manager launches Stage with a restricted profile and a local bundle. Bring up the last approved view before the network timer starts. Store the paired device identity separately from disposable application caches. Provide a visible recovery screen and local unpair control.

## Proposed interface

~~~
boot → check local policy → open active revision
     → first usable frame → start background sync
metrics: boot_id, first_frame_ms, filter_ms, rss_kib
~~~

## Recovery

If the clock cannot establish grant validity, do not show restricted data. Label public data with unknown age when appropriate. Back off repeated crashes and offer local recovery. Keep the previous system image available through the first successful boot after an upgrade.

## Evidence

Cold boot offline, filter, wake after suspension, reconnect and interrupt an upgrade. Record first usable frame and idle resources. Use that baseline to decide whether a direct display backend justifies its maintenance cost.

## Integration context

### M1 · The board stays up

Sign the export, pull from configured seeds over SSH or HTTP and boot an approved widget on a Linux kiosk. Install once through a restricted command or tool. Generate a fresh widget on edition changes. Let the host update age and connectivity between editions. Trial peer transport separately.

Two physical machines demonstrate installation, agent exit, offline reboot and reconnect. A third peer identity serves the original signature with the publisher down. State which peers shared hardware. Repeat with invalid and conflicting input.

### M5 · Change a live application

First add a second view and revision checks. Next test an approved behavior change with a state migration. Then test checkpoint transfer. Measure the kiosk before adding a second host backend or experimenting with replaceable window policy.

Two clients attempt conflicting edits. The winner preserves selection on both screens. Reject an unapproved grant increase. Recover the previous code and state after a failed migration.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/muse/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/muse/INIT.md
