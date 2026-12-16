# Twiddle Scene · A

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Turn a noisy evening into one reliable edition

A show moves from Moon Room to Clay Hall. Someone who saved the show expects to find it again. Only the application knows that a change of venue can still describe the same event.

## First build

Add a reviewed export step to the producer. Whitelist public fields and use a persistent publisher ID map for each event occurrence. Preserve legacy aliases when source-derived IDs change. In a subscribed profile, bind TWIDDLE_SCENE_DATASET to the selected snapshot. Guard both first startup and refresh against launching the builder. Reuse the existing Python loader for supported fields and version the new schema before depending on cancellation.

## Proposed interface

~~~
proposed export row, edition 42
{"event_id":"ev7","legacy_ids":["old12"],
 "venue":"Clay Hall","status":"cancelled",
 "day":"2026-12-18","zone":"America/Los_Angeles"}
subscriber state = active digest + pin + rejected digests
~~~

## Recovery

An absent row might mean an incomplete source. Require an explicit cancellation for the badge. If a match is ambiguous, surface it for producer review. Refuse partial datasets, duplicate IDs and future schema versions. Keep one digest pinned for the entire query.

## Evidence

Correct the day, room and headliner of ev7 across fixtures. A saved link still resolves. A cancellation stays visible. On an empty subscriber, starting and pressing refresh yields a waiting state with zero collection attempts.

## Integration context

### A · Draw a real local board

Lock working commits and fonts. In two clean directories, export three fictional events and build a second edition with a correction, a cancellation and an addition. Query it with the actual loader and render a trusted board. Keep the fixture clock fixed.

Shut down the producer and restart the reader. A local venue filter works. A torn update leaves the original frame and IDs intact. Save both queries and the captured image.

### M1 · The board stays up

Sign the export, pull from configured seeds over SSH or HTTP and boot an approved widget on a Linux kiosk. Install once through a restricted command or tool. Generate a fresh widget on edition changes. Let the host update age and connectivity between editions. Trial peer transport separately.

Two physical machines demonstrate installation, agent exit, offline reboot and reconnect. A third peer identity serves the original signature with the publisher down. State which peers shared hardware. Repeat with invalid and conflicting input.

### M4 · Add intelligence and invitations

Use a deterministic model fixture before enabling a local model. Add explicit spend and locality policy. Deliver a show link through two mailboxes, then an optional relay. Verify each new source connector on sanitized input before export.

The model disappears and the board still functions. A local-only request has no egress. Redelivery creates one visible invitation. The recipient can resolve a moved show only with their own access.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/twiddle/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/twiddle/INIT.md
