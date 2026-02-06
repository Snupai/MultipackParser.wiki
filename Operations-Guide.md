# Operations Guide

## Daily Operator Flow

1. Start app and confirm robot connection status.
2. Import or sync `.rob` plans:
   - Automatic via configured USB path
   - Manual via Settings -> import `.rob`
3. Load a pallet plan in main view.
4. Verify package height/weight/start layer and optional flags.
5. Start server (`ButtonDatenSenden`) so the robot can request data.
6. Monitor scanner/safety indicators during operation.
7. Stop RPC server when done.

```mermaid
flowchart TD
    Start["Start Application"] --> Check["Check Robot Connection"]
    Check --> Import["Import or Sync .rob Plans"]
    Import --> Load["Load Pallet Plan"]
    Load --> Verify["Verify Height Weight Start Layer"]
    Verify --> Serve["Start XML-RPC Server"]
    Serve --> Run["Run Production and Monitor Status"]
    Run --> Stop["Stop RPC Server"]
```

## Key UI Actions

- Load plan: reads selected plan from SQLite and prepares runtime state.
- Start server: enables XML-RPC responses to robot calls.
- Robot controls: play/pause/stop commands via UR Dashboard server.
- Update check: pulls latest release metadata and offers install.

## UR20-Specific Behavior

- Active palette and palette-switch methods are available.
- Scanner override values can be set/read.
- Zwischenlage state is exposed via dedicated RPC method.

## Safety and Audio

- Safety monitor checks robot safety state every second.
- Reduced mode warning repeats every 30 seconds.
- Non-normal safety states trigger alarm behavior.
- Scanner warning playback is rate-limited to avoid rapid repeats.

```mermaid
flowchart TD
    Poll["Safety Poll (1s)"] --> Unknown{"Status Unknown"}
    Unknown -- "Yes" --> Reset["Reset Alarm and Warning State"]
    Unknown -- "No" --> Reduced{"Reduced Mode"}
    Reduced -- "Yes" --> Warn["Play Warning Every 30s"]
    Reduced -- "No" --> Normal{"Normal State"}
    Normal -- "Yes" --> Clear["Clear Alarm"]
    Normal -- "No" --> Alarm["Play Alarm and Raise Alert"]
```

---
[← Previous: Getting Started](Getting-Started) | [Home](Home) | [Next: Configuration →](Configuration)
