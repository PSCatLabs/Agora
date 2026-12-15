# Agora · A distributed operating environment for agents

Design proposal · 14 December 2026 · Working names only

An agent can leave a working application behind. Its owner controls which devices participate, which data moves and how much computation it may consume. A disconnected device still does useful work. The first proof is a show board on a second computer that continues answering questions when the publisher goes away.

## One collection run, many readers

The Mac mini runs Twiddle’s existing scene builder. It collects and reconciles source records once per edition. An explicit export step selects material cleared for the intended subscribers. Speakeasy signs a publication manifest and makes the approved snapshot available. A subscriber fetches from the publisher or another authorized seed, verifies the edition, validates it using Twiddle’s loader and activates a local copy. Scene builds its own day and venue indexes. Stage shows a view of those local results. A click, filter or redraw never contacts the collector.

A subscriber follows a publication, so “publish to everyone” means authorized followers can converge when they reconnect. Send a small head-change hint and let each peer pull missing content. Polling a known peer also works when a hint is lost. Start with full snapshots and one signing publisher per feed. Measure actual sizes and change rates before adding deltas. Defer collaborative edits and conflict-free replicated data types until a dataset needs multiple writers.

## Three things with different lifetimes

|Thing|Example|What survives a partition|
|---|---|---|
|Live service|Display, model endpoint, compute slot|An existing local program may run under current policy. New remote allocations wait or fail.|
|Published resource|Oakland shows edition 42|The verified copy and its indexes remain readable under the retention policy. Freshness is explicit.|
|Addressed message|“Meet at this show?”|The sender can retain an outbox entry until acknowledgement or expiry. A recipient still needs access to linked data.|

This extends the October Speakeasy content and messaging note. Share peer connectivity where useful and keep delivery semantics distinct. The note assumes working P2P sync. The current Speakeasy README describes a design-only project, so the plan budgets for a real exchange.

## System map

![Direct and pooled resource access](commons.png)

Commons supplies identity, discovery, resource references, rights and a small provider interface. Dispatch is an optional provider representing a pool. A direct request names its destination. A pooled request names constraints. A worker must confirm a reservation before accepting work. Data travels over the service’s own protocol. The gateway carries user intent, handles and bounded status.

![Stage and host policies](stage.png)

Stage accepts a request for a view. The host may refuse placement or choose different geometry. On macOS and a Linux desktop the system window manager retains authority. A browser can host a TV page. An appliance may own the whole screen. Keep a compositor and a privileged policy interpreter optional until a second backend justifies them. Measure the difference between local and remote policy with a drag and a burst of updates.

## Why the dataset is a resource

A storage key names bytes. A publication names an evolving, attributed collection with subscriptions, verification, version selection and freshness. A query service may also exist, but it has separate permissions and availability. In this first implementation only the local Twiddle reader understands the shows. A second opaque example such as a transit timetable must work with the same Speakeasy provider and no changes to Commons.

The local catalog maps a publication to its validated versions and seed hints. A private installation may advertise only the existence of a peer until pairing. Do not expose subscription names, private membership or data locations through multicast. A peer holding a copy has no automatic right to redistribute it.

## Authority and failure

1. Pair devices explicitly and bind the peer identity to an owner-approved trust record. Differentiate a user, an agent session, a workload and a persistent application. Private app grants require an explicit owner decision.
2. Start with known addresses. Treat LAN announcements as untrusted hints. Authenticate the peer before returning a filtered catalog. Evaluate outbound rendezvous or relay for remote peers. Keep local operation independent of it.
3. Bind each grant to issuer, audience, subject, resource, actions and expiry. Enforce at the provider on each action. Refuse broader delegation. Record actor, request ID, decision, resource and cost without credential or content dumps.
4. A short-lived lease can govern compute or a surface. A subscription is durable desired state. A lease ending does not magically erase previously copied plaintext. Document retention, key rotation and revocation limits before private releases.
5. Pin executable bundles, keep data inert, limit permissions and isolate untrusted code separately. Provider plugins are operator-installed. Discovery alone can never install code.
6. For a local-only inference request, filter out cloud providers before ranking. If the allowed set is empty, return an explicit failure. For non-repeatable external actions, reconcile an uncertain result before retrying.

## Design decisions still open

- Trial Iroh in standalone Speakeasy. Reuse transport and identity adapters only after demonstrating compatibility with invitation scope and key rotation. Keep a second fake transport for conformance.
- Start with immutable version directories and a local JSON pointer. Use a transactional catalog if more than one writer needs to commit. Keep publisher sequence separate from payload schema version.
- Start with a desktop or kiosk host and a trusted scene template. Budget a separate isolation review before loading arbitrary programs. A hardware-specific compositor needs evidence from the kiosk benchmark.
- Keep working names internal until naming checks. Vault and Oracle in particular should use qualified binary or package names.

## Source trail

[PSCat PR #1812](https://github.com/PSCatLabs/pscat/pull/1812) and [PR #1818](https://github.com/PSCatLabs/pscat/pull/1818) establish the original scope of the live surface experiments. The [design history](BACKGROUND.md) connects the sketches and films to the later display server and distributed resource proposals.

- [Twiddle Scene architecture](https://github.com/jeromebanks/twiddle/blob/main/docs/SCENE-ARCHITECTURE.md) and [Twiddle](https://github.com/jeromebanks/twiddle) describe the current local reader, builder and environment override.
- [Speakeasy brief](https://github.com/jeromebanks/speakeasy/blob/main/INIT.md) and [README](https://github.com/jeromebanks/speakeasy) describe the scope and initial networking trial.
- October 2026 working note, speakeasy-p2p-content-messaging-architecture.docx, sections 1–3 and 12–13. Its connectivity assumptions need a fresh test.
- [Fable design](https://github.com/PSCatLabs/pscat/blob/2fdbdd99/docs/design/news-on-pscat.md), [Opus response](https://github.com/PSCatLabs/pscat/blob/e8b04f04/docs/design/news-on-pscat-response.md), [epic 1813](https://github.com/PSCatLabs/pscat/issues/1813) and [psanim widget notes](https://github.com/PSCatLabs/psanim/blob/fdb4aba6/docs/widgets.md). These are inputs, not commitments to their original phase order.
