# Agora · Design and implementation kit

**[Agora field guide](docs/index.html)** · Serve the `docs/` directory as static HTML, or open `docs/index.html` after cloning. It includes both psanim films, an interactive failure lab and a revised milestone proposal based on [review #1](https://github.com/PSCatLabs/Agora/pull/1). The [20 build briefs](briefs/) supplement the original INIT files. Examples describe proposed interfaces. The original roadmap below records the earlier sequence.

**Review first** — See [CLAUDE.md](CLAUDE.md) for the independent architecture review. The [offline handbook](Agora-Handbook.html) captures the original proposal.

**Origins** — [PSCat PR #1812](https://github.com/PSCatLabs/pscat/pull/1812) and [PR #1818](https://github.com/PSCatLabs/pscat/pull/1818) document the first working sketches and explainer films. [Background and viewing guide](BACKGROUND.md) traces the changes through Opus’s review and Agora.

Start with [Tonight](Tonight.html), a standalone browser simulation using fictional data. Read the [system design](DESIGN.md), [roadmap and budgets](ROADMAP.md), [provider protocol](PROTOCOL.md) and [demo runbook](DEMO.md). The two PSCat diagrams are included with editable commons.ps. Use estimates.csv for planning.

Each project folder contains DESIGN.md and INIT.md. Supply the relevant brief to Codex or Claude Code in the target checkout with the release letter. Keep the pack beside existing repos and preserve their own instructions. For example, “Implement release B from the attached speakeasy/INIT.md, following the current repository brief. Return the three-peer evidence.”

## Repository strategy

Begin with one Agora integration repo and a Stage prototype inside it. Use existing Twiddle, Speakeasy, PSCat and psanim checkouts. Create Commons when the local contract is exercised and extract Stage once its second host or consumer needs a release. Start the gateway and SDK as packages in Commons. Keep optional providers in separate modules until runtime dependencies, privileges or release schedules justify separate repos. The folders describe ownership and can be split without redesigning the protocol.

## Project directory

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
