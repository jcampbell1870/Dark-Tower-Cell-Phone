# Dark Tower Mobile OS

A DTL-first starter for a touch-first Dark Tower phone operating system. The project defines a mobile device profile and provides a runnable boot/shell trace in Dark Tower Language (DTL).

> **Prototype status:** This is not yet a bootable phone OS. The current DTL toolchain is a print-only CLI prototype, so `src/main.dt` demonstrates the boot sequence and home-shell presentation as console output. A real device build needs the kernel, drivers, graphical runtime, and hardware-specific boot support described in [the architecture](docs/architecture.md).

## Run the DTL boot demo

Use the `dt` CLI from the [Dark Tower language/toolchain repository](https://github.com/jcampbell1870/dark-tower):

```sh
dt run src/main.dt
```

To emit the prototype build artifact:

```sh
dt build src/main.dt --output build/dark-tower-mobile.json
```

The manifest is `DarkTower.toml`; the selected target profile is `dtos-mobile-arm64`.

## Mobile profile

The planned system is touch-first and power-aware, with isolated apps, explicit per-app capabilities, signed packages, verified boot, and recoverable A/B updates. See [docs/architecture.md](docs/architecture.md) for the architecture and implementation milestones.
