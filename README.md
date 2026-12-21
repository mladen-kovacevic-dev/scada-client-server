> **FTN Novi Sad (PSI / E3) — Predmet:** **MIS** — *Mreže u infrastrukturnim sistemima*

# SCADA Client–Server Telemetry & Control System

A multi-component **.NET 10** networked SCADA simulation and monitoring system demonstrating hybrid **UDP + TCP socket communication** between a central SCADA Server and multiple concurrent simulated field devices (Solar Panels, Wind Turbines, Batteries, and Power Consumers).

![SCADA Architecture](docs/architecture.png)

## Architecture

1. **UDP Discovery & Configuration (`Port 50000`):** Field device clients initiate handshakes and receive runtime configuration over UDP.
2. **TCP Telemetry & Command Channel (`Port 50001`):** After initialization, devices maintain persistent TCP connections to stream periodic telemetry/status updates and execute server-issued write/control commands.
3. **Device Mapping & Logging:** The server maintains bidirectional `Socket <-> Device ID` mappings, tracks up to 20 concurrent devices using `Socket.Select` multiplexing, and logs write operations.

## Solution Structure

| Project | Role |
| --- | --- |
| `Server` | Central SCADA server (`SCADAServer`) handling UDP init, TCP telemetry polling, and write commands |
| `Client` | Simulated energy device client (`Device`) connecting over UDP and TCP |
| `Info` | Shared domain models and serialization helpers (`Common`) |
| `SCADALauncher` | Launcher utility to spin up the SCADA server and multiple device instances together |

## Build & Run

Requires the **.NET 10 SDK**.

```powershell
dotnet build SCADA.slnx
```

Run the server and device clients separately or via `SCADALauncher`:

```powershell
dotnet run --project Server/Server.csproj
```
