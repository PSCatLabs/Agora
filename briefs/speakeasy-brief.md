# Speakeasy · M1

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Get the same edition from any permitted seed

The Mac mini may be asleep when a new screen comes online. The screen can still verify who published the bytes, even when another peer supplies them.

## First build

Start with a standalone signer, verifier, content store and configured seed list. Sign the exact canonical manifest bytes and publish the head last. Persist verified manifests by digest. Transfer into a size-limited temporary file, hash it, flush it and rename on the same volume. Expose a read-only artifact handle to Twiddle. Keep Iroh behind the fetch interface until a second transport passes the same fixtures.

## Proposed interface

~~~
follow(publication, issuer_key, seed_hints)
fetch(manifest_digest, offset) → bytes
verify(manifest, signature, bytes) → artifact_ref
head = {publication, sequence, manifest_digest}
~~~

## Recovery

On interruption keep a partial file keyed by the expected digest. Resume only for the same object, then rehash the entire result. A server without range support restarts from byte zero. Quarantine conflicting signed heads and request missing predecessors. Verification never changes the displayed edition.

## Evidence

Seed a signed snapshot on B. Stop A. C verifies the snapshot against A’s pinned public key while reading from B. Repeat with a forged signature, wrong digest and interrupted copy. A valid future schema reaches verified storage only.

## Integration context

### M1 · The board stays up

Sign the export, pull from configured seeds over SSH or HTTP and boot an approved widget on a Linux kiosk. Install once through a restricted command or tool. Generate a fresh widget on edition changes. Let the host update age and connectivity between editions. Trial peer transport separately.

Two physical machines demonstrate installation, agent exit, offline reboot and reconnect. A third peer identity serves the original signature with the publisher down. State which peers shared hardware. Repeat with invalid and conflicting input.

### M6 · Rehearse failure and recovery

Lock a compatible set of releases. Rehearse a partition, an interrupted upgrade, key rotation and rollback. Evaluate an optional relay and collect traces from the real devices. Keep sensitive feeds out of the pilot until offline and revocation policy has passed review.

A second operator can reproduce the demo, diagnose the active version and restore the prior release. Publish the failure matrix, operating envelope and any gaps in hardware or deployment coverage.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/speakeasy/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/speakeasy/INIT.md
