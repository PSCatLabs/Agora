# How NeWS on PSCat led to Agora

The original question was whether an agent could install a PostScript program once and leave it responding to input. Agora adds two questions. Who owns that program after the agent disconnects? How does it find and use resources on other machines?

## 1. Fable’s first pass and the working sketches

[Issue #1811](https://github.com/PSCatLabs/pscat/issues/1811) asked for a technical explainer and runnable examples, building on the [object system proposal](https://github.com/PSCatLabs/pscat/blob/2fdbdd99/docs/design/oop-postscript.md) and [epic #1774](https://github.com/PSCatLabs/pscat/issues/1774). [PSCat PR #1812](https://github.com/PSCatLabs/pscat/pull/1812) delivered the [design note](https://github.com/PSCatLabs/pscat/blob/2fdbdd99/docs/design/news-on-pscat.md), [illustrated HTML source](https://github.com/PSCatLabs/pscat/blob/2fdbdd99/site/news-on-pscat.html) and two sketches.

- [cast.ps](https://github.com/PSCatLabs/pscat/blob/2fdbdd99/examples/oop_psanim/cast.ps) shows actors retaining state as psanim steps them. This is the starting point for animation inside a Stage surface.
- [desk.ps](https://github.com/PSCatLabs/pscat/blob/2fdbdd99/examples/oop_psanim/desk.ps) demonstrates canvas hit testing and event delivery. Section 7 of the design note reports a recorded click changing the button state and pixel comparisons across 150 frames.

The sketches ran on the existing engines. They establish a baseline for testing proposed PSCat and psanim changes. They leave open how an independent client attaches to a running application. [Roadmap #1813](https://github.com/PSCatLabs/pscat/issues/1813) records the proposed follow-up work.

## 2. How the films explain the proposal

[Issue #1817](https://github.com/PSCatLabs/pscat/issues/1817) requested two versions of the same story. [PSCat PR #1818](https://github.com/PSCatLabs/pscat/pull/1818) provides the films, source context and contact sheets.

| Film | What to look for |
|---|---|
| [Engineering cut · 115 seconds](https://github.com/PSCatLabs/pscat/blob/e709325582ededc4f1a9a3bed05d41bed7728bb8/site/video/news-explainer.mp4) | Follow a message through the canvas tree. At about 82 seconds the film distinguishes working features, sketches and plans. |
| [Product cut · 58 seconds](https://github.com/PSCatLabs/pscat/blob/e709325582ededc4f1a9a3bed05d41bed7728bb8/site/video/news-product.mp4) | Watch the intended interaction after installation. Small updates and local clicks should keep the display useful without another model call. |

The films use stateful psanim scenes. The multi-peer deployment remains a design goal.

## 3. From a surface to a distributed environment

[Opus’s response](https://github.com/PSCatLabs/pscat/blob/e8b04f04/docs/design/news-on-pscat-response.md) moves input routing, focus, composition and application lifetime into a display server. It proposes local programmable window policy and a separate client for decisions across displays. The [psanim widget notes](https://github.com/PSCatLabs/psanim/blob/fdb4aba6/docs/widgets.md) give background on existing hosts.

Agora extends that proposal. [Stage](stage/DESIGN.md) presents views. [Commons](commons/DESIGN.md) discovers providers and mediates access to displays, compute, storage and inference. [Atelier](atelier/DESIGN.md) owns persistent application revisions. [Speakeasy](speakeasy/DESIGN.md) distributes verified editions for local readers.

The [Tonight demo plan](DEMO.md) separates the evidence. Release A demonstrates local rendering, B demonstrates replication, and D tests whether an agent can leave a usable view on another device. The [Agora roadmap](ROADMAP.md) uses its own release order. See [the overall design](DESIGN.md) for the resource model.
