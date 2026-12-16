# Commons MCP · M2

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Give an agent a small set of useful verbs

A model should be able to ask what a board shows without receiving the whole dataset or a credential to the machine behind it.

## First build

Expose typed discovery, sync, present and inspect tools over the same client used by the CLI. Derive caller identity from the session and look up grants server-side. Validate argument sizes, forward a deadline, and project results into bounded labels, resource handles and supported next actions.

## Proposed interface

~~~
list_displays() → [{id:"tv3", label:"Kitchen"}]
present({display:"tv3", app:"tonight"}) → {view:"v8"}
inspect({view:"v8"}) → {revision:4, selected:"ev7"}
~~~

## Recovery

The model may invent a handle or paste an ID from a different session. Reauthorize each resource reference. Treat display text as untrusted data. A timed out mutation returns a request ID for reconciliation. Avoid a generic administrative tool that can pass arbitrary methods through.

## Evidence

Run the same deploy and inspect sequence through the CLI and an MCP client. Compare normalized results, deny a cross-owner attach and inspect redacted traces for raw payloads. End the session with the application still running.

## Integration context

### M2 · Make two providers interchangeable

Extract registration and permission checks from the working presentation and publication paths. Add a paired peer, fresh epochs and event cursors. Preserve the separate still and clip services. Run the same examples through CLI, MCP and a second client implementation.

Swap a provider without changing the caller. Deny a cross-owner request. Lose an event cursor and reconcile. Exercise conditional storage, message acknowledgements and a cancelled stream before freezing the API.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/commons-mcp/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/commons-mcp/INIT.md
