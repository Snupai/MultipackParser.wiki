# Getting Started

## Prerequisites

- Qt6 (Core, Widgets, Network, Sql, Multimedia, Concurrent, UiTools)
- CMake `>= 3.20`
- C++17 compiler
- SQLite

## Quick Build (Native)

From repository root:

```bash
./build.sh
```

Run:

```bash
./build/bin/multipack-parser
```

## Quick Build (ARM64 Bundle)

```bash
./docker-build.sh
```

Output archive:

- `output/multipack-parser-arm64.tar.gz`

## First-Run Workflow

1. Confirm `settings.json` exists (or app creates defaults).
2. Ensure robot network and IP are correct (`robot.ip`, default `192.168.0.1`).
3. Import `.rob` files (Settings page import button or USB auto-refresh).
4. Load a pallet plan in the main UI.
5. Start data server (`ButtonDatenSenden`) to expose XML-RPC methods.

## Default Runtime Files

- `settings.json`
- `paletten.db`
- `logs/`

## Next Steps

- Daily operation: [Operations Guide](Operations-Guide)
- Configuration keys: [Configuration](Configuration)
- CLI flags: [Command Line](Command-Line)

---
[← Previous: Home](Home) | [Home](Home) | [Next: Operations Guide →](Operations-Guide)
