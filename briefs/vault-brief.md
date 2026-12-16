# Vault · M3

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Move large objects without filling the conversation

A worker needs the edition and a place to write counts. A short-lived handle lets it do both without learning anyone’s storage credentials.

## First build

Define a small local object store and an S3-compatible adapter. Resolve a namespace and prefix grant to a scoped stream. Implement head, conditional put, get, paginated list and delete. Verify a content digest separately from backend version metadata. Expose committed versions only after the write completes.

## Proposed interface

~~~
put("counts/day", if_version:"v6", bytes)
  → {ref:"obj17", version:"v7", sha256, size}
get("obj17", range) → bounded stream
~~~

## Recovery

Two writers can both read v6. Use a backend atomic precondition so only one wins. Fail unsupported conditions explicitly. Isolate namespaces, reject path traversal and reap abandoned uploads without deleting a version pinned by an application checkpoint.

## Evidence

Race the two updates against each adapter. Compare read-back hashes, interrupt an upload, expire a prefix grant and prove a currently referenced version survives cleanup.

## Integration context

### M3 · Put spare compute to work

Implement a local store, one compatible remote backend and a bounded count-by-day module. Run the job directly, then add a two-worker pool with a deterministic clock. Track attempts and budget reservations.

Direct and pooled results match. Race workers, drop an acknowledgement and restart a provider. Produce one committed artifact or an explicit uncertain result. Remove Dispatch and rerun directly.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/vault/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/vault/INIT.md
