# Kiln · M3

Implement the first working increment in the target repository. Inspect its local instructions, current revision, APIs and tests first. These examples propose a contract. Preserve compatible existing interfaces and document differences.

## Goal

Run a bounded computation near its data

Tonight needs a count by day. A small approved WebAssembly module can compute it beside the edition and return a few numbers.

## First build

Embed a WASM runtime behind a worker adapter. Admit a job against a local slot, pin module and input digests, supply only named read and output handles, and enforce fuel, elapsed time, memory and output limits. Create a fresh instance for every attempt. Commit results to Vault by conditional write.

## Proposed interface

~~~
submit {job:"j7", attempt:1, module_ref, input_ref,
        output_ref, limits:{memoryMiB:32, outputKiB:8}}
queued → running → succeeded | failed | cancelled
~~~

## Recovery

Start with no ambient network, directories or environment. Reject undeclared imports before execution. A trap must release its slot and discard uncommitted bytes. If the result may already have committed, reconcile the object version before reporting failure.

## Evidence

Compare direct and pooled counts by digest. Trigger cancellation, a denied import, runaway execution and output overflow. Verify the next job starts with a clean instance and the correct amount of capacity.

## Integration context

### M3 · Put spare compute to work

Implement a local store, one compatible remote backend and a bounded count-by-day module. Run the job directly, then add a two-worker pool with a deterministic clock. Track attempts and budget reservations.

Direct and pooled results match. Race workers, drop an acknowledgement and restart a provider. Produce one committed artifact or an explicit uncertain result. Remove Dispatch and rerun directly.

## Shared fixture

Use fictional data in disposable roots. Publisher A signs the East Bay feed. Seed B serves it to subscriber C. In edition 41 ev7 is Paper Planets at Moon Room. Edition 42 moves ev7 to Clay Hall, cancels Static Orchard and adds one show. Preserve ev7 and keep the previous snapshot on failed validation. Use fakes for unrelated dependencies.

## Hand-off

Deliver the scoped implementation, behavioral tests, example and exact reproduction commands. Record versions, measured results and deferred gates. Distinguish simulated peers from hardware. Mark later milestone work separately.

https://github.com/PSCatLabs/Agora/blob/0a598f0/kiln/DESIGN.md

https://github.com/PSCatLabs/Agora/blob/0a598f0/kiln/INIT.md
