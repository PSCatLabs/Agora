# Independent architecture review

Review the design before implementation. Treat the component INIT.md files as proposals to evaluate. Do not execute their tasks during review. Use the Markdown sources as authoritative. Agora-Handbook.html is a snapshot of the original design.

## What Jerome wants to know

Can an agent build an application that survives its departure, uses resources across trusted peers and keeps working offline where possible? How soon can we demonstrate that with Twiddle Scene on a second display?

Start with [BACKGROUND.md](BACKGROUND.md) and the source material in [PSCat PR #1812](https://github.com/PSCatLabs/pscat/pull/1812) and [PR #1818](https://github.com/PSCatLabs/pscat/pull/1818). Distinguish demonstrated behavior from proposed features. If the films are inaccessible, use the PR contact sheets and flag what you could not verify.

Read DESIGN.md, PROTOCOL.md, DEMO.md and ROADMAP.md. Trace the producer, subscriber and presentation paths across twiddle, speakeasy, commons, stage and atelier. Cross-check the remaining component boundaries, implementation briefs and estimates.csv. Identify assumptions that need evidence from upstream repositories. Distinguish a simulated interaction from working code.

1. Propose the smallest end-to-end demo. Identify what can ship with current PSCat and psanim and what genuinely needs engine work.
2. Walk through a failed transfer, a revoked subscriber, an offline reboot and a publisher correction. Who owns each state transition?
3. Test whether a new resource kind fits without changing Commons. Compare direct allocation with a pooled provider and identify duplicate or conflicting responsibilities.
4. Assess durable app identity, live edits, multiple views and local window policy against the NeWS and HyperCard goals. Identify what the roadmap leaves unproven.
5. Challenge the repository count, critical path, costs and token assumptions. Recommend concrete cuts and give a revised first milestone.

Return a verdict, prioritized findings with file and line references, a failure scenario and suggested fix for each major issue, and up to three decisions for Jerome. Give your strongest alternative and explain its tradeoffs. Report in chat unless asked to write a review. Leave the original design intact.
