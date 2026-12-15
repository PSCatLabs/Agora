# Build order and release budget

Start with A. Start B against a fixture without waiting for C. Merge the local runtime and working peer exchange at D. After D the compute, messaging and authoring tracks can overlap where contracts are stable. The order below is a practical release train for one lead. The letters are planning milestones, not upstream version numbers.

|Release|Increment|Incremental effort|Cumulative effort|
|---|---|---|---|
|A|Local board|3.5–7 days / 120–280k|3.5–7 days / 120–280k|
|B|Peer exchange|6–12 days / 230–555k|9.5–19 days / 350–835k|
|C|Local runtime|14–26 days / 510–1190k|23.5–45 days / 860–2025k|
|D|Agent to device|14–28 days / 525–1255k|37.5–73 days / 1385–3280k|
|E|Distributed work|10–20 days / 380–905k|47.5–93 days / 1765–4185k|
|F|Intelligence and messaging|12–25 days / 475–1145k|59.5–118 days / 2240–5330k|
|G|Live authoring|24–48 days / 915–2180k|83.5–166 days / 3155–7510k|
|H|Resilience pilot|25–50 days / 970–2305k|108.5–216 days / 4125–9815k|

## How to use the estimates

One day is one engineer supervising coding agents for about six focused hours, including review, local tests and integration. Five such days make a workweek. Parallel agents may reduce elapsed time on independent work. Hardware waits, external approvals, model throttling and procurement are excluded. A and B are additive for a serial build. The browser simulation is already included separately and needs no build.

Tokens are thousands of aggregate model input and output tokens across agent sessions, including repeated context, tool results and retries. They are planning allowances, not a measured throughput forecast or billing quote. Cached tokens and reasoning are counted only once when included in provider totals. A small compatibility task assumes roughly one short session. A high-risk subsystem assumes several 30–60k context cycles plus integration and review. Estimates cover implementation through the stated pilot gates, including docs and tests. No production SLA, security certification, universal device support or unlimited source connectors are implied.

L means adapter or regression work. M means bounded cross-component work. H means concurrency, distributed failure, untrusted execution, device integration or durable state. Complexity is the highest risk in each component. Expect upper estimates for transport changes, platform-specific input and sandbox work. Re-estimate after A and B using tokens and human hours per accepted increment. Track input, cached subset, output, failed attempts and active review time separately. If transport or native isolation spikes fail, rescope before committing to D. Reserve 25% outside the tables for planning a funded pilot.

## Component totals

|Project|Role|First|Risk|Effort|Brief|
|---|---|---|---|---|---|
| [Agora](agora/DESIGN.md) | Distribution and acceptance suite | A | M | 5–9 days / 175–405k | [INIT](agora/INIT.md) |
| [Twiddle Scene](twiddle/DESIGN.md) | Domain producer and offline reader | A | M | 5–10 days / 190–470k | [INIT](twiddle/INIT.md) |
| [PSCat](pscat/DESIGN.md) | Imaging engine and PostScript libraries | A | H | 3.5–7 days / 115–300k | [INIT](pscat/INIT.md) |
| [psanim](psanim/DESIGN.md) | Clock and animation runtime | C | H | 3–5 days / 100–220k | [INIT](psanim/INIT.md) |
| [Stage](stage/DESIGN.md) | Display server and window policy | A | H | 13–26 days / 510–1220k | [INIT](stage/INIT.md) |
| [Speakeasy](speakeasy/DESIGN.md) | Verified publication and replication | B | H | 11–22 days / 425–1000k | [INIT](speakeasy/INIT.md) |
| [Commons](commons/DESIGN.md) | Peer daemon and provider contract | C | H | 14–26 days / 560–1270k | [INIT](commons/INIT.md) |
| [Commons MCP](commons-mcp/DESIGN.md) | Agent gateway | D | M | 3–7 days / 115–295k | [INIT](commons-mcp/INIT.md) |
| [Dispatch](dispatch/DESIGN.md) | Resource pools and placement | E | H | 6–12 days / 220–535k | [INIT](dispatch/INIT.md) |
| [Kiln](kiln/DESIGN.md) | Portable WASM execution | E | H | 6–13 days / 245–575k | [INIT](kiln/INIT.md) |
| [Vault](vault/DESIGN.md) | Object storage provider | E | M | 5–10 days / 185–450k | [INIT](vault/INIT.md) |
| [Oracle](oracle/DESIGN.md) | Inference routing and accounting | F | H | 6–12 days / 240–555k | [INIT](oracle/INIT.md) |
| [Atelier](atelier/DESIGN.md) | Persistent application authoring | G | H | 9–18 days / 370–850k | [INIT](atelier/INIT.md) |
| [Muse](muse/DESIGN.md) | Dedicated display appliance | D | H | 6–13 days / 210–520k | [INIT](muse/INIT.md) |
| [Post](commons-post/DESIGN.md) | Addressed messaging | F | M | 4–8 days / 150–360k | [INIT](commons-post/INIT.md) |
| [Agora SDK](agora-sdk/DESIGN.md) | Client bindings and conformance | G | M | 3–6 days / 110–260k | [INIT](agora-sdk/INIT.md) |
| [Registry](agora-registry/DESIGN.md) | Application and provider distribution | G | H | 4–8 days / 145–360k | [INIT](agora-registry/INIT.md) |
| [PSCat MCP](pscat-mcp/DESIGN.md) | Stateless still rendering | D | L | 0.5–1 days / 15–45k | [INIT](pscat-mcp/INIT.md) |
| [psanim MCP](psanim-mcp/DESIGN.md) | Stateless animation rendering | D | L | 0.5–1 days / 15–45k | [INIT](psanim-mcp/INIT.md) |
| [PSCat Cloud](pscat-cloud/DESIGN.md) | Deployment compatibility | H | L | 1–2 days / 30–80k | [INIT](pscat-cloud/INIT.md) |

## A · Local board

**Order** — agora → twiddle → pscat → stage

**Exit test** — Use the existing reader and a trusted template. Two directories on one machine. Show the local board, filter offline and reject a torn copy.

|Component|Increment|Effort|
|---|---|---|
|agora|Build a revision lock, synthetic fixture generator entry point and clean reset command.|1–2 days / 35–75k|
|twiddle|Create fictional edition fixtures and a deterministic offline query test against the current reader.|1–2 days / 30–75k|
|pscat|Establish a trusted, escaped text template and image fixture with current APIs.|0.5–1 days / 15–40k|
|stage|Display the board and change the venue filter using the simplest existing host.|1–2 days / 40–90k|

## B · Peer exchange

**Order** — speakeasy → twiddle

**Exit test** — Trial the transport, publish, seed and restart offline. Demonstrate B serving C without A. This can start alongside A.

|Component|Increment|Effort|
|---|---|---|
|twiddle|Implement the subscribed profile, separate sync action, validation and atomic activation.|1–2 days / 40–95k|
|speakeasy|Complete the transport spike and standalone signed exchange with a third seed, resume and version tests.|5–10 days / 190–460k|

## C · Local runtime

**Order** — commons ∥ pscat → psanim → stage

**Exit test** — Freeze local provider v1 with fakes. Exercise persistent, isolated views, bounded events and replay. No WAN required.

|Component|Increment|Effort|
|---|---|---|
|pscat|Add needed stateful host hooks, bounded updates and reusable canvas and hit-test primitives after the gap analysis.|3–6 days / 100–260k|
|psanim|Replay a selection, timeout and update at known ticks. Add a data-only event payload path if missing. Persist app-defined state plus logical time and the consumed event offset.|3–5 days / 100–220k|
|stage|Implement two isolated live surfaces, lifecycle operations, local focus and semantic inspection.|4–8 days / 160–390k|
|commons|Ship local provider registration, a fake publication, a fake display, CLI calls and conformance vectors.|4–7 days / 150–320k|

## D · Agent to device

**Order** — commons → speakeasy + stage → commons-mcp → muse → agora. Run both render adapters separately.

**Exit test** — Pair two peers and show an authorized, durable TV board via MCP. Client exit and reboot must preserve the view. The kiosk uses existing OS services.

|Component|Increment|Effort|
|---|---|---|
|agora|Package the two-device demo with trace collection and explicit permission setup.|1–2 days / 40–90k|
|stage|Register a display provider, enforce grants and support an independent application lifetime.|2–4 days / 70–170k|
|speakeasy|Add the optional publication adapter, catalog and head events using Commons without adding a required daemon.|2–4 days / 75–170k|
|commons|Add paired peers, authenticated resource discovery, scoped grants, lease fencing and reconnect tests.|5–9 days / 200–450k|
|commons-mcp|Expose authorized discovery and presentation to one agent and verify cross-principal isolation.|2–4 days / 70–175k|
|muse|Launch the board in a paired Linux kiosk with local cache, reboot and reconnect.|1–3 days / 40–110k|
|pscat-mcp|Run existing tests and a fixture preview. Only change adapter code for demonstrated engine compatibility gaps.|0.5–1 days / 15–45k|
|psanim-mcp|Run a recorded input sequence through the clip service. Add an optional fixture for supported payloads only after psanim stabilizes.|0.5–1 days / 15–45k|

## E · Distributed work

**Order** — vault ∥ kiln → dispatch

**Exit test** — Write a WASM aggregate to storage through a scoped handle. Busy-worker placement and direct invocation both pass.

|Component|Increment|Effort|
|---|---|---|
|dispatch|Implement a two-worker constrained scheduler with deterministic placement and reservations.|3–6 days / 110–275k|
|kiln|Run the bounded aggregation module with explicit inputs, cancellation and reproducible outputs.|4–8 days / 160–360k|
|vault|Implement local and S3-compatible adapters for the agreed operation subset and check streamed digest integrity.|3–6 days / 110–270k|

## F · Intelligence and messaging

**Order** — oracle ∥ commons-post ∥ twiddle → commons-mcp

**Exit test** — Summarize locally, deliver an offline show link and validate an approved connector using sanitized captures. No cloud fallback.

|Component|Increment|Effort|
|---|---|---|
|twiddle|Add the source-adapter and approval contract plus one authorized, recorded input connector. Keep source credentials producer-only.|3–6 days / 120–300k|
|commons-mcp|Add typed job, usage and message tools with cancellation and bounded, redacted output.|1–3 days / 45–120k|
|oracle|Implement fake, local and opt-in cloud adapters with locality filters, streaming and budget reservations.|4–8 days / 160–365k|
|commons-post|Build two mailboxes plus a Mac mini relay profile. Persist an outbox, deduplicate by sender and message ID and expire pending envelopes. Add a read-only Scene link resolver.|4–8 days / 150–360k|

## G · Live authoring

**Order** — stage → atelier → agora-registry. SDK and Muse can proceed against frozen contracts.

**Exit test** — Modify the running application from a second client, show two views, roll back, install offline and exercise a dedicated display profile.

|Component|Increment|Effort|
|---|---|---|
|stage|Add replaceable PostScript window policy, multi-view placement, checkpoint transfer and a second host backend.|6–12 days / 240–570k|
|atelier|Implement a persisted application revision, a second live view and transactional edit and rollback.|6–12 days / 250–580k|
|muse|Package a recoverable device image, test updates and local controls, and benchmark a dedicated display backend.|5–10 days / 170–410k|
|agora-sdk|Keep initial bindings in Commons. Extract only when a second consumer needs independent release cadence. Provide a fake provider harness and versioned examples.|3–6 days / 110–260k|
|agora-registry|Begin with a local index and digest-pinned artifacts in an existing store. Verify trust and show permission changes before installation. Keep install separate from execution.|4–8 days / 145–360k|

## H · Resilience pilot

**Order** — commons → speakeasy. Harden kiln, vault, dispatch and oracle in parallel. Then atelier, pscat-cloud and agora.

**Exit test** — Run a multi-peer soak, partition and recovery tests, private distribution review, optional relay trial, compatibility checks and a reversible pilot release.

|Component|Increment|Effort|
|---|---|---|
|agora|Pin compatible builds, run the full rehearsal and publish a local upgrade and rollback report.|3–5 days / 100–240k|
|speakeasy|Exercise private invitations, key rotation, seed authorization, missed updates and a relay-assisted network trial.|4–8 days / 160–370k|
|commons|Exercise opt-in LAN discovery, Internet rendezvous, relay fallback, identity rotation and partition recovery.|5–10 days / 210–500k|
|dispatch|Add pool aggregation, quotas, durable reconciliation, fairness metrics and failure injection.|3–6 days / 110–260k|
|kiln|Harden execution isolation, audit host access and test failure containment under resource pressure.|2–5 days / 85–215k|
|vault|Add retention, version-aware cleanup, interrupted transfer recovery and backend failure tests.|2–4 days / 75–180k|
|oracle|Validate provider failover, reconciliation and audit under cancellation and partial billing information.|2–4 days / 80–190k|
|atelier|Exercise schema migrations, permission diffs, concurrent edits and crash recovery.|3–6 days / 120–270k|
|pscat-cloud|Prepare a local deployment plan and staging smoke-test script for preview compatibility. Document the previous known-good image.|1–2 days / 30–80k|
