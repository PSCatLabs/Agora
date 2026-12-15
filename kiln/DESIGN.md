# Kiln · Portable WASM execution

Proposed project · H complexity · 6–13 days / 245–575k

## Ownership

Run approved modules against declared inputs. Control memory, execution time, fuel, output size and explicit host imports. Report queued, running and terminal states and artifact references.

**Interfaces and dependencies** — commons (integration targets, use fakes until available).

## Implementation path

Embed an existing runtime behind a narrow adapter. Run a deterministic count-by-day module over fictional shows. Start with no ambient filesystem, network or environment access.

### E · Distributed work

Run the bounded aggregation module with explicit inputs, cancellation and reproducible outputs.

Budget 4–8 days / 160–360k.

### H · Resilience pilot

Harden execution isolation, audit host access and test failure containment under resource pressure.

Budget 2–5 days / 85–215k.

## Evidence required

- Execute locally and through Dispatch. Compare output hash, status, logs and accounting. Cancel a long-running module and reclaim its slot.
- Test denied imports, oversized output, runaway CPU and a crashed runtime. A following job must start cleanly.

## Boundary

No fleet scheduling, native execution by default or model credentials in a workload. Keep third-party modules disabled until isolation review.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
