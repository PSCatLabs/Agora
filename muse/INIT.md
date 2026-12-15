# Implement Muse · Codex / Claude Code

Work in the new muse project workspace. Your objective is dedicated display appliance. Read the target repository’s AGENTS.md, CLAUDE.md, README, current tests and relevant open design decisions before editing. This brief supplements existing instructions. Keep any earlier INIT.md intact. Read the accompanying DESIGN.md and the Agora PROTOCOL.md and ROADMAP.md when available. Use the scope below if this file is copied alone.

## First working increment

Start at release D unless the owner names a later release or the earlier gate already passes. Check the baseline and record its revision. Write a failing behavioral test, implement the smallest running path and demonstrate it. Replace an existing facility only after documenting the specific gap. Finish the selected release and its tests before expanding scope.

Own device images, boot, pairing, local recovery, screen and optional audio hardware, power management and updates. Consume the same presentation contract as a desktop.

Use the mini PC with a Linux kiosk profile first. Bootstrap Stage under a service manager, show the last validated board at boot, then reconnect. Evaluate direct display only after measuring the kiosk baseline.

Integration targets — stage, commons (integration targets, use fakes until available). Use existing project conventions. For a greenfield daemon prefer Rust with a transport-independent core. Use fixture data and a temporary data root. Preserve existing public behavior by default.

## Work in release order

### D · Agent to device

Launch the board in a paired Linux kiosk with local cache, reboot and reconnect.

Budget 1–3 days / 40–110k.

### G · Live authoring

Package a recoverable device image, test updates and local controls, and benchmark a dedicated display backend.

Budget 5–10 days / 170–410k.

## Acceptance and failure tests

- Cold boot with network disconnected, show the current snapshot with its age and recover on reconnect. Record boot time, idle RSS, CPU and repaint latency.
- Cut connectivity during update and restore the previous build. Provide local unpair and recovery. Start with audio capture disabled.
- For the first slice, run the subset supported by that slice and name the later gate for each deferred scenario. Include a reproducible command and expected observable result for each test.
- Treat remote input as data. Never silently grant a provider more authority. Keep real identities, event data, credentials and message contents out of fixtures.

## Scope guard

Keep driver and packaging choices out of Stage core. Hardware purchases and additional device families are outside the estimate.

## Deliverables

Leave working code, an example, operator instructions, automated tests and a short decision log. Document the exact API or file contract and compatibility behavior. Run the project’s format, lint and test commands. Record results, revisions, measured runtime and actual model usage if available. Distinguish mocked, local and real-device checks. Flag any drift from the design and remaining dependencies. Do not deploy, publish releases or change unrelated repositories as part of this brief.
