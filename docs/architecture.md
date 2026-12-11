# Dark Tower Mobile OS Architecture

## Scope and status

This repository is the mobile device profile for Dark Tower OS. It currently contains a DTL package manifest and a boot/shell output demo. The upstream DTL v0.2 toolchain executes literal `print` calls only; the OS services below are design targets, not implemented system calls. The demo does not boot hardware or provide a graphical or interactive phone interface.

## Target profile

- Target: `dtos-mobile-arm64`
- Interaction: touch-first shell with accessible navigation and emergency calling
- Scheduling: power-aware foreground/background task policy
- App model: isolated app processes with explicitly granted capabilities

## System layers

1. **Verified boot and recovery** — validate the boot chain and system image, then support recovery without overwriting the active system.
2. **Microkernel core** — scheduling, memory isolation, and capability-checked IPC.
3. **Device and system services** — display/input, storage, networking, telephony, audio, camera, sensors, and package/update services. Hardware access stays behind narrow service interfaces.
4. **DTL runtime** — execute memory-safe userland services and applications; enforce resource and capability boundaries.
5. **Mobile shell** — lock screen, home screen, app launcher, notifications, settings, and accessibility controls.

## Security and updates

- Require signed system images and packages before execution.
- Grant apps only declared capabilities; prompt users for sensitive access such as camera, microphone, contacts, and location.
- Keep app data isolated and mediate access through system services.
- Use A/B system partitions with verified updates and rollback on failed boot.
- Keep emergency calling available from the lock screen where supported by the device and network.

These policies are architectural requirements; enforcement is not present in the current print-only prototype.

## Milestones

1. **DTL demo (current):** runnable boot and home-shell trace in `src/main.dt`.
2. **Simulator:** define stable DTL APIs and a host simulator for shell, settings, app lifecycle, and capability prompts.
3. **Platform services:** implement and test input/display, storage, networking, power, and telephony service interfaces.
4. **Device bring-up:** select supported ARM64 hardware, add board support and drivers, establish verified boot and recovery.
5. **Security and release:** add signed package/update flows, app isolation, accessibility testing, and reproducible device builds.

Do not describe milestones 2–5 as available until the corresponding implementation and device tests exist.
