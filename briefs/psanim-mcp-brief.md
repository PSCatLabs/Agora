# psanim MCP · M2

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Review a sequence of interactions

A short clip can show exactly when a cancelled show changes color. A reviewer can inspect the same frame as the person who wrote the template.

## First build

Wrap a bounded offline render in the existing clip service. Pin animation source, size, frame rate, signal file and duration. Render a local reference and compare selected frames before encoding where possible. Keep the proposed live session operations separate from the clip request lifecycle.

## Proposed interface

~~~
clip(source, recorded_signals, fps, duration)
 → {artifact_ref, frame_count, engine_revision}
sample frames 0, 96, 120
~~~

## Recovery

Limit frame count and output bytes. Cancel a render midstream, clean up partial output and start a new process. For lossy encoded video, compare decoded images with a documented tolerance instead of expecting an identical file hash.

## Evidence

Compare frame 120 before and after a selection. Cancel one render and rerun the fixture. Verify the original ordering and that no pending event leaked into the second job.

## Integration context

### M2 · Make two providers interchangeable

Extract registration and permission checks from the working presentation and publication paths. Add a paired peer, fresh epochs and event cursors. Preserve the separate still and clip services. Run the same examples through CLI, MCP and a second client implementation.

Swap a provider without changing the caller. Deny a cross-owner request. Lose an event cursor and reconcile. Exercise conditional storage, message acknowledgements and a cancelled stream before freezing the API.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/psanim-mcp/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/psanim-mcp/INIT.md
