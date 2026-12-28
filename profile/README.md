# Procerion

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Procerion/procerion/main/branding/Procerion-Ladder.svg">
  <img src="https://raw.githubusercontent.com/Procerion/procerion/main/branding/Procerion-Ladder-on-light.svg" alt="Procerion" width="520">
</picture>

**A PLC programming environment written in Rust:** an IEC 61131-3 IDE, *Procerion Logic Studio*, and
its own PLC runtime, *Procerion Runtime*, with HMI, scope, fieldbus drivers and tools around them. One
project can move between runtimes without changing tools. The first hardware target is the WAGO PFC200;
the runtime also runs on Windows and Linux PCs, which is how Studio's **Simulate** button works.

> **Status: alpha.** Most features work and are covered by tests, but much has only been checked
> against simulated devices. Do not use it to control machines where a fault can hurt people or
> equipment.

![Procerion Logic Studio](https://raw.githubusercontent.com/Procerion/procerion/main/screenshots/templates.png)

## Get it

**[Download the latest release](https://github.com/Procerion/procerion/releases/latest)**

| File | For |
|---|---|
| `procerion-<version>-setup.exe` | Windows installer: choose the runtimes, function block libraries and extensions |
| `procerion-<version>-windows-x86_64.zip` | the same, portable: unzip and start `procerion.exe` |
| `procerion-<version>-linux-x86_64.tar.gz` | Linux (x86-64, glibc 2.35+): unpack and start `procerion`; building needs Node.js 18+ with npm |
| `procerion-<version>-macos-aarch64.tar.gz` | macOS on Apple Silicon: unpack and start `procerion`; not signed by Apple yet, so run `xattr -dr com.apple.quarantine` on the folder once |
| `procerion-runtime_<version>_armhf.ipk` | first installation on a WAGO PFC200 from its web-based management (Software Uploads) |
| `procerion-runtime-<version>-linux-arm.zip` | runtime update package; Studio offers it over the control port |

PLC extensions: [procerion-extensions releases](https://github.com/Procerion/procerion-extensions/releases) ·
CNC: [procerion-cnc releases](https://github.com/Procerion/procerion-cnc/releases).
Runtime packages and `SHA256SUMS` are signed; check with `procerion-runtime verify-sums <folder>`.

## What it does

- **Languages:** Structured Text with a language service, Function Block Diagram, Ladder Diagram and
  Sequential Function Chart; object-oriented ST and most of IEC 61131-3:2025.
- **Runtime:** real-time scan on Linux (`SCHED_FIFO`), several tasks on their own threads, watchdog,
  RETAIN, online change, TLS control port with users and roles, signed updates.
- **I/O and fieldbuses:** WAGO K-bus, Modbus TCP/RTU, BACnet/IP, EtherNet/IP, EtherCAT, PROFINET, KNX.
- **Commissioning:** device view with fixed I/O addresses, Watch and force, and *Procerion Scope* with
  triggers, black box, FFT, harmonics and power quality.
- **HMI:** visualisation designer, web HMI served from the PLC, alarms with history, recipes,
  operator logins; OPC UA server.
- **Projects:** one TOML file that lives well in Git, PLCopen XML and CODESYS import, reports.
- English, Norwegian, German and French throughout.

## Repositories

| Repository | What it holds | Licence |
|---|---|---|
| [procerion](https://github.com/Procerion/procerion) | Logic Studio, Procerion Runtime, adapters, fieldbus drivers, help, templates | MIT or Apache-2.0 |
| [procerion-libraries](https://github.com/Procerion/procerion-libraries) | Structured Text libraries: control, signal processing, energy, Modbus, M-Bus, HAN, WAGO modules … | MIT |
| [procerion-extensions](https://github.com/Procerion/procerion-extensions) | PLC extensions: OCPP central system for EV chargers, Apple Home bridge, Home Assistant | MIT or Apache-2.0 |
| [procerion-cnc](https://github.com/Procerion/procerion-cnc) | CNC engine, CNC tool and operator panel with pendant support | MIT or Apache-2.0 |
| [procerion-devices](https://github.com/Procerion/procerion-devices) | the device catalogue: couplers, modules, field devices | MIT · drawings CC BY 4.0 |

Procerion is open source, under the
[MIT License](https://github.com/Procerion/procerion/blob/main/LICENSE-MIT) or the
[Apache License 2.0](https://github.com/Procerion/procerion/blob/main/LICENSE-APACHE), at your option.
Libraries, templates, examples and the device catalogue are MIT. If you build a product on Procerion, we
would be glad if you mentioned it. See [LICENSING.md](https://github.com/Procerion/procerion/blob/main/LICENSING.md).

## Get involved

- Questions, bugs and ideas: [issues](https://github.com/Procerion/procerion/issues).
- Contributing: [CONTRIBUTING.md](https://github.com/Procerion/procerion/blob/main/CONTRIBUTING.md).
- Writing your own extension: [docs/WRITING-AN-EXTENSION.md](https://github.com/Procerion/procerion/blob/main/docs/WRITING-AN-EXTENSION.md).
- Roadmap: [docs/ROADMAP.md](https://github.com/Procerion/procerion/blob/main/docs/ROADMAP.md).

*WAGO, CODESYS and other names are trademarks of their owners; Procerion is not affiliated with them.*
