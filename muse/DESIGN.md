# Muse · Dedicated display appliance

Proposed project · H complexity · 6–13 days / 210–520k

## Ownership

Own device images, boot, pairing, local recovery, screen and optional audio hardware, power management and updates. Consume the same presentation contract as a desktop.

**Interfaces and dependencies** — stage, commons (integration targets, use fakes until available).

## Implementation path

Use the mini PC with a Linux kiosk profile first. Bootstrap Stage under a service manager, show the last validated board at boot, then reconnect. Evaluate direct display only after measuring the kiosk baseline.

### D · Agent to device

Launch the board in a paired Linux kiosk with local cache, reboot and reconnect.

Budget 1–3 days / 40–110k.

### G · Live authoring

Package a recoverable device image, test updates and local controls, and benchmark a dedicated display backend.

Budget 5–10 days / 170–410k.

## Evidence required

- Cold boot with network disconnected, show the current snapshot with its age and recover on reconnect. Record boot time, idle RSS, CPU and repaint latency.
- Cut connectivity during update and restore the previous build. Provide local unpair and recovery. Start with audio capture disabled.

## Boundary

Keep driver and packaging choices out of Stage core. Hardware purchases and additional device families are outside the estimate.

See the [provider contract](../PROTOCOL.md), [release plan](../ROADMAP.md) and [agent brief](INIT.md).
