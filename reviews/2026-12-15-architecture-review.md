# Agora · Independent architecture review

Reviewer: Claude Opus 5.5 · 15 December 2026 · Reviewed at agora `0a598f0`

This review follows [CLAUDE.md](../CLAUDE.md). The design files are left unchanged. Line references point to files at `0a598f0`. Upstream evidence was read at these commits:

| Repository | Commit | What was read |
|---|---|---|
| PSCatLabs/pscat | `b9a24cc` (main), PR heads for #1812 and #1818, `e8b04f0` (branch `docs/news-window-system-response`) | `docs/design/news-on-pscat.md`, `examples/oop_psanim/*`, `tests/oop_psanim.rs`, `src/host.rs`, `include/pscat.h`, both films, the Opus response |
| PSCatLabs/psanim | `a9e8c74` (main) | `crates/psanim/src/engine.rs`, `docs/widgets.md`, `web/widget-core.js`, `Cargo.toml` |
| jeromebanks/twiddle | `758d0ed` (main) | `src/twiddle/scenespec/dataset.py`, `docs/SCENE-ARCHITECTURE.md`, `src/twiddle/scene/app.py` |
| jeromebanks/speakeasy | `93294b6` (main) | the whole repository (README, INIT, AGENTS, CLAUDE) |

## Verdict

**Keep the direction and change the plan.**

Astra's design is strong on failure semantics. It separates publication from storage and from messaging. It keeps freshness honest offline. It has fencing, `outcome_unknown`, idempotency keys, and "discovery never installs code". It names conformance fixtures up front, and DEMO.md is careful to separate simulation from evidence. That work should be kept.

The plan around it is the problem. It has 20 projects (12 new) and 108.5–216 engineer-days. It builds a peer daemon, a P2P transport and a display server before the first board appears on a second screen. The design's central promise is that an application survives the agent leaving. No component owns that promise until release G.

The current engines can put a real Twiddle board on a second machine, surviving publisher loss and an offline reboot, in about 2–3 weeks. The roadmap gets there at release D, after 37.5–73 days.

**Do not start release C as written.** Approve release A. Replace C and D with milestone M1 (section 5). Run the NeWS engine work as a separate, smaller track in pscat and psanim.

## 1. Demonstrated behavior and proposed features

| Claim | Status | Evidence |
|---|---|---|
| `lib/oop.ps` objects keep state across ticks in a stateful psanim movie | **Demonstrated** | news-on-pscat.md §1 and §7. All 150 frames of `cast.ps` and `desk.ps` match pixel for pixel between pscat and psanim. The pscat side runs in `tests/oop_psanim.rs`. |
| Real clicks reach objects through hit regions | **Demonstrated by hand only** | `psanim frame --signals clicks.csv … --frame 140` (§7 table). "CI has no psanim, so the psanim rows above are a record of a hand run, not a test." |
| The browser widget delivers `hit.NAME` | **Exists** | psanim `web/widget-core.js:164–167` |
| An agent sends a program, disconnects, and sends a message later | **Not built** | news-on-pscat.md:92 (gap 5, "the largest gap between what exists and NeWS"). The psanim and pscat MCP servers run one child process per call. |
| A host hands a running movie structured data | **Not built** | psanim `engine.rs:1324–1342`: `set_signal`, `set_text` and `push_event` only. Gap 3 is at news-on-pscat.md:90. |
| A host call that keeps the changes it makes | **Not built** | pscat offers `/redraw`, which rolls back (`host.rs:2742–2833`). Roadmap item 2.1 of epic #1813 is open. |
| Objects written out and restored | **Not built** | news-on-pscat.md:93 (gap 6). Items 2.3 and 2.4 are open. |
| Canvas tree, interests, focus, toolkit | **Sketched** (`desk.ps`, all classes in one file) | The film at 82 s labels "canvases, events, processes" as *sketched*, and the toolkit and agent protocol as *planned*. |
| Atomic dataset publication, future-schema refusal, torn-file detection, stable show IDs | **Exists in Twiddle** | SCENE-ARCHITECTURE.md:253–258 and `dataset.py:66–108` |
| First-class show cancellation | **Missing** | The show fields are `id, venue_id, day, venue, bands, age, price, times, notes, flags, …` (SCENE-ARCHITECTURE.md:240) |
| Signed P2P exchange | **No code** | Speakeasy README: "no networking or security implementation has been built" |
| Display server, window policy, multi-peer deployment | **Design only** | BACKGROUND.md:23. The Opus response (`e8b04f0`) is on an unmerged branch marked "Not adopted". |

**Version lineage (updated 15 Dec).** pscat v0.8.0 is tagged on `release-0.8` (`a684c21`, 4 Dec), and `main` has not bumped its `Cargo.toml` (still 0.7.1). `lib/oop.ps` is on `main` but **not** in v0.8.0. It ships in 0.9.0, which is in progress, so the film's "in pscat 0.9.0 · exists" means "on main, unreleased". psanim v0.3.0-rc.1 (being released now) still pins `pscat = "0.8.0"` and has the same host interface (`set_signal`, `set_text`, `push_event`, plus `set_signal_bank`), with no dictionary events. So until psanim moves to pscat 0.9.0, browser- and C-hosted programs must paste `oop.ps` in (news-on-pscat.md:88). The release A lock should pin pscat 0.8.0 and psanim 0.3.0.

**Films.** I extracted frames at 78, 82, 86 and 90 s of `news-explainer.mp4` and viewed the `news-product.png` contact sheet. The 82 s frame matches BACKGROUND.md:20. I did not watch either film end to end, and I did not re-run the hand-run psanim checks.

## 2. Path traces

### Producer path

Twiddle `scene build` writes the dataset (Mac mini) → an export step (new, unowned code: "explicit export step", DESIGN.md:9) → Speakeasy signs and publishes (no code) → peers seed.

- The export step has no owning component or budget line. twiddle/DESIGN.md:7 says "Publish a reviewed export", but no increment in ROADMAP.md builds the review or approval. Twiddle F (ROADMAP.md:123) adds a *source* approval contract, which is a different thing.
- Twiddle's dataset carries `generated_at`, `complete` and a schema version. It has no publication sequence, so the sequence and previous digest of PROTOCOL.md:39 must live entirely in the Speakeasy manifest. That is fine, but make it explicit, because DESIGN.md:51 says "keep publisher sequence separate from payload schema version".

### Subscriber path

Speakeasy verifies the bytes → Twiddle validates → Twiddle swaps its pointer (PROTOCOL.md:41).

- Twiddle already does atomic `os.replace` and refuses newer versions (SCENE-ARCHITECTURE.md:253–258). twiddle B (ROADMAP.md:70) should be scoped to "point the reader at an activated path and disable the builder". It should not reimplement activation.
- **Hazard:** "With no dataset at all the app runs the builder once itself" (SCENE-ARCHITECTURE.md:288). The `r` key also runs the builder (`app.py:97–111`). twiddle/DESIGN.md:13 correctly asks for a subscribed mode that cannot launch the builder. That is the first subscriber test, not a detail.

### Presentation path

Stage resolves the local dataset and renders → the host window → on Muse, kiosk.

- Twiddle Scene's existing reader is a Textual TUI (`app.py`). It is not a PostScript surface. Release A's "existing reader" (ROADMAP.md:53) can only mean the Python loader API (`dataset.load()`, `shows_at`, `shows_on`). The board itself is new template code.
- Atelier (G) sits on this path for live edits. Through F, the presentation path has no persistent app object, so finding F1 applies.

## 3. Prioritized findings

Severity: **High** blocks the stated goal or causes wrong behavior. **Medium** wastes time or money or leaves a hole. **Low** is hygiene.

### F1 · High · No owner for a running application's identity before release G

**Where:** DESIGN.md:5, 17, 43–44 · PROTOCOL.md:16, 31 · stage/DESIGN.md:33 · psanim/DESIGN.md:13 · muse/DESIGN.md:13 · atelier/DESIGN.md:7 · ROADMAP.md:90

The goal is "an agent can leave a working application behind" (DESIGN.md:5). Release D's exit test requires that "client exit and reboot must preserve the view" (ROADMAP.md:90). Persistent state is claimed in at least five places:

- Stage D: "support an independent application lifetime"
- psanim C: "persist app-defined state plus logical time and the consumed event offset"
- Muse D: "show the last validated board at boot"
- Atelier G: "persist application IDs … ownership"
- Commons D: grants and leases

The only grant shown is session-scoped (`"grantRef":"local-session-g7"`, PROTOCOL.md:16). DESIGN.md:43–44 says grants carry an expiry, are enforced "on each action", and that "a short-lived lease can govern … a surface".

**Failure scenario:** An agent presents the board through Commons MCP and exits. Its session ends and the surface lease lapses. An hour later Muse reboots with the network down. Stage restarts and finds a view whose only grant has expired, with no reachable issuer. It must do one of two things. It can refuse to show the board, which breaks the core promise. Or it can show the board under no principal, which breaks DESIGN.md:43. Both are possible under the current text, and no component decides between them.

**Fix:** Introduce an **app record** at release D, owned by Stage and stored as an immutable file plus a pointer. The record holds:

- `app_id`
- an owner principal of kind *persistent application* (already named at DESIGN.md:41)
- the template digest
- the view definition
- the dataset reference
- a long-lived local grant from the owner, re-checked on reconnect

Atelier G then adds revisions, propose/commit and multi-view to that same record. psanim's state persistence attaches to the record and not to a session. Write the boot rule into Muse: "show the last activated app record, re-validate grants when a peer is reachable."

### F2 · High · The critical path builds platform before evidence

**Where:** ROADMAP.md:3–14, 75–101 · README.md:9

Under the plan, a second display first appears at D, which sits behind:

- Speakeasy's new transport (B, 5–10 days)
- Commons local (C, 4–7 days) and Commons peers (D, 5–9 days)
- Stage's isolated live surfaces (C, 4–8 days)

That is 37.5–73 days cumulative. Nothing before D shows the board on a second machine, so integration risk (fonts, kiosk boot, display sleep, clock skew, time zones) surfaces late.

**Failure scenario:** At day 40 the Iroh trial stalls on NAT or relay behavior, which is the case DESIGN.md:50 and ROADMAP.md:22 already worry about. D is blocked, and still no display demo exists.

**Fix:** Use M1 (section 5). Pull over SSH or HTTP from any seed, with signatures. Run the transport spike in parallel and swap it in behind the same manifest once it passes the PROTOCOL.md:55 fixture.

### F3 · High · The provider families do not cover the planned providers, so "no change to Commons" is untested

**Where:** PROTOCOL.md:25–34 · DESIGN.md:35 · vault/DESIGN.md:13 · oracle/DESIGN.md:7 · commons-post/DESIGN.md:7 · commons-mcp/DESIGN.md:34

The six families are catalog, lease, subscription, execution, presentation and observation. Three planned providers don't fit them:

| Provider | Its operations | Family | Fit |
|---|---|---|---|
| Speakeasy | follow, sync, resolve | Durable subscription | Yes |
| Stage | present, update, inspect | Presentation | Yes |
| Kiln and Dispatch | submit, status, cancel | Execution | Yes |
| Vault | get, put, head, list, delete, conditional write | none | **No** |
| Oracle | streaming chat, embeddings, budget reservation | Execution? (no streaming result) | **Partial** |
| Post | send, ack, expire, store-and-forward | none | **No** |

The extensibility test in DESIGN.md:35 is "a second opaque example such as a transit timetable". That is a new *payload* in an existing kind, not a new *kind*, so it cannot fail. Commons MCP forbids a "universal administrative invoke tool" (commons-mcp/DESIGN.md:34). So every new kind needs a Commons or gateway change, which contradicts the design's own goal.

There is also an inconsistency in PROTOCOL.md itself. The registration example lists the verbs `describe … versions` (line 10), but `versions` belongs to no family, and `describe` sits in Catalog, not Subscription. The example registration is bound to a single `resource`, so a provider serving many publications needs one registration per publication.

**Failure scenario:** At release E, Vault cannot register without a new family. The "frozen" Commons v1 from release C has to change, and so do the SDK (G) and the MCP tools.

**Fix:** Before freezing v1, run the conformance harness against a fake Vault and a fake Post. Then either add one typed `call` family (method plus JSON schema from the descriptor, authorized per method, exposed to MCP as typed tools generated from that schema), or accept that Commons grows a family per kind and drop the claim. Separate *provider registration* from *resource advertisement* in the descriptor.

### F4 · High · Publisher correction and rollback break identity and selection

**Where:** PROTOCOL.md:43 · atelier/DESIGN.md:29 · commons-post/DESIGN.md:13 · twiddle `dataset.py:101–108`

`show_id` = sha1(day | room slug | headliner, or title and times when no bands). A correction to the headliner, room or day yields a **new** ID and drops the old one. A cancellation has no field, so it shows up either as a vanished row or as a free-text flag.

**Failure scenario:**

1. Edition 41 lists "Paper Planets, Moon Room".
2. A viewer on Muse selects it, and a Post link points at its ID.
3. Edition 42 corrects the headliner. The selection silently disappears (Atelier G promises to "preserve selection"), and the Post link resolves to nothing.
4. Separately, an operator rolls back to edition 41 after a bad edition 43. PROTOCOL.md:43 keeps the "highest trusted sequence", so the next routine sync re-activates edition 43. Nothing records that 43 was rejected locally.

**Fix:**

- Twiddle (the identity owner) adds a `supersedes: [old_id]` field, or a publisher-assigned ID that is stable across corrections, plus an explicit `status: cancelled`. Do this before fixtures are frozen in A. DEMO.md:10 already asks for this check.
- A local *pin* record, owned by the activator (Twiddle's subscriber mode), holds "stay on 41 until a sequence greater than 43 arrives". Speakeasy keeps verified bytes and does not activate anything.
- Name the owner of quarantine resolution for two heads at the same sequence. It should be the publisher, through a signed superseding manifest. Today the quarantine state has no exit.

### F5 · Medium · Revocation stops at Speakeasy

**Where:** DESIGN.md:44 · PROTOCOL.md:44 · speakeasy/DESIGN.md:40

Revocation of a subscriber is defined as "revoke future access and rotate keys". Nothing says what Stage does with an open view on a revoked subscriber's device. Nor does it say what happens when a *viewer's* Commons grant is revoked while a board is on screen. DESIGN.md:43 says "enforce at the provider on each action". A board that only repaints from local data performs no provider actions, so it keeps showing.

**Failure scenario:** A friend's device is unpaired. Its board keeps showing the last edition indefinitely, and the plan does not say whether that is intended.

**Fix:** Write the rule down, since all feeds are public until H anyway (DESIGN.md:44, speakeasy README): "Revocation stops sync and future grants. It never closes or wipes existing views. Private feeds need the H review." Assign the Commons-grant-to-Stage notification to Stage D, as one event family on the Observation channel.

### F6 · Medium · NeWS and HyperCard goals are unproven through H

**Where:** BACKGROUND.md:3 · DESIGN.md:52 · stage/DESIGN.md:39 · atelier/DESIGN.md:34 · ROADMAP.md:81–82

| Goal | What the roadmap proves | What remains unproven |
|---|---|---|
| Durable app identity | G (Atelier), via F1's gap | Identity across reboot before G; app identity across devices (checkpoint transfer is a single G line item) |
| Live edits | G: data edits with expected-revision checks | Behavior edits. "Keep executable bundle approval separate from data edits" (atelier/DESIGN.md:34) means the agent can never change *code* live. That is the HyperCard part. |
| Send a program, then talk to it (NeWS) | Nothing. Through D the display runs a "trusted scene template" (DESIGN.md:52, DEMO.md:12). | Session protocol, dictionary events and state that persists. These are pscat epic #1813 items 2.1, 2.2, 2.3, 2.4, 3.1 and 3.2. |
| Multiple views | G | View-to-view consistency when two views edit the same app state concurrently (deferred to H, "concurrent edits") |
| Local window policy | G: "replaceable PostScript window policy" | Isolation of an *untrusted* policy program. DESIGN.md:52 defers isolation of arbitrary programs, and a policy interpreter is exactly that. |

The engine work is underbudgeted. Agora's pscat C line (3–6 days, ROADMAP.md:81) covers "stateful host hooks, bounded updates and reusable canvas and hit-test primitives". That is epic #1813 items 1.1, 1.2, 1.5 and 2.1 at minimum: four tickets, one of which touches `host.rs` and the C ABI with cross-family review. psanim C (3–5 days) needs object serialization (2.3) to persist "app-defined state", but 2.3 is a pscat item and is in nobody's Agora budget.

**Fix:** Run a **NeWS track** in pscat and psanim, outside Agora's distribution work:

1.1 canvas → 1.5 describe → 2.1 keeping host call → 2.2 dictionary events → 3.1 and 3.2 sessions in one MCP server.

Its exit test is the original question: an agent installs a program on a surface, disconnects, reconnects as a different session, sends a data message, and the surface updates without re-sending code. That track is the real NeWS proof. Agora's distribution track only needs it at G.

### F7 · Medium · Duplicate or conflicting responsibilities

| Responsibility | Claimed by | Conflict | Suggested owner |
|---|---|---|---|
| Leases, reservations, fencing | Commons (commons/DESIGN.md:7, "lease lifecycle"), Dispatch (dispatch/DESIGN.md:7, "track reservations") | Two sources of truth for a worker slot. DESIGN.md:27 says the *worker* confirms the reservation, so Dispatch code also runs on workers. | Worker-side admission in the provider. Commons only carries fencing tokens. |
| Budgets and cost | Oracle ("budget reservations"), Dispatch ("per-principal quotas"), Commons audit ("cost", DESIGN.md:43) | Three meters, no reconciliation | One accounting record in Commons. Providers report into it. |
| Signed immutable artifacts | Speakeasy (data), Registry (software, "share integrity primitives where practical"), Vault (digests) | Three manifest formats likely | Registry becomes a Speakeasy publication kind `app-bundle/1`. |
| Persisted app state | Stage, psanim, Muse, Atelier | See F1 | Stage app record, then Atelier |
| Presentation verbs | PROTOCOL.md:31 `present/update/inspect/close`, stage/DESIGN.md:17 `create/update/describe/destroy`, commons-mcp/DESIGN.md:13 `present, inspect` | Naming drift across three documents | PROTOCOL.md wins. Fix the other two. |
| Freshness display | PROTOCOL.md:42 needs Speakeasy's last head and sync time, plus Twiddle's active version and `generated_at` | Neither component owns the combined status line | Twiddle subscriber mode emits one status JSON. Stage renders it. |

Overload: Stage G (ROADMAP.md:136) packs four H-risk items into 6–12 days: window policy, multi-view, checkpoint transfer and a second host backend. Split it.

### F8 · Medium · Token estimates contradict their own definition

**Where:** ROADMAP.md:18–20 · estimates.csv

Tokens are defined as aggregate input plus output, "including repeated context, tool results and retries". A high-risk subsystem is "several 30–60k context cycles". Across all 39 rows the ratio is 4,125–9,815k tokens over 108.5–216 days, about **38–45k tokens per engineer-day**. That is roughly one context window per six-hour day.

A supervised agent session re-sends its context on every turn. Counted as the text defines, a single day of work is typically millions of tokens. Either:

- the unit is really "new tokens" or "billed output", in which case restate it, or
- the figures are one to two orders of magnitude low, in which case the cost model is wrong.

**Fix:** Take ROADMAP.md:22's advice and record input, cached input, output and failed attempts per accepted increment during A. Until then, publish days only.

### F9 · Low · Template drift and hygiene

- Every component INIT.md repeats its DESIGN.md (7–17 identical lines each) plus about 20 lines of shared boilerplate, across 40 files. Edits will drift. Generate INITs from DESIGN.md plus one shared preamble, or keep the shared text once at the root.
- estimates.csv marks increments by component complexity, so "A, stage, H" applies to "display the board using the simplest existing host". Either add per-increment risk, or label the column `component_risk`.
- BACKGROUND.md:31 orders releases A, B, D. ROADMAP.md:3 says the roadmap uses "its own release order". Pick one sequence.
- DESIGN.md:21 and :61 cite an October working note (`speakeasy-p2p-content-messaging-architecture.docx`) that is not in any repository I could reach. Check it in or link it.
- `commons.ps` (not re-rendered for this review): on page 1, Worker A is labelled "Busy" and joined to Dispatch by a dashed edge (line 21), but nothing explains the dash. Label it "skipped" or add a legend.

## 4. Four failure walkthroughs: who owns each transition

### 4.1 Failed transfer (B stops mid-transfer, then restarts)

| Step | State transition | Owner | Specified? |
|---|---|---|---|
| C begins fetching edition 2 from B | catalog: head seen → fetching | Speakeasy | Yes (PROTOCOL.md:40) |
| B dies; partial bytes on C | staged temp → incomplete | Speakeasy | Yes ("never activate partial bytes") |
| C resumes from A or from B after restart | incomplete → verified | Speakeasy (content-addressed resume) | Yes, if iroh-blobs. **Unstated** for any fallback transport |
| Verified → validated → active | pointer swap | Twiddle | Yes (PROTOCOL.md:41) |
| Board shows "update pending / failed 3× since 10:02" | status line | **Unowned** (F7, freshness row) | No |

This path is the best-specified part of the design.

### 4.2 Revoked subscriber

| Step | Owner | Specified? |
|---|---|---|
| Owner revokes C's invitation | Speakeasy (H, "private invitations") | Deferred |
| B refuses to seed to C | Speakeasy seed authorization (H) | Deferred. "A peer holding a copy has no automatic right to redistribute it" (DESIGN.md:37) is the right rule. |
| C's existing board | **Unowned** (F5) | No |
| C's Commons grants to the app | Commons | Partially. Nothing pushes the change to Stage. |

### 4.3 Offline reboot of Muse

| Step | Owner | Specified? |
|---|---|---|
| Boot, start Stage under the service manager | Muse | Yes (muse/DESIGN.md:13) |
| Find which app and view to show | **Ambiguous: Stage, Muse, Atelier** (F1) | No |
| Check that it is still allowed to show it | Commons grant with expiry | **Conflicts** with offline (F1) |
| Load the dataset and show its age | Twiddle reader plus status line | Partially |
| Reconnect → sync → new edition | Speakeasy, then Twiddle | Yes |

### 4.4 Publisher correction

| Step | Owner | Specified? |
|---|---|---|
| Publisher issues a higher sequence | Twiddle builds, Speakeasy signs | Yes (PROTOCOL.md:43) |
| Corrected show keeps its identity | **Twiddle**, but `show_id` changes on correction | No (F4) |
| Selection and links survive | Atelier (G), Post (F) | No, because IDs change |
| Operator rejects the correction and rolls back | activator pin | **Re-advances on next sync** (F4) |

## 5. The smallest end-to-end demo and a revised first milestone

### What ships on current PSCat and psanim

- A static board rendered by `pscat` from a trusted, escaped template (A).
- An interactive board as a **psanim widget** in a browser (`<psanim-widget>`), with the shows baked into the program as literals by a deterministic generator. Venue filters are hit regions → `hit.NAME` events (`web/widget-core.js:164`). State such as the selected venue is tiny and lives in the movie or the host, which is the "state lives in the host" model of psanim's `docs/widgets.md`.
- Freshness, sequence and age printed by the generator. A new edition means a new program, generated by code with no model involved.
- The desktop host (macOS) or kiosk Chromium (Linux) as the display.

No `lib/oop.ps` is needed, which avoids the version mismatch in section 1.

### What genuinely needs engine work

Only the NeWS claims need it: talking to a running program without re-sending it (pscat 2.1, psanim 2.2), state that survives a restart (2.3, 2.4), and sessions over MCP (3.1, 3.2). The board demo needs none of them. Agora D's "update the board without a model call" (DEMO.md:21) is satisfied by regeneration.

### M1 · "The board stays up" · about 10–15 engineer-days, two real machines

1. **Pin.** Exact commits of twiddle, pscat and psanim, plus a disposable HOME (= Agora A, ROADMAP.md:57).
2. **Edition.** Twiddle's serializer writes fictional datasets with three shows, a corrected show, a cancellation (decide the representation, F4) and one added show. `agora edition` writes `manifest.json` with publication ID, sequence, previous-manifest digest, payload SHA-256, byte count, Twiddle schema version and created time. It signs canonical bytes with Ed25519 (minisign or PyNaCl).
3. **Distribute.** A systemd timer on Muse pulls from a configured list of seeds over SSH or HTTP. It accepts the edition from any seed if the signature matches the pinned publisher key. This keeps release B's key test (C fetches from B while A is down) without a P2P stack.
4. **Activate.** Verify the signature, size and digest, then Twiddle `dataset.load()` on the staged copy, which refuses newer versions and detects torn files. Swap with `os.replace` and keep N prior editions. Twiddle runs in a subscribed profile with the builder disabled, and a test fails if `scene build` is spawned.
5. **Present.** Generate the psanim widget program from the active snapshot. Kiosk Chromium loads a local page. The footer shows edition sequence, generated age, last sync attempt and result.
6. **App record (F1).** `app.json` holds app ID, template digest, dataset reference and the owner's key. The agent writes it once through one MCP tool or SSH and exits. Muse boots from it.
7. **Exit test.** Run 30 trials of the following and record p50 and p95 for boot-to-board time, update latency, idle RSS and CPU:
    - kill the publisher
    - reboot Muse offline and filter by venue
    - reconnect and receive the next edition
    - receive the edition from a third machine while the publisher is down
    - inject a truncated payload, a bad signature, a future schema and a same-sequence fork

M1 answers yes to the first and third parts of the question in CLAUDE.md: the app survives the agent leaving, and it works offline. It answers the second part (using resources across trusted peers) for one resource kind. It does not prove the NeWS claim. The NeWS track (F6) proves that, in parallel.

## 6. Repository count, critical path, cost: recommended cuts

| Decision | Projects | Rationale |
|---|---|---|
| **Keep, M1 scope** | agora (the integration repo), twiddle, pscat, psanim | The only code M1 touches |
| **Fold into agora as folders** | Muse (a kiosk profile), Stage (a host shim) | README.md:9 already suggests "a Stage prototype inside it". Extract when a second backend exists. |
| **Rescope** | Speakeasy: signed manifest, multi-seed pull, resume. Iroh in parallel behind the same manifest | The manifest and verification are the durable part. Transport is swappable (DESIGN.md:50). |
| **Defer until M1 shows the need** | Commons, Commons MCP (one tool instead), Dispatch, Kiln, Vault, Oracle, Post, SDK, PSCat Cloud | No M1 exit criterion needs them. Commons is designed better after M1 traces exist. |
| **Merge** | Registry into Speakeasy as a publication kind. Atelier's base into Stage's app record | F7 |
| **Separate track** | NeWS engine items in pscat and psanim | F6 |

**Critical path after cuts:** A (3.5–7) → M1 remainder (about 7–10) → NeWS track (an estimated 15–25 days, running alongside from A) → re-plan. Reviewer estimates are given in days only (F8).

## 7. Strongest alternative: Agora as a pattern, not a platform

For the first year, build nothing generic:

- Tailscale or SSH keys for pairing and identity.
- rsync or Syncthing (receive-only) for transfer, with minisign signatures on top.
- systemd and kiosk Chromium for hosts.
- One MCP server (`list_displays`, `install_app`, `status`) for agents.
- The PostScript surface work (pscat and psanim sessions) as the one genuinely novel component.

Write Commons only when a third resource kind needs mediation that SSH accounts and file permissions can't express.

**Tradeoffs.** This alternative loses:

- a uniform resource model and fine-grained, audited grants
- private-group distribution and NAT traversal on your own terms
- some M1 glue, which will be thrown away

It also ties early work to Tailscale and Syncthing behavior. Syncthing does not sign editions, so signatures are layered on top. In exchange, it reaches evidence in weeks and puts effort where nobody else has built anything. PROTOCOL.md's conformance fixtures carry over intact as acceptance tests. Commons gets designed against real traces instead of guesses.

A middle path is M1 now, with Commons started only after M1 and the NeWS track's session protocol both exist. Then Commons can wrap two real providers (publication and presentation) instead of fakes.

## 8. Decisions for Jerome

1. **Who owns a running app before Atelier?** The recommendation is a small app record owned by Stage from D (or M1), extended by Atelier later. The alternative is to pull a minimal Atelier forward into D.
2. **Is NeWS-style "send once, talk later" part of the first milestone?** If yes, prioritize pscat 2.1, psanim 2.2 and the 3.x sessions ahead of Commons and Speakeasy transport. If no, ship M1 first and run the NeWS track in parallel. The recommendation is parallel.
3. **Commons now or after evidence?** The recommendation is after M1, with the transport spike running in parallel and SSH or HTTP pull plus signatures as the M1 transport.
