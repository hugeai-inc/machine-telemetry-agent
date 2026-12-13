# Machine Telemetry Agent

A small Windows service from Huge AI, Inc. that reports a machine's operating-system health (processor, memory, disks, network, uptime) as events over MQTT.

This repository holds the released builds. The source is kept in a private repository.

## Releases

Each release carries:

| File | What it is |
| --- | --- |
| `install.ps1` | The installer script |
| `latest.json` | The version, package file name and SHA-256 of the current package |
| `*.nupkg` | The signed package, installed with the Beckhoff TwinCAT Package Manager (TcPkg) |
| `SHA256SUMS` | Checksums |

The executable and the installer inside the package are signed by "Huge AI, Inc". The package itself carries a second signature that the installer checks before anything is installed.

No release has been published yet.
