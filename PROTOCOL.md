# Commons provider contract · draft 0.1

Use this proposal to build a fake client and provider first. Freeze only what passes tests with two independent implementations. All names below are proposed.

## Registration and calls

A trusted operator installs an out-of-process adapter with a versioned descriptor. Use bounded, newline-delimited JSON over private local pipes initially. Reserve stdout for protocol replies and stderr for redacted diagnostics. For a remote peer, bind the session to an authenticated channel before accepting any method. A provider restart gets a fresh instance epoch. Registration expires unless refreshed.

```json
{"api":"commons/1","provider":"speakeasy","kind":"org.agora.publication/1","instance":"seed-b-07","resource":"pub-fixture","verbs":["describe","follow","sync","versions","resolve","unfollow"],"events":["head.changed","copy.verified"],"limits":{"maxRequestBytes":65536}}
```

Resource identity is stable across endpoint changes. Resolve aliases such as “kitchen” inside the caller's namespace. A peer address is a routing hint. A public key identifies an issuer. A publication ID identifies an immutable lineage. A digest identifies bytes. Use separate fields for each.

```json
{"api":"commons/1","request":"r42","method":"sync","resource":"pub-fixture","params":{"sequence":2},"deadlineMs":15000,"grantRef":"local-session-g7","idempotencyKey":"sync-fixture-2"}
```

```json
{"request":"r42","result":{"state":"verified","sequence":2,"artifactRef":"artifact-b-2","eventCursor":18}}
```

The session resolves grantRef. Never accept a caller's assertion of its own identity. Local references are opaque off-node. Resolve artifactRef to a read-only path only for an authorized co-located consumer. Use a transfer endpoint for remote access. Keep content out of discovery responses.

|Family|Core operations|Resource-specific behavior|
|---|---|---|
|Catalog|discover, describe|Filter before listing, paginate, expire stale hints|
|Exclusive or limited resource|acquire, renew, release|Return provider epoch, fencing number, lease ID and expiry|
|Durable subscription|follow, sync, resolve, unfollow|Record local desired state, track last success, keep verified revisions|
|Execution|submit, status, cancel|Return durable job and attempt IDs, surface uncertain completion|
|Presentation|present, update, inspect, close|Reference app and view separately, enforce expected revision|
|Observation|subscribe, resume|Deliver event ID, resource ID and cursor. Deduplicate and resync on gaps|

Providers implement only declared families. Allow unknown optional fields, reject incompatible major versions and unsupported verbs. Proposed failures include denied, expired, stale_epoch, conflict, unsupported, offline, exhausted, integrity_failed and outcome_unknown. A client retries only safe requests with the same principal, operation, payload and key. An identical key with a different payload is a conflict. Use bounded queues and return exhausted under pressure. An event describes a change and never carries authority.

## Publishing a Scene edition

1. Build in a private producer root. Export a separate approved snapshot. Run source-policy checks and the actual Scene validator. Refuse incomplete builds for the first feed.
2. Create a signed manifest with publication ID, issuer key ID, increasing sequence, previous manifest digest, creation time, payload digest and byte count, media type, schema ID and compatibility version. Keep mutable peer hints outside the signature. Specify canonical signed bytes and deterministic test vectors before interoperability. Use established signing and hashing libraries.
3. The subscriber pins the publisher when accepting the invitation. Check grant, issuer, signature, sequence, size and content digest. Stage bytes under a temporary name on the destination filesystem. Reject untrusted paths, links and excessive expansion for directory imports.
4. A generic verified version becomes available through Speakeasy. Twiddle validates the payload separately, then activates its own current pointer. A valid signature on an incompatible payload cannot displace the working board. Flush data and atomically replace the pointer, retaining the prior version. A reader pins one immutable version per query.
5. The view resolves the local dataset and rebuilds indexes. Read status distinguishes last known head, current local version, last sync time, generation time and offline state. A disconnected peer cannot know a newer head unless it previously saw one.
6. Roll back an active view by explicitly selecting a known-good revision while preserving the highest trusted sequence. A publisher correction uses a higher sequence. Quarantine two heads at the same sequence. Request missing lineage after a gap.
7. Revoke future access and rotate keys when appropriate. Purge only under an explicit retention policy. Replication of private material remains disabled until a private distribution review.

## Conformance fixtures

|Case|Pass condition|
|---|---|
|Duplicate publish event or dropped notification|Exactly one local activation after reconciliation|
|Valid artifact containing a future Twiddle schema|Speakeasy retains verified bytes. Scene stays on the prior compatible edition.|
|Second unrelated payload type|Same provider and core binary, different local reader|
|Lease held across provider restart|Old fencing number and epoch rejected|
|Browse with another principal|No private titles, owner identities or endpoint hints leak|
|Publisher unavailable, B online|C accepts the original signed edition from an authorized B|
|Worker disappears after side effect|Caller sees outcome_unknown pending reconciliation|
|Lost event cursor|Client requests a fresh snapshot and resumes|
